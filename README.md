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

I'm a **Software Development Engineer I at Logikality**, interested in the space where AI systems meet dependable software engineering.

I like building things that do more than produce an impressive demo: systems that can explain their decisions, handle failure honestly, and make it possible to trace how an output came to be.

My current rabbit holes include **document intelligence, agent architectures, AI evaluation, backend systems, and developer tooling**.

A few things I care about:

- ✓ Evidence over assumptions.
- ✓ Deterministic checks around probabilistic model output.
- ✓ Clear contracts, observable workflows, and useful tests.
- ✓ Honest status labels — prototype, mock, and production are not synonyms.
- ✓ Making complicated systems feel understandable.

## What I work with

| Area | Tools |
|---|---|
| **Languages** | Python, TypeScript, SQL |
| **Backend** | FastAPI, Node.js, Express, PostgreSQL, SQLAlchemy, Alembic |
| **AI & LLM** | LangGraph, Anthropic SDK, Amazon Bedrock, Tavily, pgvector, Titan Embeddings |
| **Frontend** | React, Next.js, Vite, Tailwind CSS |
| **Testing** | pytest, Vitest, React Testing Library, pytest-postgresql, chdb |
| **Infrastructure & data** | Docker Compose, Vercel, Cloud Run, ClickHouse |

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

## How I think about engineering

> **Evidence grounds. Rules control. Models interpret.**

**Provenance before confidence.** If a system cannot show where a conclusion came from, it should not present that conclusion as fact.

**Insufficient is a valid answer.** A review-required state is better than a confident fabrication.

**Failure paths are part of the product.** Retries, partial failures, contradictory evidence, and rejected actions deserve explicit design and tests.

**Be precise about what is real.** Mock providers, synthetic data, incomplete integrations, and production deployments should be labelled honestly.

## Outside the terminal 🎧

I enjoy cinema, anime, history, music, sketching, badminton, cooking, and exploring unfamiliar places. I'm usually curious about how things work — whether that's a software system, a film, or a place I've never visited.

Currently trying to get a little better at building, communicating, and making time for life outside the screen.

## A little more

- **Role:** Software Development Engineer I · Logikality
- **Education:** B.Tech, Computer Science & Engineering (AI & ML) · VIT-AP University
- **Interests:** AI systems · Backend engineering · Document intelligence · Evaluation

If you're building something thoughtful around AI, reliable systems, or developer tools, I'd be happy to connect.

<p align="center">
  <a href="https://github.com/Sathvik2005">GitHub</a>
  &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/kanithi-satya-sathvik-2b3452252/">LinkedIn</a>
</p>

<p align="center">
  <sub>Made with curiosity, care, and probably too many test cases. 💙</sub>
</p>
