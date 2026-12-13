<!-- Calm blue · quiet confidence · thoughtful engineering -->

<div align="center">
  <img src="assets/profile-header.svg" alt="Kanithi Satya Sathvik — Engineering thoughtful systems" width="100%" />
  <p><em>Curious by nature. Careful by design. Always building.</em></p>
  <p>
    <a href="https://satya-sathvik-portifolio.vercel.app/"><strong>Portfolio ↗</strong></a>
    &nbsp;·&nbsp;
    <a href="https://www.linkedin.com/in/kanithi-satya-sathvik-2b3452252/">LinkedIn</a>
    &nbsp;·&nbsp;
    <a href="https://github.com/Sathvik2005">GitHub</a>
    &nbsp;·&nbsp;
    <a href="mailto:kanithisathvik@gmail.com">Email</a>
  </p>
</div>

---

## Hey, I'm Sathvik 👋

I'm a **Software Development Engineer I at Logikality**, interested in AI systems, backend engineering, and the craft of building dependable software.

I enjoy the space where intelligent models meet real-world constraints: evidence that can be traced, outputs that can be validated, workflows that can be tested, and failures that are handled deliberately.

Currently exploring **document intelligence, agent architectures, AI evaluation, and developer tooling**.

- ✓ Evidence over assumptions.
- ✓ Deterministic checks around probabilistic systems.
- ✓ Clear contracts, observable workflows, and useful tests.
- ✓ Honest engineering: prototypes, mocks, and production are not the same thing.

## Explore my work

My portfolio brings together my projects, experiments, and engineering journey.

<div align="center">
  <a href="https://satya-sathvik-portifolio.vercel.app/">
    <img src="https://img.shields.io/badge/VISIT_MY_PORTFOLIO-Explore_projects_%26_work-294B68?style=for-the-badge&logo=vercel&logoColor=white" alt="Visit my portfolio"/>
  </a>
</div>

## My toolkit

| Focus | Tools |
|---|---|
| **Languages** | Python · TypeScript · JavaScript · Java · SQL |
| **Backend** | FastAPI · Flask · Node.js · Express · REST APIs |
| **AI / ML** | LangGraph · RAG · Anthropic · Amazon Bedrock · Hugging Face · PyTorch · TensorFlow · scikit-learn |
| **Frontend** | React · Next.js · Vite · Streamlit |
| **Data** | PostgreSQL · MySQL · SQLite · pgvector · FAISS · ChromaDB · ClickHouse |
| **Testing & tools** | pytest · Vitest · Playwright · Supertest · Docker · Git |

## Selected work

A few projects that show the kinds of problems I like solving.

### [EvidenceOS](https://github.com/Sathvik2005/evidenceos)
**Research answers with receipts.**

A claim-research system where source provenance and deterministic validation matter more than model confidence.

- Five-stage LangGraph workflow with a dedicated deterministic validation step.
- Verbatim evidence and retrieved-source IDs are checked before citations can be persisted.
- PostgreSQL triggers enforce append-only claim history.
- **Tests:** 171 backend · 26 UI · 10 failure-injection cases.

<sub>Experimental MVP · Tests and seeded demo pass locally; hosted database deployment and live-provider smoke test remain outstanding.</sub>

Python · FastAPI · LangGraph · Anthropic · PostgreSQL · React · TypeScript

---

### [MemoryOps for Schools](https://github.com/Sathvik2005/memoryops-for-schools)
**A memory layer that knows when not to trust itself.**

A persistent-memory assistant using pgvector and Amazon Bedrock.

- Five memory types and seven relationship types, including supersession and contradiction.
- Retrieval ranking combines similarity, confidence, verification, and recency.
- Deterministic grounding removes references to records that were never retrieved.
- Human approval is required for state-changing actions.

<sub>Working prototype · End-to-end tests verify persistence against database rows; offline providers support testing without AWS credentials.</sub>

TypeScript · Node.js · PostgreSQL · pgvector · Bedrock · React

---

### [CareLoad](https://github.com/Sathvik2005/careload)
**Patient-reported friction, with evidence attached.**

A healthcare workload and check-in prototype with an evidence-backed AI classifier and role-separated access.

- Classifies reported friction across eight dimensions with supporting patient excerpts.
- Leaves dimensions unclassified when evidence is insufficient.
- Tracks new, increasing, and persistent friction across assessments.
- Enforces patient/professional access boundaries.

<sub>Working prototype · Uses a mock AI provider; deployments verified. No real patient data; not HIPAA-eligible.</sub>

