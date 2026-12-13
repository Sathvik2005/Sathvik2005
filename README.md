<!--
  Profile identity: calm blue / quiet confidence.
  Keep this README honest, specific, and easy to scan.
-->

<div align="center">
  <img src="assets/profile-header.svg" alt="Kanithi Satya Sathvik — Engineering thoughtful systems" width="100%" />
  <br/>
  <a href="https://github.com/Sathvik2005"><img src="https://img.shields.io/badge/PROFILE-SATHVIK-294B68?style=flat-square" alt="Profile"/></a>
  <img src="https://img.shields.io/badge/BASED_IN-INDIA-739FC3?style=flat-square" alt="Based in India"/>
  <img src="https://img.shields.io/badge/FOCUS-AI_%26_BACKEND-C6E0F4?style=flat-square" alt="AI and backend"/>
</div>

<p align="center">
  <em>Curious by nature. Careful by design. Always building.</em>
</p>

---

## Hey, I'm Sathvik 👋

I'm a **Software Development Engineer I at Logikality**, working across software quality, backend workflows, and AI-enabled products.

I enjoy the space where intelligent models meet dependable software engineering. The interesting part isn't just getting a model to produce an answer — it's building the surrounding system so that answer can be checked, traced, tested, and handled safely when things go wrong.

Lately, I've been spending a lot of time on **document intelligence, agent architectures, AI evaluation, backend systems, and developer tooling**.

A few things I care about:

- ✓ Evidence over assumptions.
- ✓ Deterministic checks around probabilistic model output.
- ✓ Clear contracts, observable workflows, and useful tests.
- ✓ Honest status labels — prototype, mock, and production are not synonyms.
- ✓ Making complicated systems feel understandable.

## What I work with

| Area | Tools and concepts |
|---|---|
| **Languages** | Python, TypeScript, JavaScript, Java, SQL |
| **Backend** | FastAPI, Flask, Node.js, Express, REST APIs |
| **AI & LLM** | RAG, LangGraph, Anthropic SDK, Amazon Bedrock, Transformers, Hugging Face, embeddings, semantic search, agents |
| **Machine learning** | scikit-learn, PyTorch, TensorFlow, XGBoost, classification, regression, model evaluation |
| **Frontend** | React, Next.js, Vite, Streamlit, HTML, CSS |
| **Data & storage** | PostgreSQL, MySQL, SQLite, pgvector, FAISS, ChromaDB, ClickHouse |
| **Testing & tooling** | pytest, Vitest, Playwright, Supertest, React Testing Library, Git, Docker |

## Things I've been building

A few projects that reflect the problems I enjoy working on. I value clear limitations as much as shipped features.

### 01 · [EvidenceOS](https://github.com/Sathvik2005/evidenceos)

**Research answers with receipts.**

A claim-research system designed to enforce source provenance and deterministic validation instead of trusting model confidence.

- Five-stage LangGraph workflow: claim decomposition, research, deterministic validation, evidence analysis, and evaluation.
- Retrieved-source IDs and verbatim evidence are checked before citations can reach persistence; unsupported references are rejected.
- PostgreSQL triggers enforce append-only claim history and prevent silent state overwrites.
- **Verification:** 171 backend tests against embedded PostgreSQL 16, 26 UI tests, and 10 failure-injection cases.

<sub>STATUS · Experimental MVP. Automated tests and seeded demo pass locally. Hosted PostgreSQL deployment and live-provider smoke testing remain outstanding.</sub>

**Stack:** Python · FastAPI · LangGraph · Anthropic · Tavily · PostgreSQL · React · TypeScript

---

### 02 · [MemoryOps for Schools](https://github.com/Sathvik2005/memoryops-for-schools)

**A memory layer that knows when not to trust itself.**

A persistent-memory assistant for school clubs and councils, using pgvector and Amazon Bedrock.

- Models five memory types and seven relationship types, including supersession and contradiction.
- Ranks retrieved memories using explicit similarity, confidence, verification, and recency signals.
- A deterministic grounding step strips references to records that were not retrieved and surfaces staleness or contradiction caveats.
- State-changing actions require human approval and are recorded with their approval state.

<sub>STATUS · Working prototype. End-to-end tests verify persistence against database rows. Offline providers support testing without AWS credentials.</sub>

**Stack:** TypeScript · Node.js · Express · PostgreSQL · pgvector · Amazon Bedrock · React · Vitest

---

### 03 · [CareLoad](https://github.com/Sathvik2005/careload)

**Making patient-reported friction visible, with evidence attached.**

A healthcare workload and patient check-in prototype with an evidence-backed AI classifier and role-separated access.

- Classifies reported friction across eight dimensions; each classification must include a supporting patient excerpt.
- Leaves a dimension unclassified when evidence cannot be extracted rather than inventing a score.
- Tracks typed changes across assessments, including new, increasing, and persistent friction.
- Enforces patient/professional access boundaries in routing and data access.

