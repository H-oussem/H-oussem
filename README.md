# Hi there, I'm Houssem Sassi! 👋

**Open to internship / junior software engineering opportunities**

Computer Science student at ESSTHS, University of Sousse. I design and ship **full-stack and AI-engineering systems end-to-end** — from a multi-tenant SaaS workspace running on Azure, to evidence-grounded AI developer tools with measured evaluation harnesses. I care about building things that actually work in production: tested, deployed, and honest about their limits.

---

### 🌐 Live Projects

Two of my projects are deployed and running right now — no setup needed:

| Project | Live | What it is |
|---|---|---|
| **CentraSpace** | **[centraspace.app](https://centraspace.app)** | Multi-tenant SaaS workspace platform (Slack/Notion-style) |
| **Peer Pressure** | **[peer-pressure-vli8.onrender.com](https://peer-pressure-vli8.onrender.com)** | Multi-model AI plan-review platform |

> ⏳ Peer Pressure runs on Render's free tier — the first request may take up to a minute to wake the service.

---

### 🚀 Featured Projects

#### 🏢 CentraSpace — Internal Workspace Platform &nbsp;·&nbsp; [🌐 Live](https://centraspace.app)
> 🔒 Private repository — walkthrough available on request

* **Overview:** Multi-tenant SaaS workspace platform — anyone signs up, creates a workspace, and invites teammates by email. Evolved from a single-tenant MVP through a full architecture migration.
* **Stack:** **React 19, Vite, Zustand, Tailwind CSS** · **Node.js, Express, Socket.io** · **PostgreSQL 17 + Prisma ORM**
* **AI features:** Integrated **Google Gemini** into 6 features — channel summarization, structured task extraction, smart replies, natural-language search, priority suggestion, and cross-source digest — with rate limiting, retries, and quota-aware fallbacks.
* **Security:** Ran a tenant-isolation audit during the SaaS migration, finding and fixing several cross-workspace data leaks (calendar, calls, notifications) before shipping to production.
* **Infrastructure:** Deployed on **Microsoft Azure** (App Service + PostgreSQL Flexible Server) and **Vercel** with **GitHub Actions CI/CD**. A WebSocket JWT bridge routes Socket.io directly to Azure around Vercel's proxy limitation; TURN relay via Metered.ca for **WebRTC** voice calls.
* **Features:** Real-time messaging with reactions, mentions, replies and voice notes; Kanban projects with task dependencies; shared calendar; full-text search (PostgreSQL `tsvector`/GIN); presence & directory; JWT httpOnly auth with RBAC.

#### 🧠 Peer Pressure — Multi-Model AI Plan-Review Platform &nbsp;·&nbsp; [🌐 Live](https://peer-pressure-vli8.onrender.com)
> 🔒 Private repository — walkthrough available on request

* **Overview:** An AI system that reviews an implementation plan *before* you ship it — it fans the plan out to a concurrent panel of large language models and reconciles their critiques into one structured verdict: strengths, risks, points of disagreement, and a confidence level.
* **Stack:** **Python · FastAPI · asyncio · Groq & Google Gemini APIs · Ollama · Chroma · tree-sitter · PostgreSQL + pgvector · MCP** — built end-to-end on free tiers with zero paid API spend.
* **Multi-provider orchestration:** A resilient provider router with per-model fallback chains, exponential-backoff retries, rate-limit handling, and errors normalized across heterogeneous LLM APIs — so one provider failing never sinks a review.
* **RAG over real codebases:** Structure-aware chunking with tree-sitter, vector embeddings, and semantic search — tuned against a hand-labeled evaluation set (recall@k / MRR) so reviews cite specific files and functions.
* **Agentic tooling:** A bounded tool-calling loop with sandboxed, read-only git / file / code-search tools and graceful degradation, plus a real **Model Context Protocol (MCP)** server exposing the same tools.
* **Engineering discipline:** Shipped across six delivery phases, each behind a deterministic, network-free automated test gate. CI runs the gates on every push.

#### 🛡️ Sentinel — AI Security Investigator
> 🔒 Private repository — walkthrough available on request

* **Overview:** A security tool that investigates scanner findings the way a senior engineer would — reasoning over **Bandit / pip-audit / detect-secrets** output with full repo context to decide whether each finding is actually *exploitable*. Evidence-grounded, exploitability-ranked, and explained. Not another scanner.
* **Measured results:** On the **OWASP Benchmark for Python**, raised precision from **57% → 83%** and cut the false-positive rate from **100% → 22%** (recall held at 82%) — measured by a committed, reproducible evaluation harness reporting precision / recall / FPR / FNR.
* **Deterministic evidence:** A 2-hop call-graph tracer (tree-sitter static analysis) supplies the data-flow evidence; the LLM agent reasons over that evidence and never invents the call graph. Every verdict carries a machine-assembled evidence trail, and it answers *"uncertain"* rather than over-claiming when the evidence is incomplete.
* **Learning memory:** Per-repo feedback memory (PostgreSQL + pgvector, semantic + recency ranking) learns a repository's own false-positive patterns so repeat findings are downgraded and annotated — never hidden, so a stale dismissal can't silence a real vulnerability.
* **Delivery:** Ships as a PR-triggered **GitHub Action** posting advisory inline review comments with a risk score and merge recommendation, backed by a token-gated FastAPI memory service on Render.

#### 📅 OffSync — Leave Management Platform · LEONI Msaken
> 🔒 Private repository — internal company tool, built during my internship

* **Overview:** An internal full-stack leave-management platform built solo for LEONI Msaken, replacing an ad-hoc process that gave no visibility into overlapping team leave.
* **Stack:** **Django REST Framework · React · Vite · Tailwind CSS · PostgreSQL · Celery · Redis · Docker**
* **Core value-add:** A coverage-conflict detection engine that flags overlapping discretionary leave within a department in real time, paired with a per-department staffing indicator to guide manager approval decisions.
* **Admin suite:** Employee, department, leave-type and public-holiday management, CSV data export, and an activity audit log — two features mentor-assigned, the rest self-identified through my own gap analysis of the admin role.
* **Engineering:** Async email notifications (Celery + Redis), session-based auth with rate limiting, bilingual **EN/FR** interface, and **362 backend + 147 frontend automated tests** wired into CI on every push.

---

### 🛠️ Tech Stack & Tools

#### Programming Languages
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white) ![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css&logoColor=white) ![XML](https://img.shields.io/badge/XML-005FAD?style=flat-square&logo=xml&logoColor=white)

#### Backend & Frameworks
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white) ![DRF](https://img.shields.io/badge/Django_REST_Framework-A30000?style=flat-square&logo=django&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white) ![Celery](https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-43853D?style=flat-square&logo=node.js&logoColor=white) ![Express.js](https://img.shields.io/badge/Express.js-000000?style=flat-square&logo=express&logoColor=white) ![Socket.io](https://img.shields.io/badge/Socket.io-010101?style=flat-square&logo=socket.io&logoColor=white) ![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)

#### Frontend
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) ![Zustand](https://img.shields.io/badge/Zustand-433E38?style=flat-square&logo=react&logoColor=white) ![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white) ![Bootstrap](https://img.shields.io/badge/Bootstrap-563D7C?style=flat-square&logo=bootstrap&logoColor=white) ![GSAP](https://img.shields.io/badge/GSAP-88CE02?style=flat-square&logo=greensock&logoColor=black) ![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=three.js&logoColor=white)

#### AI / LLM Engineering
![Google Gemini](https://img.shields.io/badge/Google_Gemini_API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white) ![Groq](https://img.shields.io/badge/Groq_API-F55036?style=flat-square) ![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white) ![MCP](https://img.shields.io/badge/MCP-1F2937?style=flat-square&logo=anthropic&logoColor=white) ![pgvector](https://img.shields.io/badge/pgvector-336791?style=flat-square&logo=postgresql&logoColor=white) ![Chroma](https://img.shields.io/badge/Chroma-FF6B6B?style=flat-square&logo=chromatic&logoColor=white) ![tree-sitter](https://img.shields.io/badge/tree--sitter-1F7A3D?style=flat-square&logo=treehouse&logoColor=white)

#### Databases & Data
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-00758F?style=flat-square&logo=mysql&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) ![SQL](https://img.shields.io/badge/SQL_%2F_PL%2FSQL-CC2927?style=flat-square)

#### DevOps & Cloud
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Azure](https://img.shields.io/badge/Microsoft_Azure-0078D4?style=flat-square) ![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white) ![Render](https://img.shields.io/badge/Render-46E3B7?style=flat-square&logo=render&logoColor=black) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white) ![WebRTC](https://img.shields.io/badge/WebRTC-333333?style=flat-square&logo=webrtc&logoColor=white) ![Cloudinary](https://img.shields.io/badge/Cloudinary-3448C5?style=flat-square&logo=cloudinary&logoColor=white)

#### Testing & Quality
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white) ![Testing Library](https://img.shields.io/badge/React_Testing_Library-E33332?style=flat-square&logo=testinglibrary&logoColor=white) ![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square) ![ISTQB](https://img.shields.io/badge/ISTQB_Certified-004B87?style=flat-square&logo=testinglibrary&logoColor=white) ![SAST](https://img.shields.io/badge/SAST_%2F_Security_Testing-8A1538?style=flat-square&logo=snyk&logoColor=white)

---

### 📂 Other Public Repositories

* **[TCO Automation Tool](https://github.com/H-oussem/TCO-Automation-Tool)** — the Excel automation tool from my Dräxlmaier internship (advanced formulas, pivot tables, macros).
* **[Interactive Quiz Game](https://github.com/H-oussem/quiz_game_preFinal)** — JavaScript quiz game with score tracking, timer, and Three.js integration.
* **[Nuit de l'Info 2025](https://github.com/H-oussem/Nuit_D-info2025OFFICIAL)** — team project built in under 24 hours during the national competition.
* **[Imgoster Hackathon Project](https://github.com/H-oussem/Imgost_final_project_V2)** — built under time pressure at the GDGC ISSATSo hackathon.
* **[Snake Game](https://github.com/H-oussem/Snake_Game)** — classic arcade game implementation.

---

### 🏆 Achievements & Experience

* **Industry:** Software engineering intern at **LEONI Msaken** (OffSync leave-management platform, 2026) and automation intern at **Dräxlmaier Group** (TCO tracking tool, 2025).
* **Academic Excellence:** Completed my 2nd year of the Bachelor's Degree in Computer Science with **Honors** at ESSTHS.
* **Hackathons:** **3rd place** nationally in the AI Challenge at the 24-hour **Nuit de l'Info** competition; participant at the **Imgoster Hackathon** (GDGC ISSATSo).
* **Communities:** Member of **IEEE** and the **ISIGK Robotics Club** (robot design, MicroPython automation, firmware scripting); contributor to a **Prompt Engineering** course covering AI-assisted development workflows.
* **Certification:** **ISTQB**-certified in software testing.

---

### 🌍 Languages

**Arabic** (Native) · **French** (Fluent) · **English** (Fluent) · **German** (Basic)

---

### 📬 Connect with Me

- **LinkedIn:** [linkedin.com/in/Houssem-Sassi](https://linkedin.com/in/Houssem-Sassi)
- **Email:** [housse.sassii@gmail.com](mailto:housse.sassii@gmail.com)
