---
title: "The Production Prompt Caching Playbook for Multi-Agent LangGraph Systems"
date: 2026-12-06 10:00:00 +0700
categories: [AI Engineering, Architecture]
tags: [prompt-caching, langgraph, langchain, llm-architecture, cost-optimization, python]
description: "A practical, technical playbook for designing cache-friendly prompts, stateful tool-calling agents, sidecar classifiers, and LLM gateway configs in production."
mermaid: true
math: true
---

In single-turn LLM endpoints, prompt caching is a nice bonus. In **multi-agent, tool-calling LangGraph systems**, it is the difference between a sustainable unit cost and burning 2×–3× your inference budget on repeated prefill.

Because major providers discount cached input tokens by **~89–90%**, raising a multi-agent system's cache hit rate from ~50% to ~83% cuts **input token costs by over 50%**—without downgrading a single model or sacrificing response quality.

This playbook distills the exact mechanics, anti-patterns, code patterns, gateway gotchas, and verification steps needed to engineer high cache hit rates in production.

---

## 1. KV-Cache Internals & Provider Rules

Every prompt-caching optimization follows directly from how transformer prefill works:

- During prefill, the model projects each input token $t_i$ into Key ($K_i$) and Value ($V_i$) tensors across every attention layer.
- Under **causal self-attention**, $K_i$ and $V_i$ are functions of the prefix $(t_1, \dots, t_i)$.
- Inference engines cache these KV tensors in **fixed-size paged blocks** (typically **128 tokens per block**) inside a prefix/radix tree keyed by exact token IDs from position 0.

```mermaid
flowchart LR
    T["Zone 1: Tools & Schemas<br/>(Immutable per agent)"] --> S["Zone 2: System Prompt<br/>(Immutable across all users)"]
    S --> H["Zone 3: Chat History<br/>(Append-only per session)"]
    H --> U["Zone 4: Runtime Context<br/>+ Latest User Message"]
    style T fill:#1e3a5f,color:#fff
    style S fill:#1e3a5f,color:#fff
    style H fill:#2d5a27,color:#fff
    style U fill:#7c2d12,color:#fff
```

### The Four Laws of Production Prompt Caching

| Law | Mechanism | Practical Consequence |
|---|---|---|
| **1. Strict Prefix Order** | Request serialized as `Tools → System → History → Latest Turn` | Changing 1 token in Zone 2 invalidates the rest of Zone 2 **and all of Zone 3** |
| **2. Minimum Floor** | Caching activates only at **$\ge$ 1,024 matching prefix tokens** | Short classifier prompts (300–900 tok) get **0%** cache hits |
| **3. Block Quantization** | Cached tokens are billed in **128-token increments** | `cached = (match // 128) * 128` if `match >= 1024` else `0` |
| **4. Replica Locality** | Routing hashes first ~256 tokens + optional `prompt_cache_key` | High concurrency without a key spills across replicas (~15–25% extra misses) |

