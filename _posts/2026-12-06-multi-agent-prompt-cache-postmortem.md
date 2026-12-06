---
title: "Why Our Multi-Agent Chatbot Had a 50% Prompt Cache Hit Rate (And How We Pushed It Past 80%)"
date: 2026-12-06 10:00:00 +0700
categories: [AI Engineering, LLM Optimization]
tags: [prompt-caching, langgraph, langchain, llm-cost, multi-agent, python]
description: "An engineering postmortem of auditing a multi-agent LangGraph chatbot for prompt cache leaks, fixing 6 silent cache killers, and cutting input token costs by 51.7%."
mermaid: true
math: true
image:
  path: https://images.unsplash.com/photo-1553949345-eb786bb3f7ba?q=80&w=1170&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D
  alt: "Blue and orange abstract painting by Paweł Czerwiński on Unsplash"
---

If you run a multi-turn, tool-calling LLM application in production, **input tokens are almost certainly your largest cost driver**. Every tool loop and follow-up turn replays your tool schemas, system instructions, and conversation history.

Modern LLM providers discount cached input tokens by **~89–90%** (for example, \$0.75 → \$0.08 per 1M tokens on mid-tier tool models, and \$0.20 → \$0.02 per 1M on fast classifier models). On paper, a multi-agent chatbot with repetitive system prompts should be swimming in cache hits.

We even thought we had already been careful—our prompt timestamps were truncated to the hour specifically to avoid per-second cache busting. Yet when we audited every agent, prompt template, tool schema, and sidecar call in our production LangGraph system, our simulated baseline cache hit rate was only **50.7%**.

Here is the full postmortem of what was silently breaking our prompt cache, how we fixed it in two tiers without changing models, and how those changes lift our blended cache hit rate to **82.7%** while cutting **input token spend by 51.7%** (**42.2% total LLM cost reduction**).

---

## The System We Audited

Our production assistant runs across Web and Messaging channels, serving ~40 regional branches/tenants through a two-level LangGraph architecture:

```mermaid
flowchart TD
    U["User Message"] --> R["Router LLM<br/>(~3.7k sys tok · Mid-Tier)"]
    U --> S1["Lang Detect<br/>(~375 tok · Nano)"]
    U --> S2["Safety Guard<br/>(~626 tok · Nano)"]
    U --> S3["Spam Filter<br/>(~1,074 tok · Nano)"]
    U --> S4["Tenant Scope<br/>(~585 tok · Nano)"]
    U --> S5["Carry-Over Extract<br/>(~820 tok · Nano)"]

    R --> A1["Booking Agent<br/>(7 tools · ~4.5k prefix)"]
    R --> A2["Catalog & Cart Agent<br/>(12+ tools · ~5.2k prefix)"]
    R --> A3["RAG Q&A Agent<br/>(3 tools · ~3.9k prefix)"]
    R --> A4["Modify / Clarification<br/>(0–4 tools)"]
```

Every user turn runs the parent **Router** alongside up to **5 parallel classifier sidecars**, then dispatches to a specialized tool-calling sub-agent. When a session closes, two post-conversation jobs run for intent tagging and QA scoring.

---

## Why KV-Cache Prefix Matching Is Unforgiving

Before looking at what broke, it helps to remember *why* prompt caching behaves the way it does at the inference-engine level.

During **prefill**, a transformer computes Key ($K$) and Value ($V$) projection tensors for every input token across all layers. Because decoder-only LLMs use **causal self-attention**, token $i$'s $K_i, V_i$ vectors depend *only* on tokens $1 \dots i$. Inference engines (and hosted APIs using radix/prefix trees) store these KV blocks in paged memory (commonly aligned to **128-token blocks**) indexed by the exact token sequence from position 0.

That gives rise to three hard operational rules:

1. **Strict byte-for-byte prefix ordering.** Providers serialize requests in a fixed order:
   `[Tool / Structured-Output Schemas] → [System / Developer Messages] → [Conversation History] → [Latest Turn]`.
   If token #75 changes, every $K_i, V_i$ from token #75 onward changes under causal attention—**invalidating the rest of the system prompt AND the entire conversation history**.
2. **Minimum cache floor ($\ge$ 1,024 tokens).** Both OpenAI-compatible automatic caching and Gemini implicit caching require at least **1,024 matching prefix tokens** before caching activates. Anything shorter gets **0%** cache hits.
3. **Replica locality.** Hosted APIs route requests to cache-warm workers using a hash of the first ~256 tokens plus an optional `prompt_cache_key`. At high concurrency (>15 req/min on the same prefix), unkeyed traffic spills across replicas and misses warm caches.

> A single dynamic variable on line 8 of a 3,700-token system prompt does not just bust line 8. It busts the remaining 3,600 tokens of instructions *and* every turn of conversation history that follows.
{: .prompt-warning }

