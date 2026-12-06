---
# the default layout is 'page'
icon: fas fa-info-circle
order: 4
---

Production AI Engineer with 2.5+ years building and operating LLM and multi-agent backend systems. I own end-to-end backend architecture, latency and cost optimization, and production reliability for a multi-channel healthcare AI platform handling ~80k sessions and ~330k traces per month across WhatsApp and web channels.

---

## Work Experience

**AI Engineer** @ PT. Bithealth Teknologi Pintar  
*Tangerang, Indonesia | February 2025 – Present*

- Own backend architecture, PR reviews, and cross-team delivery (2–3 engineer team) for a multi-channel healthcare AI platform (**Python, FastAPI, LangChain, LangGraph, GPT, Gemini, MongoDB, Redis**) serving MCU, lab, radiology, and homecare booking over WhatsApp (8x8) and web WebSockets.
- Cut production **P50 time-to-first-token from 10–12s to 2–3s** by streaming structured WebSocket responses, parallelizing operations, moving initialization to startup, and removing redundant processing.
- Reduced slow-latency traces from **~500 to <50/week (>90% drop)** by building a 5-second timeout and multi-model fallback mechanism to handle provider rate limits and latency spikes without full model migration.
- Raised **prompt cache hit rate from 50.7% to 82.7%**, cutting input token usage by **~42.2% (~$3,655/year saved)** by removing dynamic value injection from prompt prefixes and restructuring context into an append-only tail.
- Built bidirectional live-agent handoff across WhatsApp and WebSockets (text/media messaging, session/history transfer, reconnection, fallback handling, SHA-256 verification), enabling AI to resolve **75% of attended sessions**.
- Shipped a centralized WhatsApp notification API (with delivered/read/rejected callbacks), hospital-unit number unification (piloted across 4 hospitals), and an EMR-integrated deposit top-up payment agent; supported doctor-booking across **41 Siloam hospital units (26,400+ appointments, IDR 26.4B+ estimated revenue in H1 2026)** and owned production ops on AWS EC2 with Docker Compose, Nginx, Arize Phoenix, and Elastic APM.

**Jr. Prompt Engineer** @ PT. Skyshi Digital Indonesia  
*Yogyakarta, Indonesia | May 2024 – February 2025*

- Built a travel-assistant chatbot in Python (**LangChain, LangGraph, OpenAI**) delivering personalized itineraries, booking reservations, and hotel/activity recommendations.
- Cut external API and search response times **3x (from 10–12s to 2–3s)** by refactoring agent workflows and tools with async tool calls, fewer LLM hops, and caching.

**AI/ML Developer Intern** @ KLINIKOO  
*Yogyakarta, Indonesia | November 2022 – December 2022*

- Built a **YOLOv5** object detection model for early dental-problem detection (caries and stains), improving speed 3x and accuracy 15% (0.765 mAP@0.5) with Label Studio preprocessing.

---

## Core Skills

- **AI & LLM:** LangChain, LangGraph, Multi-Agent Systems, Tool Calling, Prompt Engineering, Prompt Caching, GPT, Gemini
- **Backend & Infrastructure:** Python, FastAPI, WebSockets, REST APIs, Docker, Docker Compose, Nginx, AWS EC2, Linux, GitHub Actions (CI/CD), pytest
- **Data:** SQL, PostgreSQL, MongoDB, Redis, Git
- **Observability:** Arize Phoenix, Elastic APM
- **Machine Learning:** PyTorch, scikit-learn, XGBoost

---

## Education & Awards

- **Universitas Gadjah Mada (UGM)** — Bachelor of Information Engineering (*August 2019 – November 2023*)
- **Most Scalable Algorithm** — SATRIA DATA 2022 (Big Data Competition)
- **Mastering AI Bootcamp** — Ruangguru Engineering Academy+ (*October 2023*)

---

## Contact

- **LinkedIn:** [linkedin.com/in/roby-attoillah](https://www.linkedin.com/in/roby-attoillah/)
- **GitHub:** [github.com/byrocuy](https://github.com/byrocuy)
- **Email:** [byrocuy@gmail.com](mailto:byrocuy@gmail.com)

Open to mid-level **AI Engineer**, **Applied AI Engineer**, and **LLM Backend Engineer** roles (onsite/hybrid, remote, or relocation).