<sub>STATUS · Working prototype using a mock AI provider. Frontend and backend Vercel deployments verified. No real patient data; not HIPAA-eligible.</sub>

**Stack:** Python · FastAPI · SQLAlchemy · Next.js · TypeScript · Tailwind · pytest · Vitest · Docker · Vercel

---

### 04 · [StudioPulse](https://github.com/Sathvik2005/studio-pulse-for-agentic-film-)

**Agent workflows for streaming analytics — with numbers kept deterministic.**

A five-agent analytics system using ClickHouse as the source of truth for viewer telemetry.

- Separates data analysis from narrative generation: only the Analyst accesses ClickHouse and returns validated structured data.
- Uses an explicit state machine rather than an unconstrained agent loop.
- Exposes typed MCP tools for trends, quality of experience, anomalies, read-only SQL, and audit logging.
- **Verification:** 15 backend tests against a real ClickHouse query engine through chdb.

<sub>LIMITATION · Viewer data is synthetic. Governance execution and IAM lookups use local stubs. Gemini is used for summarisation, with a deterministic fallback.</sub>

**Stack:** Python · FastAPI · ClickHouse · MCP · Gemini · React · Docker Compose · Cloud Run

---

## More things I've built

A selection of earlier projects exploring different parts of applied AI and full-stack engineering.

| Project | What it explores |
|---|---|
| **Trao — AI Interview Prep Kit** | Full-stack interview preparation platform with authentication, user-owned data, REST APIs, schema validation, automated tests, and Vercel/Render deployment. |
| **SniperThink Voice AI** | Real-time voice conversations using WebRTC, Silero VAD, Faster-Whisper ASR, and an LLM fallback chain. The project reported sub-800 ms response latency. |
| **CogniNest AI — Text-to-SQL** | Natural-language database querying with Vanna 2.0 and FastAPI, SELECT-only query validation, and Plotly charts. Reported 19/20 passing evaluation questions. |
| **TwinMind Pro — Meeting Copilot** | Live meeting transcription with Whisper Large V3 and Llama 3.3 70B, contextual suggestions, chat, and JSON export. |
| **AI Resume Screening** | TF-IDF and cosine-similarity matching evaluated on 200+ resumes; reported a 60% reduction in shortlisting time. |
| **Insurance Risk Analytics** | Analysis of one million simulated insurance records using Python, Pandas, SQL, and Power BI. |
| **Heart Disease Prediction** | ML classification experiments on 1,000+ records; reported 90% accuracy. |
| **AQI Forecasting** | Regression and time-series forecasting on three years of air-quality data; reported 85% forecasting accuracy. |
| **Thyroid Disease Classification** | XGBoost and SVM experiments on 3,500+ records; reported 92% classification accuracy. |

*Metrics above are project-reported results from my project notes/resume, not independent benchmark claims.*

## How I think about engineering

> **Evidence grounds. Rules control. Models interpret.**

**Provenance before confidence.** If a system cannot show where a conclusion came from, it should not present that conclusion as fact.

**Insufficient is a valid answer.** A review-required state is better than a confident fabrication.

**Failure paths are part of the product.** Retries, partial failures, contradictory evidence, and rejected actions deserve explicit design and tests.

**Be precise about what is real.** Mock providers, synthetic data, incomplete integrations, and production deployments should be labelled honestly.

## Experience

**Software Development Engineer I · Logikality**

Working on software workflows around document intelligence and quality engineering.

- Translating product and business rules into testable scenarios.
- Building and maintaining Playwright-based end-to-end test coverage.
- Investigating reproducible defects across document workflows and application behaviour.
- Contributing to QA strategy, product clarifications, and engineering demos.

## Education

**B.Tech — Computer Science and Engineering (AI & ML)**  
VIT-AP University · 2022–2026  
CGPA: **8.45 / 10**

## Certifications & community

- Oracle Cloud Infrastructure 2025 — Generative AI Certified Professional.
- Complete AI & Machine Learning, Data Science Bootcamp — Udemy.
- AI Coder: Complete Claude Code & Coding Agents Course — Udemy.
- Machine Learning Club, VIT-AP — supported AI workshops, peer learning, and collaborative mini-projects.

## Outside the terminal 🎧

I enjoy cinema, anime, history, music, sketching, badminton, cooking, and exploring unfamiliar places. I'm usually curious about how things work — whether that's a software system, a film, or a place I've never visited.

Currently trying to get a little better at building, communicating, and making time for life outside the screen.

If you're building something thoughtful around AI, reliable systems, or developer tools, I'd be happy to connect.

<p align="center">
  <a href="https://github.com/Sathvik2005">GitHub</a>
  &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/kanithi-satya-sathvik-2b3452252/">LinkedIn</a>
</p>

<p align="center">
  <sub>Made with curiosity, care, and probably too many test cases. 💙</sub>
</p>