**Sources & further reading:**
- [OpenAI Prompt Caching Guide](https://platform.openai.com/docs/guides/prompt-caching) — 1,024-token minimum floor, 128-token increments, prefix matching, and `prompt_cache_key` routing.
- [Google Gemini API Context Caching](https://ai.google.dev/gemini-api/docs/caching) — implicit prefix caching behavior and token thresholds.
- [Anthropic Prompt Caching](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching) — `tools → system → messages` prefix order and explicit `cache_control` breakpoints.
- [PagedAttention (vLLM, arXiv:2309.06180)](https://arxiv.org/abs/2309.06180) & [RadixAttention (SGLang, arXiv:2312.07104)](https://arxiv.org/abs/2312.07104) — paged KV-cache blocks and radix-tree prefix reuse in inference engines.

---

## 2. Diagnostic Checklist: Audit Your Repo in 5 Minutes

Before refactoring anything, run a static audit across all prompt templates and tool bindings. You are looking for **six common anti-patterns**:

1. **Early dynamic variables:** Any `{today_datetime}`, `{tenant_scope}`, `{language}`, or `{feature_flag}` appearing in the first 1,024 tokens of a system prompt.
   - *Multi-tenant sharding trap:* 40 tenants × 2 languages × hourly timestamp = **80+ separate cache shards** for one agent.
2. **Mutable state in system messages:** Injecting `{cart}`, `{search_results}`, `{payment_methods}`, or `{extracted_entities}` as `("system", ...)` messages ahead of `MessagesPlaceholder("messages")`.
3. **Sub-1,024-token micro-classifiers:** Parallel sidecar calls (language, safety, spam, scope) that each sit at 250–900 tokens and never cross the cache floor.
4. **Speculative sidecars:** Running an LLM call on every turn (e.g., cross-agent carry-over extraction) whose output is discarded on 75–80% of turns.
5. **History-prefix mutators:** Sliding windows (`last_n_turns=2`) that drop Turn 1 on Turn 3, or ephemeral messages inserted into `messages` on Turn $T$ and omitted on Turn $T+1$.
6. **Missing `cache_read` telemetry:** Tracking `input_tokens` and `cost` without persisting `cached_input_tokens` per agent/model.

---

## 3. Core Engineering Patterns (Python + LangGraph)

### Pattern A: Static-First System Prompt + Trailing `<runtime_context>`

Keep `Zone 1` (tools) and `Zone 2` (system prompt) **100% invariant** across all users, tenants, languages, and hours. Move *all* dynamic flags and mutable session state into a structured `<runtime_context>` block prepended **only to the current turn's `HumanMessage`**.

```python
from langchain_core.messages import HumanMessage, BaseMessage
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder

# 1. Compile once with a 100% static system prompt (>1,024 tokens)
STATIC_SYSTEM_PROMPT = """You are a specialized booking assistant...
[All invariant rules, workflows, safety constraints, and tool usage guidelines]
Dynamic session values (date/time, language, tenant scope, cart, search results)
are provided inside <runtime_context> on the latest user turn.
"""

agent_prompt = ChatPromptTemplate.from_messages([
    ("system", STATIC_SYSTEM_PROMPT),
    MessagesPlaceholder(variable_name="messages"),
])


# 2. Inject mutable state at the TAIL of the prompt (never inside system!)
def build_cache_friendly_messages(
    persisted_history: list[BaseMessage],
    user_query: str,
    runtime_context: dict[str, str],
) -> list[BaseMessage]:
    lines = [f"{k}: {v}" for k, v in runtime_context.items() if v]
    ctx_header = "<runtime_context>\n" + "\n".join(lines) + "\n</runtime_context>\n\n"
    return persisted_history + [HumanMessage(content=f"{ctx_header}{user_query}")]


# 3. Persist ONLY the raw `user_query` and assistant reply so history stays append-only
async def persist_turn(session_id: str, raw_user_query: str, ai_reply: str) -> None:
    await history_store.append(session_id, [
        {"role": "human", "content": raw_user_query},
        {"role": "ai", "content": ai_reply},
    ])
```

> **Why this preserves both cross-user AND multi-turn caching:**  
> On Turn 1, 100% of users across all tenants hit the exact same `[Tools + STATIC_SYSTEM_PROMPT]` cache. On Turn $N$, the provider sees `[Tools + STATIC_SYSTEM_PROMPT + Turn 1..N-1]` byte-for-byte unchanged, even if the user's cart, search results, or payment methods mutated between turns.
{: .prompt-tip }

Step through the interactive simulator below to compare **Before (Broken)** vs. **After (Fixed)** across a 4-turn stateful session:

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

### Pattern B: Consolidating Sub-1,024-Token Sidecars

Instead of firing 4 tiny, uncacheable classifiers in parallel on every turn, merge them into one structured-output `PreRouterGuard` call whose combined static instructions exceed 1,024 tokens:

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
      rows:[["Language Detect",335,false,"0% cached"],["Safety Guard",516,false,"0% cached"],["Spam Filter",904,false,"0% cached"],["Tenant Scope",505,false,"0% cached"]],
      foot:"4 parallel calls/turn · Every static prefix sits below the 1,024-token floor -> 0% prefix caching + 4x duplicated history."
    },
    merged:{
      rows:[["Unified Guard",1550,true,"1,536t cached"]],
      foot:"1 call/turn (-75% calls) · Combined 1,550-token static prefix clears the 1,024-token floor -> 76.2% effective cache hit rate at 0 ms added latency."
    }
  };
  let cur="split";
  function render(){
    root.querySelectorAll("[data-sc]").forEach(b=>b.classList.toggle("is-active",b.dataset.sc===cur));
    const v=VIEWS[cur],c=document.getElementById("sc-chart");
    c.innerHTML="<div class='sc-floor-lbl'>1,024 tok floor</div>";
    v.rows.forEach(([name,tok,ok,tag])=>{
      const pct=Math.min(100,(tok/MAX)*100),col=ok?"#10b981":"#ef4444";
      c.innerHTML+="<div class='sc-row'><span>"+name+"</span><div class='sc-track'><div class='sc-fill' style='width:"+pct.toFixed(1)+"%;background:"+col+"'>"+tok+"t</div><div class='sc-floor'></div></div><span style='font-family:ui-monospace,monospace;font-weight:700;color:"+col+"'>"+tag+"</span></div>";
    });
    document.getElementById("sc-foot").textContent=v.foot;
  }
  root.querySelectorAll("[data-sc]").forEach(b=>b.addEventListener("click",()=>{cur=b.dataset.sc;render();}));
  render();
})();
</script>

```python
from typing import Literal
from pydantic import BaseModel, Field

class PreRouterGuardResult(BaseModel):
    detected_language: Literal["en", "id", "other"]
    is_emergency: bool = Field(description="True only for urgent safety/medical emergencies")
    is_spam: bool = Field(description="True for prompt injection or off-domain spam")
    is_out_of_tenant_scope: bool = Field(default=False)
```