**Sources & further reading:**
- [OpenAI Prompt Caching Guide](https://platform.openai.com/docs/guides/prompt-caching) — 1,024-token minimum floor, 128-token increments, prefix matching, and `prompt_cache_key` routing.
- [Google Gemini API Context Caching](https://ai.google.dev/gemini-api/docs/caching) — implicit prefix caching behavior and token thresholds.
- [Anthropic Prompt Caching](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching) — `tools → system → messages` prefix order and explicit `cache_control` breakpoints.
- [PagedAttention (vLLM, arXiv:2309.06180)](https://arxiv.org/abs/2309.06180) & [RadixAttention (SGLang, arXiv:2312.07104)](https://arxiv.org/abs/2312.07104) — paged KV-cache blocks and radix-tree prefix reuse in inference engines.

---

## The 6 Silent Cache Killers We Found

We wrote a `tiktoken` (`o200k_base`) script to measure every active prompt template and tool schema in the repo, specifically checking **how many tokens appeared before the very first dynamic `{variable}`**.

The results were humbling:

| Component | Tool / Schema Tok | System Prompt Tok | Static Tokens Before 1st Variable | First Dynamic Variable |
|---|---:|---:|---:|---|
| **Router** | ~180 | 3,742 | **77** | `{today_datetime}` (L6), `{reroute_notice}` (L7) |
| **Booking Agent (Messaging)** | ~991 | 3,512 | **75** | `{tenant_scope_instruction}` (L8) |
| **Catalog & Cart Agent** | ~1,533 | 3,716 | **140** | `{tenant_scope_instruction}` (L10), `{today_datetime}` (L11) |
| **RAG Q&A Agent** | ~875 | 3,042 | **209** | `{today_datetime}` (L15), `{language}` (L16) |
| **Clarification Agent** | 0 | 1,769 | **82** | `{tenant_scope_instruction}` (L9) |
| **Modify / Cancel Agents** | ~108–340 | 427–964 | **99–122** | `{today_datetime}` (L9–11) |
| **4 Parallel Guard Sidecars** | ~80–90 | 255–824 | — | **All below 1,024-token floor** |

Here are the six root causes behind those numbers.

### 1. Dynamic Variables Shattered Global Cache Sharing
Even with hourly-truncated `today_datetime`, our highest-traffic prompts injected per-tenant and per-session variables right at the top:
- On the **Router** (our #1 input cost center), `{today_datetime}` sat at token 77, `{reroute_notice}` at token 85, and **12 additional session flags** were scattered from line 15 to line 110. The static prefix before line 6 was only **~257 tokens** (schema + 77 tokens)—way below 1,024.
- On **Booking** and **Catalog** agents, `{tenant_scope_instruction}` sat on lines 8–10. Across **40 regional branches × 2 languages × hourly timestamps**, a single 3,700-token system prompt was fractured into **80+ cold cache shards**.

### 2. Mutable Session State Stuffed Into System Messages *Before* History
This was our nastiest multi-turn bug. In our Catalog & Cart agent, we injected session state as separate `system` messages ahead of `MessagesPlaceholder("messages")`:

```python
# BEFORE: Every cart/search update mutates a system message BEFORE history!
prompt = ChatPromptTemplate.from_messages([
    ("system", SYSTEM_INSTRUCTIONS),     # has {tenant_scope}, {today_datetime}, {language} at top
    ("system", "{search_results_ids}"),  # mutates on Turn 2
    ("system", "{payment_methods}"),     # mutates on Turn 5
    ("system", "{cart_state}"),          # mutates on Turn 3
    MessagesPlaceholder("messages"),     # <-- cache-busted 3x per session!
])
```

Our Booking agent had the exact same pattern (`{previously_checked_items}` and `{upfront_payment_methods}` in a second system message before `messages`), and Clarification injected `{extracted_entities}`—which changed on **every single user query**—into the system prompt.

Try toggling **Before (Broken)** vs. **After (Fixed)** below and stepping through a 4-turn booking session to see the cache invalidation cascade in action:

<div class="pc-widget" id="pc-widget-root">
  <div class="pc-toolbar">
    <div class="pc-toggle" role="tablist" aria-label="Prompt Cache Mode">
      <button type="button" class="pc-tab is-active" data-mode="before">Before (Broken)</button>
      <button type="button" class="pc-tab" data-mode="after">After (Fixed)</button>
    </div>
    <div class="pc-actions">
      <button type="button" class="pc-btn pc-btn-primary" id="pc-play">&#9654; Play 4 Turns</button>
      <button type="button" class="pc-btn" id="pc-step">Next Turn</button>
    </div>
  </div>
  <div class="pc-meta">
    <div class="pc-meta-left">
      <span class="pc-badge" id="pc-turn-badge">Turn 1 / 4</span>
      <span class="pc-desc" id="pc-turn-desc"></span>
    </div>
    <div class="pc-legend">
      <span><i class="pc-dot pc-dot-hit"></i>Hit</span>
      <span><i class="pc-dot pc-dot-mut"></i>Mutated</span>
      <span><i class="pc-dot pc-dot-miss"></i>Bust</span>
      <span><i class="pc-dot pc-dot-fresh"></i>New</span>
    </div>
  </div>
  <div class="pc-stage">
    <div class="pc-stage-head">
      <span>Serialized Token Prefix (Token 0 &rarr; End)</span>
      <span class="pc-note" id="pc-break-note"></span>
    </div>
    <div class="pc-strip" id="pc-strip"></div>
    <div class="pc-bar">
      <div class="pc-bar-hit" id="pc-bar-hit"></div>
      <div class="pc-bar-miss" id="pc-bar-miss"></div>
    </div>
  </div>
  <div class="pc-kpis">
    <div class="pc-kpi"><small>Turn Hit Rate</small><strong id="pc-k-rate">&mdash;</strong></div>
    <div class="pc-kpi"><small>Cached Tokens</small><strong id="pc-k-cached">&mdash;</strong></div>
    <div class="pc-kpi"><small>Uncached Prefill</small><strong id="pc-k-uncached">&mdash;</strong></div>
    <div class="pc-kpi"><small>Input Cost / 1k Sessions</small><strong id="pc-k-cost">&mdash;</strong></div>
  </div>
</div>

<style>
.pc-widget{background:var(--card-bg,#f8fafc);border:1px solid var(--border-color,#e2e8f0);border-radius:12px;padding:1rem 1.15rem;margin:1.75rem 0;color:var(--text-color,#1e293b);font-size:.875rem}
.pc-toolbar,.pc-meta,.pc-stage-head{display:flex;flex-wrap:wrap;align-items:center;justify-content:space-between;gap:.5rem}
.pc-toolbar{padding-bottom:.75rem;border-bottom:1px solid var(--border-color,#e2e8f0)}
.pc-toggle{display:inline-flex;padding:2px;border-radius:8px;border:1px solid var(--border-color,#cbd5e1);background:rgba(148,163,184,.08)}
.pc-tab,.pc-btn{border:0;border-radius:6px;padding:.35rem .7rem;font-size:.78rem;font-weight:600;cursor:pointer;background:transparent;color:var(--text-muted-color,#64748b);transition:opacity .15s ease,background .15s ease}
.pc-tab.is-active,.pc-btn-primary{background:#2563eb;color:#fff}
.pc-btn{border:1px solid var(--border-color,#cbd5e1);color:var(--text-color,inherit)}
.pc-btn-primary{border-color:#2563eb;color:#fff}
.pc-btn:hover{opacity:.88}
.pc-actions,.pc-meta-left,.pc-legend{display:flex;flex-wrap:wrap;align-items:center;gap:.5rem}
.pc-meta{margin:.75rem 0 .5rem;font-size:.78rem}
.pc-badge{font-family:ui-monospace,SFMono-Regular,Menlo,monospace;font-weight:700;padding:.15rem .5rem;border-radius:6px;border:1px solid var(--border-color,#cbd5e1)}
.pc-desc{color:var(--text-muted-color,#64748b)}
.pc-legend{font-size:.75rem;color:var(--text-muted-color,#64748b)}
.pc-dot{display:inline-block;width:9px;height:9px;border-radius:2px;margin-right:4px;vertical-align:middle}
.pc-dot-hit{background:#10b981}.pc-dot-mut{background:#f59e0b}.pc-dot-miss{background:#ef4444}.pc-dot-fresh{background:#3b82f6}
.pc-stage{padding:.75rem;border-radius:8px;border:1px solid var(--border-color,#e2e8f0);background:rgba(148,163,184,.06)}
.pc-stage-head{font-size:.75rem;color:var(--text-muted-color,#64748b);margin-bottom:.5rem}
.pc-note{font-family:ui-monospace,SFMono-Regular,Menlo,monospace;font-weight:600}
.pc-strip{display:flex;flex-wrap:wrap;gap:6px;min-height:62px}
.pc-blk{flex:1 1 82px;padding:.45rem .55rem;border-radius:6px;border:1px solid transparent;font-size:.75rem;display:flex;flex-direction:column;justify-content:space-between;animation:pcPop .35s ease-out both}
.pc-blk-meta{display:flex;justify-content:space-between;gap:6px;margin-top:4px;font-family:ui-monospace,SFMono-Regular,Menlo,monospace;font-size:.7rem;opacity:.85}
.pc-blk-hit{background:rgba(16,185,129,.16);border-color:rgba(16,185,129,.75)}
.pc-blk-mut{background:rgba(245,158,11,.22);border-color:#f59e0b;animation-name:pcShake}
.pc-blk-miss{background:rgba(239,68,68,.16);border-color:rgba(239,68,68,.75);animation-name:pcShake}
.pc-blk-fresh{background:rgba(59,130,246,.16);border-color:rgba(59,130,246,.75)}
.pc-bar{height:7px;border-radius:99px;overflow:hidden;display:flex;margin-top:.65rem;background:var(--border-color,#cbd5e1)}
.pc-bar-hit{background:#10b981;transition:width .45s ease}.pc-bar-miss{background:#ef4444;transition:width .45s ease}
.pc-kpis{display:grid;grid-template-columns:repeat(auto-fit,minmax(125px,1fr));gap:.5rem;margin-top:.75rem}
.pc-kpi{padding:.5rem .65rem;border-radius:8px;border:1px solid var(--border-color,#e2e8f0)}
.pc-kpi small{display:block;font-size:.72rem;color:var(--text-muted-color,#64748b)}
.pc-kpi strong{font-family:ui-monospace,SFMono-Regular,Menlo,monospace;font-size:1rem}
@keyframes pcPop{0%{transform:scale(.93);opacity:.35}100%{transform:scale(1);opacity:1}}
@keyframes pcShake{0%,100%{transform:translateX(0)}25%{transform:translateX(-2px)}75%{transform:translateX(2px)}}
</style>

<script>
(function(){
  const PI=0.75/1e6,PC=0.08/1e6,q128=t=>t>=1024?Math.floor(t/128)*128:0;
  const DATA={
    before:[
      {turn:1,desc:"User searches catalog — {tenant_scope} at tok 140 shards cache across 40 branches",note:"BREAK @ tok 1,479 ({tenant_scope} shard miss)",blocks:[["Tool Schemas",1339,"hit"],["Sys Top",140,"hit"],["{tenant_scope}",90,"mut"],["Sys Body",3155,"miss"],["Sys State",20,"miss"],["H1",40,"fresh"]]},
      {turn:2,desc:"Search results saved -> {search_results} mutates inside System Message",note:"BREAK @ Sys State -> H1, A1 cache-busted",blocks:[["Tool Schemas",1339,"hit"],["Full System",3385,"hit"],["Sys: {search_results}*",280,"mut"],["H1 + A1",240,"miss"],["H2",40,"fresh"]]},
      {turn:3,desc:"User adds item to cart -> {cart_state} mutates inside System Message",note:"BREAK @ Sys State -> H1..A2 cache-busted",blocks:[["Tool Schemas",1339,"hit"],["Full System",3385,"hit"],["Sys: {cart_state}*",460,"mut"],["H1 + A1",240,"miss"],["H2 + A2",240,"miss"],["H3",40,"fresh"]]},
      {turn:4,desc:"Checkout -> {payment_methods} mutates inside System Message",note:"BREAK @ Sys State -> H1..A3 cache-busted",blocks:[["Tool Schemas",1339,"hit"],["Full System",3385,"hit"],["Sys: {payment_methods}*",600,"mut"],["H1..A3 History",720,"miss"],["H4",40,"fresh"]]}
    ],
    after:[
      {turn:1,desc:"Static-first system prompt — 100% shared across all 40 tenants, languages & hours",note:"4,480 tok cached globally on Turn 1!",blocks:[["Tool Schemas",1339,"hit"],["Static System Prompt",3205,"hit"],["<runtime_ctx> + H1",220,"fresh"]]},
      {turn:2,desc:"Search results moved to trailing <runtime_ctx> — prior history stays intact",note:"Zero bust — Tools + Static Sys + H1, A1 HIT",blocks:[["Tool Schemas",1339,"hit"],["Static System Prompt",3205,"hit"],["H1 + A1",240,"hit"],["<runtime_ctx: results> + H2",500,"fresh"]]},
      {turn:3,desc:"Cart updated in trailing <runtime_ctx> — H1..A2 remain 100% cached",note:"Zero bust — Tools + Static Sys + H1..A2 HIT",blocks:[["Tool Schemas",1339,"hit"],["Static System Prompt",3205,"hit"],["H1 + A1",240,"hit"],["H2 + A2",240,"hit"],["<runtime_ctx: cart> + H3",680,"fresh"]]},
      {turn:4,desc:"Payment methods in trailing <runtime_ctx> — entire history stays cached",note:"Zero bust — 5,248 tok cached (86.3% hit)",blocks:[["Tool Schemas",1339,"hit"],["Static System Prompt",3205,"hit"],["H1..A3 History",720,"hit"],["<runtime_ctx: pay> + H4",820,"fresh"]]}
    ]
  };
  const root=document.getElementById("pc-widget-root");if(!root)return;
  let mode="before",idx=0,timer=null;const $=id=>document.getElementById(id);
  function stop(){if(timer){clearInterval(timer);timer=null;$("pc-play").innerHTML="&#9654; Play 4 Turns";}}
  function render(){
    root.querySelectorAll(".pc-tab").forEach(b=>b.classList.toggle("is-active",b.dataset.mode===mode));
    const steps=DATA[mode],s=steps[idx];
    $("pc-turn-badge").textContent="Turn "+s.turn+" / 4";
    $("pc-turn-desc").textContent=s.desc;
    $("pc-break-note").textContent=s.note;
    $("pc-break-note").style.color=mode==="before"?"#ef4444":"#10b981";
    const strip=$("pc-strip");strip.innerHTML="";
    let hitRaw=0,total=0;const tags={hit:"HIT",mut:"MUTATED",miss:"BUST",fresh:"NEW"};
    s.blocks.forEach(([label,tok,st],i)=>{
      total+=tok;if(st==="hit")hitRaw+=tok;
      const d=document.createElement("div");d.className="pc-blk pc-blk-"+st;
      d.style.flexGrow=Math.max(1,Math.round(tok/220));d.style.animationDelay=(i*70)+"ms";
      d.innerHTML="<div><strong>"+label+"</strong></div><div class='pc-blk-meta'><span>"+tok.toLocaleString()+"t</span><span>"+tags[st]+"</span></div>";
      strip.appendChild(d);
    });
    const cached=q128(hitRaw),uncached=total-cached,pct=(cached/total)*100;
    $("pc-bar-hit").style.width=pct.toFixed(1)+"%";$("pc-bar-miss").style.width=(100-pct).toFixed(1)+"%";
    let cost1k=0;
    for(let t=0;t<=idx;t++){let th=0,tt=0;steps[t].blocks.forEach(([,tk,st])=>{tt+=tk;if(st==="hit")th+=tk;});const q=q128(th);cost1k+=((tt-q)*PI+q*PC)*1000;}
    $("pc-k-rate").textContent=pct.toFixed(1)+"%";$("pc-k-rate").style.color=pct>=75?"#10b981":pct>=50?"#f59e0b":"#ef4444";
    $("pc-k-cached").textContent=cached.toLocaleString();$("pc-k-uncached").textContent=uncached.toLocaleString();$("pc-k-cost").textContent="$"+cost1k.toFixed(2);
  }
  root.querySelectorAll(".pc-tab").forEach(b=>b.addEventListener("click",()=>{stop();mode=b.dataset.mode;idx=0;render();}));
  $("pc-step").addEventListener("click",()=>{stop();idx=(idx+1)%4;render();});
  $("pc-play").addEventListener("click",()=>{if(timer){stop();return;}idx=0;render();$("pc-play").innerHTML="&#10074;&#10074; Pause";timer=setInterval(()=>{idx++;if(idx>=4){stop();return;}render();},1700);});
  render();
})();
</script>

### 3. Five Parallel Nano Sidecars Stuck Below the 1,024-Token Floor
Every user turn fired up to five parallel fast-model calls:
- Language detection (~375 total tokens) → **0% cache hit**
- Safety/emergency detection (~626 tokens) → **0% cache hit**
- Spam/injection detection (~904 static tokens + 2-turn sliding window) → **~0% cache hit**
- Tenant-scope detection (~585 tokens) → **0% cache hit**
- Context carry-over extraction (~241 system tokens + full history, `{today_datetime}` at token 24)

Combined, these sidecars had a **3.8% cache hit rate**. Worse, carry-over extraction ran **speculatively on every turn $\ge$ 2**—even though the router stayed on the same agent ~75–82% of the time, meaning we threw away 3 out of every 4 extractions.

Toggle below to see how merging the 4 sub-1,024-token classifiers crosses the provider cache floor in a single stroke:

<div class="sc-widget" id="sc-widget-root">
  <div class="sc-head">
    <strong>The 1,024-Token Cache Floor Visualizer</strong>
    <div class="pc-toggle">
      <button type="button" class="pc-tab is-active" data-sc="split">Before: 4 Micro-Calls</button>
      <button type="button" class="pc-tab" data-sc="merged">After: 1 Unified Guard</button>
    </div>
  </div>
  <div class="sc-chart" id="sc-chart"></div>
  <div class="sc-foot" id="sc-foot"></div>
</div>

<style>
.sc-widget{background:var(--card-bg,#f8fafc);border:1px solid var(--border-color,#e2e8f0);border-radius:12px;padding:1rem 1.15rem;margin:1.5rem 0;color:var(--text-color,#1e293b);font-size:.85rem}
.sc-head{display:flex;flex-wrap:wrap;justify-content:space-between;align-items:center;gap:.5rem;padding-bottom:.65rem;border-bottom:1px solid var(--border-color,#e2e8f0)}
.sc-chart{position:relative;margin:1rem 0 .75rem;display:flex;flex-direction:column;gap:.55rem}
.sc-row{display:grid;grid-template-columns:130px 1fr 90px;align-items:center;gap:.6rem;font-size:.78rem}
.sc-track{position:relative;height:22px;border-radius:6px;background:rgba(148,163,184,.14);overflow:hidden}
.sc-fill{height:100%;border-radius:6px;transition:width .45s ease;display:flex;align-items:center;padding-left:8px;font-family:ui-monospace,SFMono-Regular,Menlo,monospace;font-size:.7rem;color:#fff;font-weight:700}
.sc-floor{position:absolute;top:0;bottom:0;left:56.8%;border-left:2px dashed #f59e0b;pointer-events:none}
.sc-floor-lbl{position:absolute;top:-16px;left:56.8%;transform:translateX(-50%);font-size:.68rem;font-family:ui-monospace,SFMono-Regular,Menlo,monospace;color:#f59e0b;font-weight:700;white-space:nowrap}
.sc-foot{font-size:.78rem;color:var(--text-muted-color,#64748b);padding-top:.5rem;border-top:1px solid var(--border-color,#e2e8f0)}
@media(max-width:520px){.sc-row{grid-template-columns:100px 1fr 72px}}
</style>

<script>
(function(){
  const root=document.getElementById("sc-widget-root");if(!root)return;
  const MAX=1800;
  const VIEWS={
    split:{
      rows:[
        ["Language Detect",335,false,"0% cached"],
        ["Safety Guard",516,false,"0% cached"],
        ["Spam Filter",904,false,"0% cached"],
        ["Tenant Scope",505,false,"0% cached"]
      ],
      foot:"4 parallel calls/turn · Every static prefix sits below the 1,024-token floor -> 0% prefix caching + 4x duplicated history."
    },
    merged:{
      rows:[
        ["Unified Guard",1550,true,"1,536t cached"]
      ],
      foot:"1 call/turn (-75% calls) · Combined 1,550-token static prefix clears the 1,024-token floor -> 76.2% effective cache hit rate at 0 ms added latency."
    }
  };
  let cur="split";
  function render(){
    root.querySelectorAll("[data-sc]").forEach(b=>b.classList.toggle("is-active",b.dataset.sc===cur));
    const v=VIEWS[cur],c=document.getElementById("sc-chart");
    c.innerHTML="<div class='sc-floor-lbl'>1,024 tok floor</div>";
    v.rows.forEach(([name,tok,ok,tag])=>{
      const pct=Math.min(100,(tok/MAX)*100);
      const col=ok?"#10b981":"#ef4444";
      c.innerHTML+="<div class='sc-row'><span>"+name+"</span><div class='sc-track'><div class='sc-fill' style='width:"+pct.toFixed(1)+"%;background:"+col+"'>"+tok+"t</div><div class='sc-floor'></div></div><span style='font-family:ui-monospace,monospace;font-weight:700;color:"+col+"'>"+tag+"</span></div>";
    });
    document.getElementById("sc-foot").textContent=v.foot;
  }
  root.querySelectorAll("[data-sc]").forEach(b=>b.addEventListener("click",()=>{cur=b.dataset.sc;render();}));
  render();
})();
</script>

### 4. No `prompt_cache_key` Under Concurrency
Our LLM client wrapper passed standard `ChatOpenAI` parameters without `prompt_cache_key` or extended retention. At production concurrency, identical prefixes still suffer ~15–25% avoidable misses simply by landing on a cold replica.

### 5. Sliding Windows & Ephemeral Turn Injections
- Our RAG Q&A agent sliced history with `get_previous_turn_messages(messages, n_user_turns=2)`. On Turn 3, dropping Turn 1 from the front shifted the entire array and invalidated Turn 2's cached KV blocks.
- On agent-switch turns, we inserted an ephemeral `carry_over_msg` before the user's `HumanMessage` without persisting it to history. On Turn $T+1$, that message vanished from the middle of `messages`, busting the prefix for Turn $T$'s response.

### 6. Flying Blind on Telemetry
Our token-cost callback read `input_token_details.cache_read` to calculate dollars, **but never stored `cached_input_tokens` in the database**—and a secondary helper used by post-conversation jobs ignored `cache_read` altogether. Without persisting cached token counts, any prompt edit that silently broke caching went completely unnoticed.

---

## How We Fixed It: A Two-Tier Refactor

We split the fixes into **Tier 1 (zero architecture change)** and **Tier 2 (gateway & graph optimization)**.

### Tier 1: Static-First Prompts + The Trailing `<runtime_context>` Pattern

The core rule is simple: **everything invariant across users goes at the top; everything mutable per turn or per session goes at the very end, attached to the current turn.**

```python
# AFTER: 100% invariant prefix across all 40 tenants, all languages, and all 24 hours
prompt = ChatPromptTemplate.from_messages([
    ("system", STATIC_SYSTEM_INSTRUCTIONS),  # ~3,500 tok, byte-for-byte identical everywhere
    MessagesPlaceholder("messages"),         # append-only prior turns (never mutated!)
])

def build_turn_messages(
    chat_history: list,
    user_query: str,
    runtime_ctx: dict,
) -> list:
    """Attach mutable state & per-turn flags ONLY to the current HumanMessage."""
    ctx_block = (
        "<runtime_context>\n"
        f"today_datetime: {runtime_ctx['today_datetime']}\n"
        f"language: {runtime_ctx['language']}\n"
        f"tenant_scope: {runtime_ctx['tenant_scope']}\n"
        f"cart_state: {runtime_ctx['cart_state']}\n"
        f"payment_methods: {runtime_ctx['payment_methods']}\n"
        f"carry_over: {runtime_ctx['carry_over']}\n"
        "</runtime_context>\n\n"
    )
    # Persist ONLY raw `user_query` to DB/Redis after the turn so history stays clean & append-only!
    return chat_history + [HumanMessage(content=f"{ctx_block}{user_query}")]
```

> Why strip `<runtime_context>` when persisting to history? Because if you save `user_query` cleanly, Turn $T$'s history stays compact *and* identical on Turn $T+1$, while the model always sees the freshest state right next to the user's latest message.
{: .prompt-tip }

### Tier 2: `prompt_cache_key`, Unified Guard Sidecar, and Gated Carry-Over

1. **Add `prompt_cache_key` (and `prompt_cache_retention` where supported)** via `extra_body`:
   - Stateless / single-turn calls (Router, Post-Conversation, Clarification): stable per-agent key like `f"app:{agent_name}:v1"`.
   - Stateful multi-turn agents: channel- or session-bucketed key so consecutive turns route back to the same cache-warm replica (lifting replica locality from ~78% → ~95%).
2. **Consolidate the 4 tiny `<1,024`-token classifiers into 1 `PreRouterGuard` call:**
   - Combining Language + Safety + Spam + Tenant-Scope into one structured-output schema creates a **~1,550-token static system prompt** (clearing the 1,024-token floor!) and sends conversation context **once instead of 4×**.
   - Result: **3 fewer LLM calls per turn** and sidecar cache hit rate jumps from **3.8% → 76.2%**. Because it still runs in parallel with the heavier mid-tier Router, end-to-end latency stays flat.
3. **Gate Carry-Over Extraction on actual agent switches:**
   - Only invoke extraction when `router_result.next_route != prev_route` (~18% of turns instead of ~72%), cutting carry-over calls by **75%**—or fold lightweight carry-over fields directly into the Router's structured output for 0 ms added latency.
4. **Replace Q&A's 2-turn sliding window with append-only history** (up to the periodic summarization threshold).

---

## Gateway & Proxy Quirks Worth Knowing

If you route through an LLM gateway (like LiteLLM) or run multi-provider fallbacks, watch out for three real-world gotchas:

- **Silent parameter stripping:** Many proxy versions strip unrecognized top-level parameters. Always pass `prompt_cache_key` and `prompt_cache_retention` via `extra_body={...}` and verify in upstream provider logs (or response `usage.prompt_tokens_details.cached_tokens`) that they actually arrive.
- **Responses API vs. Chat Completions:** On some gateways, reasoning models require the Responses API for tool calling + streaming usage (`stream_usage=True`), while non-OpenAI models (Gemini, Claude) require Chat Completions (`use_responses_api=False`). Check `input_token_details["cache_read"]` on *both* paths—streaming without `stream_usage=True` often reports zeroed cache metrics.
- **Provider caching models differ:** OpenAI and Gemini 2.5/3.x cache prefixes automatically once you cross 1,024 tokens; **Anthropic / Bedrock Claude** requires explicit `cache_control: {"type": "ephemeral"}` breakpoints on your tool definitions and static system block if you ever fail over to Claude.

---

## Before vs. After: Simulation Results

Using exact `tiktoken` counts from our prompts and tool schemas, 128-token block quantization, and a normalized **10,000-session workload (~40,250 user turns)** across a typical mid-tier (\$0.75/\$0.08/\$4.50), nano (\$0.20/\$0.02/\$1.25), and fast-RAG (\$0.25/\$0.025/\$1.50) pricing stack:

| Scenario | Total LLM Calls | Blended Cache Hit % | Input Cost | Output Cost | Total Cost | Input Savings | Total Savings |
|---|---:|---:|---:|---:|---:|---:|---:|
| **Baseline (Current)** | 261,694 | **50.7%** | \$179.27 | \$46.84 | **\$226.11** | — | — |
| **Tier 1 (Prompt & State)** | 261,694 | **58.2%** (+7.4 pp) | \$148.81 | \$46.84 | **\$195.65** | **-17.0%** | **-13.5%** |
| **Tier 1 + Tier 2 (Full)** | 160,988 | **82.7%** (+31.9 pp) | \$86.55 | \$44.17 | **\$130.73** | **-51.7%** | **-42.2%** |

### Where the Savings Came From (Per-Component Input Cost / 10k Sessions)

| Component | Baseline Hit % | Final Hit % | Baseline Input \$ | Final Input \$ | Reduction |
|---|---:|---:|---:|---:|---:|
| **Router** | 48.3% | **86.1%** | \$68.75 | \$27.94 | **-59.4%** |
| **Booking Agent** | 67.7% | **86.5%** | \$43.44 | \$24.98 | **-42.5%** |
| **Catalog & Cart Agent** | 67.6% | **85.6%** | \$34.58 | \$20.59 | **-40.5%** |
| **Router Sidecars** | 3.8% | **76.2%** | \$19.13 | \$4.13 | **-78.4%** |
| **RAG Q&A Agent** | 63.3% | **84.1%** | \$5.24 | \$2.96 | **-43.5%** |
| **Clarification Agent** | 20.3% | **76.4%** | \$0.51 | \$0.19 | **-62.7%** |

### Interactive Cost & ROI Estimator

Plug in your own traffic volume, average turns per session, and tenant/branch count to estimate your monthly and annual savings:

<div class="calc-widget" id="calc-widget-root">
  <div class="calc-sliders">
    <label><span>Monthly Sessions <strong id="cv-sess">100,000</strong></span><input id="ci-sess" type="range" min="10000" max="500000" step="10000" value="100000" /></label>
    <label><span>Avg Turns / Session <strong id="cv-turns">4.0</strong></span><input id="ci-turns" type="range" min="2" max="10" step="0.5" value="4" /></label>
    <label><span>Tenants / Branches <strong id="cv-ten">40</strong></span><input id="ci-ten" type="range" min="1" max="60" step="1" value="40" /></label>
  </div>
  <div class="calc-bars">
    <div class="calc-row"><div class="calc-lbl"><span>Baseline (Current)</span><span id="cr-base">&mdash;</span></div><div class="calc-track"><div id="cb-base" class="calc-fill" style="background:#ef4444;width:100%"></div></div></div>
    <div class="calc-row"><div class="calc-lbl"><span>Tier 1 (Static-First + Trailing Context)</span><span id="cr-t1">&mdash;</span></div><div class="calc-track"><div id="cb-t1" class="calc-fill" style="background:#f59e0b;width:86%"></div></div></div>
    <div class="calc-row"><div class="calc-lbl"><span>Tier 1 + Tier 2 (+ Cache Keys + Unified Guard)</span><span id="cr-t2" style="color:#10b981;font-weight:700">&mdash;</span></div><div class="calc-track"><div id="cb-t2" class="calc-fill" style="background:#10b981;width:58%"></div></div></div>
  </div>
  <div class="pc-kpis">
    <div class="pc-kpi"><small>Cache Hit Lift</small><strong id="ck-lift" style="color:#10b981">&mdash;</strong></div>
    <div class="pc-kpi"><small>Monthly Savings</small><strong id="ck-mo" style="color:#10b981">&mdash;</strong></div>
    <div class="pc-kpi"><small>Annual Savings</small><strong id="ck-yr" style="color:#10b981">&mdash;</strong></div>
  </div>
</div>

<style>
.calc-widget{background:var(--card-bg,#f8fafc);border:1px solid var(--border-color,#e2e8f0);border-radius:12px;padding:1rem 1.15rem;margin:1.5rem 0;color:var(--text-color,#1e293b);font-size:.85rem}
.calc-sliders{display:grid;grid-template-columns:repeat(auto-fit,minmax(170px,1fr));gap:.85rem;padding-bottom:.85rem;border-bottom:1px solid var(--border-color,#e2e8f0)}
.calc-sliders label{display:flex;flex-direction:column;gap:.35rem;font-size:.78rem;color:var(--text-muted-color,#64748b)}
.calc-sliders label span{display:flex;justify-content:space-between;align-items:center}
.calc-sliders strong{font-family:ui-monospace,SFMono-Regular,Menlo,monospace;color:var(--text-color,#1e293b)}
.calc-sliders input[type=range]{width:100%;accent-color:#2563eb;cursor:pointer}
.calc-bars{display:flex;flex-direction:column;gap:.65rem;margin:.85rem 0}
.calc-lbl{display:flex;justify-content:space-between;font-size:.78rem;margin-bottom:.25rem;font-family:ui-monospace,SFMono-Regular,Menlo,monospace}
.calc-lbl span:first-child{font-family:inherit;font-weight:600}
.calc-track{height:10px;border-radius:99px;background:rgba(148,163,184,.18);overflow:hidden}
.calc-fill{height:100%;border-radius:99px;transition:width .3s ease}
</style>

<script>
(function(){
  const sS=document.getElementById("ci-sess"),sT=document.getElementById("ci-turns"),sN=document.getElementById("ci-ten");
  if(!sS)return;
  function upd(){
    const sess=+sS.value,turns=+sT.value,ten=+sN.value;
    document.getElementById("cv-sess").textContent=sess.toLocaleString();
    document.getElementById("cv-turns").textContent=turns.toFixed(1);
    document.getElementById("cv-ten").textContent=ten;
    const sc=(sess/10000)*(turns/4),pen=Math.min(14,Math.log2(ten)*2);
    const h0=Math.max(32,61.3-pen),h1=Math.min(72,58.2+(turns-4)*1.4),h2=Math.min(89,82.7+(turns-4)*0.9);
    const raw=328*sc,o0=46.84*sc,o2=44.17*sc;
    const t0=raw*(1-0.895*h0/100)+o0,t1=raw*(1-0.895*h1/100)+o0,t2=raw*0.948*(1-0.895*h2/100)+o2;
    const p1=(t0-t1)/t0*100,p2=(t0-t2)/t0*100,mo=t0-t2;
    const fmt=n=>"$"+Math.round(n).toLocaleString();
    document.getElementById("cr-base").textContent=h0.toFixed(1)+"% hit · "+fmt(t0)+"/mo";
    document.getElementById("cr-t1").textContent=h1.toFixed(1)+"% hit · "+fmt(t1)+"/mo (-"+p1.toFixed(1)+"%)";
    document.getElementById("cr-t2").textContent=h2.toFixed(1)+"% hit · "+fmt(t2)+"/mo (-"+p2.toFixed(1)+"%)";
    document.getElementById("cb-t1").style.width=(t1/t0*100).toFixed(1)+"%";
    document.getElementById("cb-t2").style.width=(t2/t0*100).toFixed(1)+"%";
    document.getElementById("ck-lift").textContent="+"+(h2-h0).toFixed(1)+" pp";
    document.getElementById("ck-mo").textContent=fmt(mo);
    document.getElementById("ck-yr").textContent=fmt(mo*12);
  }
  [sS,sT,sN].forEach(el=>el.addEventListener("input",upd));
  upd();
})();
</script>

> **Sensitivity note:** In sparse multi-tenant traffic or messaging channels where users take >5 minutes between replies, real-world baseline hit rates often dip to 20–35%—making the real-world savings from Tier 1 + Tier 2 even larger than simulated here.
{: .prompt-info }

---

## Key Takeaways

1. **Instrument `cache_read` first.** Persist `cached_input_tokens` alongside `input_tokens` per agent before changing a single prompt.
2. **Treat your system prompt as an immutable binary artifact.** Any dynamic variable belongs *after* your static instructions—and mutable session state belongs *after* conversation history.
3. **Audit your sub-1,024-token sidecars.** Splitting cheap classifiers across 4–5 micro-prompts looks clean in code, but forfeits prompt caching completely and multiplies message overhead.
4. **Always run evals after moving dynamic context.** Moving runtime state into a trailing `<runtime_context>` block usually *improves* recency attention on cart/booking state, but verify tool-calling accuracy before rolling to 100% of traffic.
