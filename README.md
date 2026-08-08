# SEC-10K-gen-ai

> **Citation-Grounded SEC Filing Intelligence & 10-K Analysis Engine**

SEC-10K-gen-ai is an AI-powered financial research assistant designed for investment analysts, portfolio managers, and equity researchers. It automates SEC 10-K document intake, indexing, and retrieval—enabling plain-English research queries with strict citation enforcement and 1-click source verification.

---

## 📸 Product Demo

![SEC-10K-gen-ai Interface Demo](docs/assets/demo.png)

*Example: Multi-year cross-filing analysis of NVIDIA's Data Center business with grounded, numbered source citations linked directly to SEC 10-K passages.*

---

## ✨ Key Features

- **🛡️ Strict Grounding & Citation Validation:** Zero-hallucination agent architecture. Every assertion in the response is validated and cited to the exact filing, fiscal year, and document section.
- **⚡ Hybrid Retrieval Engine (RRF):** Combines dense vector similarity search (`pgvector` with cosine distance) and sparse keyword retrieval (Postgres Full-Text Search) fused via **Reciprocal Rank Fusion (RRF)**.
- **📊 SEC Table & Section Parsing:** Preserves financial statements, footnotes, and multi-column tables during markdown conversion and semantic chunking.
- **💬 Real-Time Streaming UI:** Fast token-by-token response streaming with interactive citation chips, collapsible source excerpt sheets, and suggestion prompts.
- **🔐 Multi-Tenant Authentication & Thread Persistence:** Supabase Auth (JWT bearer token validation) with isolated per-user chat threads and message history in PostgreSQL.
- **🚀 Production-Ready & Automated CI/CD:** Fully containerized with Docker, Caddy reverse proxy, and GitHub Actions test & build pipelines.

---

## 🏛️ System Architecture

![SEC-10K-gen-ai System Architecture](docs/assets/architecture.png)

### Data & Query Flow

1. **Ingestion Pipeline:** SEC EDGAR 10-K filings are downloaded, converted to structured Markdown, segmented using structure-aware chunking with table extraction, and embedded via OpenAI embeddings into Supabase `pgvector`.
2. **Hybrid Search:** User questions trigger parallel dense vector queries and Postgres full-text keyword queries, re-ranked dynamically with Reciprocal Rank Fusion ($k=60$).
3. **Agent Reasoning & Grounding:** A PydanticAI assistant synthesizes retrieved passages and runs a strict citation grounding validator before emitting verified markdown.
4. **Interactive Delivery:** The React frontend streams the response and renders interactive citation chips that slide open full source passages for immediate verification.

---

## 🛠️ Technology Stack

| Layer | Technology | Purpose |
|---|---|---|
| **Frontend** | React 18, Vite, TypeScript | Modern, responsive single-page web app |
| **Styling & UI** | Tailwind CSS, Radix UI / shadcn | High-performance design system with dark/light themes |
| **Backend** | Python 3.12, FastAPI, PydanticAI | Async REST API, agent orchestration & streaming |
| **Database** | Supabase PostgreSQL, `pgvector` | User auth, persistent chat storage & vector embeddings |
| **Migrations** | SQLAlchemy, Alembic | Declarative database schema and versioned migrations |
| **Retrieval** | Hybrid Search (pgvector + FTS + RRF) | High-precision retrieval over 10-K disclosures |
| **Package Managers** | `uv` (Python), `pnpm` (Node) | Ultra-fast, deterministic dependency management |
| **CI / CD** | GitHub Actions, Docker, Caddy | Automated testing, linting, and container builds |

---

## 📁 Repository Layout