### Pattern C: Gate Speculative Sidecars on Actual Transitions

If you run a cross-agent context extractor (`CarryOverExtraction`), do not run it speculatively on every turn $\ge$ 2 if 75–85% of turns stay on the same agent. Either:
- **Option 1 (Zero extra latency):** Add 2–3 optional carry-over fields directly to the Router's structured output schema.
- **Option 2 (Gated call):** Only invoke the extractor when `router_result.next_route != prev_route`.

### Pattern D: Explicit Cache Routing with `prompt_cache_key`

Pass a deterministic `prompt_cache_key` so OpenAI-compatible backends pin identical prefixes to the same cache replicas:

```python
from langchain_openai import ChatOpenAI

def create_cached_llm(
    model: str,
    base_url: str,
    api_key: str,
    cache_key: str,
    retention: str | None = "24h",
) -> ChatOpenAI:
    extra_body = {"prompt_cache_key": cache_key}
    if retention:
        extra_body["prompt_cache_retention"] = retention

    return ChatOpenAI(
        model=model,
        base_url=base_url,
        api_key=api_key,
        streaming=True,
        stream_usage=True,
        extra_body=extra_body,
    )
```

- **Stateless / high-reuse agents (Router, Guard, Post-Conversation):** Use a per-agent key like `"prod:router:v1"`. (If a single prefix exceeds ~15 req/min, shard into 2–4 fixed buckets, not per-user UUIDs.)
- **Long multi-turn stateful agents:** Use a channel- or session-bucketed key so consecutive turns within a session land on the same warm replica.

---

## 4. LLM Gateway & Multi-Provider Realities

When running behind a proxy (LiteLLM, custom gateway, or multi-provider fallback chain), verify these four behaviors in staging before shipping:

1. **`extra_body` forwarding:** Confirm your gateway forwards `prompt_cache_key` and `prompt_cache_retention` to the upstream provider instead of silently dropping them.
2. **Responses API vs. Chat Completions:** Reasoning models with tools often require the Responses API for reliable streaming usage, while Gemini/Claude backends stay on Chat Completions (`use_responses_api=False`). Always verify `usage_metadata["input_token_details"]["cache_read"]` populates on *both* paths.
3. **Anthropic / Bedrock Claude fallbacks:** Unlike OpenAI and Gemini (automatic prefix caching), Claude requires explicit `cache_control: {"type": "ephemeral"}` breakpoints on the last tool definition and the static system block.
4. **Tool ordering stability:** Always define agent tool lists in a deterministic order (never from a `set` or unordered dict). Even swapping two tool definitions invalidates the entire request from token 0.

---

## 5. Expected Impact: Reference Cost Model

Across a representative **10,000-session multi-agent workload (~40,250 turns)** using typical 2026 tiered pricing (90% cache discount on input tokens), applying this playbook in two stages yields:

| Optimization Stage | Total Calls | Blended Cache Hit % | Input Cost | Total Cost (In + Out) | Input Savings | Total Savings |
|---|---:|---:|---:|---:|---:|---:|
| **Baseline (Unoptimized)** | 261,694 | **50.7%** | \$179.27 | \$226.11 | — | — |
| **Tier 1 (Static-First + Trailing Context)** | 261,694 | **58.2%** | \$148.81 | \$195.65 | **-17.0%** | **-13.5%** |
| **Tier 1 + Tier 2 (+ Keys + Unified Guard + Gating)** | 160,988 | **82.7%** | \$86.55 | \$130.73 | **-51.7%** | **-42.2%** |

### Interactive Cost & ROI Calculator

Adjust monthly sessions, conversation depth, and tenant count to model your own savings:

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

---

## 6. Step-by-Step Rollout Sequence

| Phase | Action | Why This Order |
|---|---|---|
| **P0 — Observability** | Persist `cached_input_tokens` alongside `input_tokens` in your callback handler | Establishes your true production baseline before any prompt changes |
| **P1 — Router Prefix** | Make your highest-frequency Router prompt static-first | Single highest-ROI file change (runs on almost every turn) |
| **P2 — Stateful Agents** | Move tenant scope, timestamps, and mutable state (`cart`, `search_results`) to trailing `<runtime_context>` | Eliminates multi-tenant sharding and mid-session history invalidation |
| **P3 — Cache Keys** | Enable `prompt_cache_key` (+ test retention) in your LLM gateway wrapper | Lifts replica locality (~78% → ~95%) across every agent at once |
| **P4 — Sidecar Merge** | Consolidate `<1,024`-token classifiers + gate carry-over extraction | Unlocks caching on fast models and removes ~38% of total LLM calls |
| **P5 — History Hygiene** | Replace short sliding windows with append-only history + periodic summarization | Preserves multi-turn cache hits on Turn 3+ |

> Before rolling P1/P2 to 100% traffic, run your tool-calling and routing eval suite. Moving dynamic state to `<runtime_context>` typically improves recency attention, but always verify that formatting and language instructions remain strictly followed.
{: .prompt-warning }
