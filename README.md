# CogEn — Cognitive Engine

> **A Neuro-Symbolic Cognitive Engine Beyond RAG**

Instead of merely building a system that fetches information efficiently, the goal here is to build a system that *stores* knowledge intelligently and *retrieves* it with deep contextual understanding. CogEn is a cognitive engine that tracks how beliefs evolve over time, detects contradictions, and proactively asks questions — capabilities that standard RAG pipelines fundamentally lack.

This is a demo page for the engine that will power all my future projects, where you can see how the engine works internally. You can find a read-only demo at [cog-en.mayden.studio](https://cog-en.mayden.studio) (an admin account is required for full access). While chat functionality is restricted for guests, you can observe how conversations from other sessions are ultimately reflected in the belief graph. For example, you can see how each statement—"I like meat", "I still love meat", and "but I like vegetables, these days."—is represented and evolves across different time axes (here, different conversation sessions).

> This repository is a public overview of a private project. Source code is not included.

---

## Tech Stack

### Backend

| Component | Technology | Purpose |
|---|---|---|
| Language | Python 3.11+ | Async-first with type hints |
| API Framework | FastAPI | REST endpoints with automatic validation |
| Graph DB | Neo4j (Cypher + APOC) | Dual-layer memory, EC reasoning, vector search |
| Document DB | MongoDB | Raw conversation logs, sync tracking |
| Cache | Redis | Session state, working memory, gap tracking |
| Vector Search | Neo4j Vector Index | Entity & proposition embedding (nomic-embed-text-v1.5, 384d) |
| LLM | 3-tier system (Fast/Balanced/Quality) | Ollama (gemma3:12b / qwen3:32b), OpenAI, Anthropic |

### Frontend

| Component | Technology | Purpose |
|---|---|---|
| Framework | Next.js (App Router) | React-based with server components |
| State | Jotai | Atom-based state management |
| Styling | TailwindCSS | Utility-first CSS |
| Graph Viz | @xyflow/react (React Flow v12) | Interactive belief graph with dagre layout |

### Infrastructure

| Component | Technology | Purpose |
|---|---|---|
| Containerization | Docker & Docker Compose | Multi-container orchestration (App, DBs, Cache) |
| Hosting | Oracle Cloud (OCI) | Production serving environment |

---

## Test Coverage

829 tests across backend unit and integration suites:

| Category | Tests | Scope |
|---|---|---|
| Unit | ~500+ | Domain models, EC logic, graph operations, pipeline stages, LLM prompts |
| Integration | ~300+ | Neo4j transactions, full pipeline cycles, API endpoints, archival/recall |
| Frontend | ~50+ | React components, debug panel, graph visualization, navigation |



---

## Author

**Yongseog (Jayden) Jung**
MSc Knowledge, Information and Data Science — University College London
[jayden.chmod@gmail.com](mailto:jayden.chmod@gmail.com)