Python · FastAPI · Next.js · TypeScript · SQLAlchemy · pytest · Vitest

---

### [StudioPulse](https://github.com/Sathvik2005/studio-pulse-for-agentic-film-)
**Agent workflows for streaming analytics — with deterministic numbers.**

A five-agent analytics system using ClickHouse as the source of truth for viewer telemetry.

- Explicit state-machine workflow rather than an unconstrained agent loop.
- Only the Analyst accesses ClickHouse and returns validated structured data.
- Typed MCP tools support trends, QoE, anomaly, read-only SQL, and audit queries.
- **Tests:** 15 backend tests against a real ClickHouse query engine via chdb.

<sub>Limitation · Viewer data is synthetic; Governance execution and IAM lookups use local stubs.</sub>

Python · FastAPI · ClickHouse · MCP · Gemini · React · Docker

---

## Other projects

A mix of full-stack products, applied AI systems, and machine-learning experiments.

| Project | What I explored |
|---|---|
| **[Trao — AI Interview Prep Kit](https://github.com/Sathvik2005/Trao--The-AI-Interview-Prep-Kit)** · [Live app](https://trao-the-ai-interview-prep-kit.vercel.app) | Full-stack interview preparation, company research, editable study kits, authentication, persistent data, and deployed APIs. |
| **[SniperThink Voice AI](https://github.com/Sathvik2005/realtime-voice-ai-infrastructure-SniperThink)** | Real-time WebRTC conversations, Silero VAD, Faster-Whisper, streaming TTS, and an OpenAI → Ollama → rules fallback chain. |
| **[CogniNest AI — Text-to-SQL](https://github.com/Sathvik2005/AI-powered-Natural-Language-to-SQL-system-using-Vanna-2.0-COGNINEST-AI)** | Natural-language database queries with Vanna 2.0 and FastAPI, SELECT-only validation, and Plotly charts. Resume-reported evaluation: 19/20 questions. |
| **[TwinMind Pro — Meeting Copilot](https://github.com/Sathvik2005/AI-powered-meeting-assistant-with-live-suggestions-and-chat-interface-Twinmind)** | Live transcription with Whisper, contextual meeting suggestions, chat, and session export. |
| **[AI Resume Screening](https://github.com/Sathvik2005/Ai-resume-screening-system-using-python-and-streamlit-aicte-)** | Resume matching with TF-IDF and cosine similarity. Resume-reported evaluation: 200+ resumes and 60% less shortlisting time. |
| **[Heart Disease Classification](https://github.com/Sathvik2005/Heart_disease_classification)** | Supervised classification using clinical attributes from the Cleveland heart-disease dataset. |
| **[AQI Forecasting](https://github.com/Sathvik2005/Air-Quality-Index-Prediction-aicte-)** | Air-quality prediction using regression and machine-learning models. |
| **[Thyroid Classification](https://github.com/Sathvik2005/Thyroid-Classification)** | Classification experiments using XGBoost and SVM. |
| **Insurance Risk Analytics** | Exploratory analysis of one million simulated insurance records using Python, Pandas, SQL, and Power BI. |

*Performance figures for the earlier projects are reported in my resume/project notes and are not independent benchmark claims. The project links above point to the public repositories I could verify.*

## Engineering principles

> **Evidence grounds. Rules control. Models interpret.**

- **Provenance before confidence.** A conclusion should be traceable to its source.
- **Insufficient is a valid answer.** A review-required state is better than fabricated certainty.
- **Failure paths are first-class.** Retries, partial failures, and rejected actions deserve tests.
- **Be precise about what is real.** Label mocks, synthetic data, and incomplete integrations honestly.

## A little about me

**Experience** — Software Development Engineer I, Logikality  
**Education** — B.Tech, Computer Science & Engineering (AI & ML), VIT-AP University · CGPA 8.45/10  
**Certifications** — Oracle Cloud Infrastructure 2025: Generative AI Certified Professional; AI & ML and Claude Code courses.

Outside the terminal, I'm into **cinema, anime, history, music, sketching, badminton, cooking, and exploring new places**. Still learning, still curious, and trying to make room for life beyond the screen.

---

<div align="center">
  <a href="https://satya-sathvik-portifolio.vercel.app/"><strong>Portfolio</strong></a>
  &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/kanithi-satya-sathvik-2b3452252/">LinkedIn</a>
  &nbsp;·&nbsp;
  <a href="mailto:kanithisathvik@gmail.com">Get in touch</a>
  <br/><br/>
  <sub>Made with curiosity, care, and probably too many test cases. 💙</sub>
</div>