```text
.
├── .github/workflows/   # Automated CI/CD pipelines (Pytest, Ruff, ESLint, Build)
├── backend/             # FastAPI service & PydanticAI agent
│   ├── alembic/         # Database migrations
│   ├── app/             # Application code (API routes, retrieval, grounding, assistant)
│   ├── ingest/          # SEC chunking, table extraction, and embedding pipeline
│   ├── scripts/         # Verification and smoke test scripts
│   └── tests/           # Comprehensive Pytest test suite (90+ tests)
├── frontend/            # Vite + React + TypeScript SPA
│   ├── src/components/  # Chat interface, citations, and UI primitives
│   ├── src/hooks/       # Streaming transport and auth session hooks
│   └── src/pages/       # Authentication and chat views
├── data/                # SEC filing crawler and markdown conversion scripts
└── docs/                # Architecture specs, client briefs, and setup guides
    ├── assets/          # Diagrams and application screenshots
    └── guides/          # Supabase, backend, frontend, and Railway deployment guides
```

---

## 🚀 Getting Started

### Prerequisites

| Tool | Version | Purpose |
|---|---|---|
| [Python](https://www.python.org/downloads/) | 3.12+ | Backend runtime |
| [uv](https://docs.astral.sh/uv/) | Latest | Fast Python package installer |
| [Node.js](https://nodejs.org/) | 20+ (LTS) | Frontend runtime |
| [pnpm](https://pnpm.io/) | Latest | Frontend package manager |
| [Supabase Account](https://supabase.com/) | Free tier | PostgreSQL database with `pgvector` |

---

### 1. Backend Setup

1. Navigate to the backend directory and copy the environment template:
   ```bash
   cd backend
   cp .env.example .env
   ```
2. Configure `backend/.env` with your Supabase connection and LLM API keys:
   ```ini
   SUPABASE_URL=https://<your-project>.supabase.co
   SUPABASE_ANON_KEY=<your-anon-key>
   SUPABASE_SERVICE_ROLE_KEY=<your-service-role-key>
   DATABASE_URL=postgresql://postgres:<password>@db.<your-project>.supabase.co:5432/postgres
   OPENAI_API_KEY=sk-...
   ALLOWED_ORIGINS=http://localhost:5173
   ```
3. Install dependencies and apply database migrations:
   ```bash
   uv sync
   uv run alembic upgrade head
   ```
4. Start the backend development server:
   ```bash
   uv run uvicorn app.main:app --reload --port 8000
   ```

---

### 2. Frontend Setup

1. Navigate to the frontend directory and copy the environment template:
   ```bash
   cd frontend
   cp .env.example .env
   ```
2. Configure `frontend/.env`:
   ```ini
   VITE_API_BASE_URL=http://localhost:8000
   VITE_SUPABASE_URL=https://<your-project>.supabase.co
   VITE_SUPABASE_ANON_KEY=<your-anon-key>
   ```
3. Install dependencies and start the Vite dev server:
   ```bash
   pnpm install
   pnpm dev
   ```
4. Open [http://localhost:5173](http://localhost:5173) in your browser.

---

## 📥 Ingestion: Crawling & Indexing SEC Filings

SEC-10K-gen-ai includes standalone scripts to download and index 10-K filings from SEC EDGAR:

1. **Download 10-K filings:**
   ```bash
   uv run data/download.py
   ```
2. **Convert HTML filings to Markdown:**
   ```bash
   uv run data/convert_to_markdown.py
   ```
3. **Load document metadata into database:**
   ```bash
   cd backend
   uv run python -m ingest.load_source_documents
   ```
4. **Chunk, extract tables, and generate embeddings:**
   ```bash
   uv run python -m ingest.chunk_and_embed --all
   ```

---

## 🧪 Testing & Code Quality

Run tests and linters across the stack:

```bash
# Backend tests and static analysis
cd backend
uv run pytest -m "not integration"
uv run ruff check .

# Frontend linter, type check, and production build
cd ../frontend
pnpm lint
pnpm build
```

---

## 🚢 Deployment

Detailed deployment guides are available in the [docs/guides/](docs/guides/) directory:
- [Supabase Setup Guide](docs/guides/supabase-setup.md)
- [Railway Deployment Guide](docs/guides/railway-deployment.md)
- [Backend Configuration](docs/guides/backend-setup.md)
- [Frontend Configuration](docs/guides/frontend-setup.md)
