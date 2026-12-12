# EDIS — Enterprise Document Intelligence System

[![CI](https://github.com/Raghur25/edis-enterprise-document-intelligence/actions/workflows/ci.yml/badge.svg)](https://github.com/Raghur25/edis-enterprise-document-intelligence/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/python-3.11%2B-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-0.165-009688)
![LangGraph](https://img.shields.io/badge/orchestration-LangGraph-1C3C3C)
![ChromaDB](https://img.shields.io/badge/vector--store-ChromaDB-orange)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

An AI-powered document intelligence platform for the **BFSI** domain (Banking, Financial
Services and Insurance). EDIS turns regulatory, insurance and financial documents into
searchable, traceable knowledge: upload and index documents, ask grounded questions with
source citations, compare versions, and analyze long reports — all through a secure,
browser-based workspace.

Built around the **SecureLife Insurance** business case: compliance, finance, operations,
product and management teams can search RBI/IRDAI regulations, HDFC Life and LIC annual
reports, internal SOPs and policy documents without manually sifting through them.

---

## Features

| Module | What it does |
|---|---|
| **Document management** | Create named knowledge bases, upload, list, index and delete documents per workspace session. |
| **Ingestion & parsing** | PDF / DOCX / TXT extraction (PyMuPDF, docx2txt) with SHA-256 manifest tracking and a cached page-text index for citation previews. |
| **Hybrid retrieval** | Dense search in ChromaDB plus a lexical SQLite FTS5 index, merged before reranking. |
| **Reranking** | Local cross-encoder by default (fastembed); optional Cohere reranker for hosted scoring. |
| **Document chat** | LangGraph workflow: small-talk routing, query rewriting, retrieval, grounded answer with citations. |
| **Streaming responses** | Server-sent events stream chat replies as they are generated. |
| **Enterprise knowledge chat** | Multi-document, multi-turn RAG with chat history and named conversations you can rename or delete. |
| **Source verification** | Answers cite document name, page number and excerpt, with the cited page's extracted text retrievable for verification. |
| **Document intelligence** | Summarization, classification, metadata extraction and report analysis. |
| **Document comparison** | Semantic difference between two versions of a document, with per-user instruction defaults. |
| **Background jobs** | Large uploads, analysis and comparison run as bounded background work (`202 Accepted` + job polling) instead of blocking the request. |
| **Saved reports** | Generated results are stored, reviewable, and exportable as PDF or DOCX. |
| **Result reviews** | Review decisions are recorded alongside the report they belong to. |
| **Security** | Local accounts (SQLite + JWT), per-user document isolation, same-origin checks, request budgets, structured audit logs. |
| **Observability** | structlog request logging with request IDs, provider-neutral error translation, opt-in LangSmith tracing. |
| **Evaluation** | Offline evaluation harness that scores groundedness and citation accuracy against a synthetic handbook. |

## Tech stack

- **API:** FastAPI 0.165 + Uvicorn (ASGI), Starlette
- **Orchestration:** LangChain 1.8 + LangGraph 1.2
- **LLM providers:** Groq, OpenAI (or any OpenAI-compatible server), Google Gemini
- **Embeddings:** Hugging Face (`fastembed`, BAAI bge), OpenAI-compatible, or Google
- **Vector store:** ChromaDB
- **Lexical index:** SQLite FTS5
- **Reranking:** fastembed `TextCrossEncoder` (local) or Cohere
- **Parsing:** PyMuPDF (PDF), docx2txt (DOCX)
- **Export:** ReportLab (PDF), python-docx (DOCX)
- **Auth:** PyJWT, SQLite account store
- **Logging / tracing:** structlog, optional LangSmith
- **Testing:** pytest + httpx (`requirements-dev.txt` also installs flake8, bandit, pip-audit)

## Project structure

```
app/
├── main.py                     # FastAPI app factory, middleware, exception handling, /docs and /api-reference
├── api/
│   ├── routes.py               # document portal endpoints (/api/...)
│   └── auth_routes.py          # signup / login / logout / account (/api/auth/...)
├── ai_module/
│   ├── document_ingestion.py   # upload reading, parsing, chunking
│   ├── document_analysis.py    # summarization / classification
│   ├── document_compare.py     # version comparison
│   ├── document_chat.py        # chat helpers: query rewrite, small talk, direct answers
│   ├── document_chat_graph.py  # LangGraph workflow for retrieval-grounded chat
│   ├── retrieval.py            # dense + lexical retrieval, merge and rerank
│   ├── lexical_index.py        # per-knowledge-base SQLite FTS5 index
│   ├── reranking.py            # local cross-encoder and Cohere rerankers
│   ├── prompt_manager.py       # prompt templates
│   ├── evals.py                # offline document-chat evaluation harness
│   └── schemas.py              # Pydantic request/response models
├── config/config.py            # typed settings read from environment variables
├── security.py                 # auth dependencies and request guards
├── services/
│   ├── accounts.py             # user store and password handling
│   ├── document_workflows.py   # analysis / comparison orchestration
│   ├── session_storage.py      # session manifests and per-user storage
│   ├── background_jobs.py      # bounded, owner-scoped background work
│   ├── conversations.py        # conversation routing and history
│   ├── document_result_cache.py# process-local cache for successful workflow results
│   ├── instruction_defaults.py # per-user Analysis / Compare instructions
│   ├── report_export.py        # PDF / DOCX report export
│   ├── request_limits.py       # SQLite-backed request budgets
│   └── result_reviews.py       # saved reports and their review decisions
├── utils/
│   ├── custom_exception.py     # domain exceptions
│   ├── custom_logger.py        # structlog configuration
│   ├── model_provider.py       # LLM / embedding provider factory
│   ├── langsmith_tracing.py    # opt-in tracing with request correlation
│   ├── provider_errors.py      # SDK error translation
│   └── request_logging.py      # request outcome logging
└── ui/                         # static workspace (HTML / CSS / JS)
documents/                      # sample BFSI dataset (RBI, IRDAI, HDFC Life, LIC)
tests/                          # pytest suite
data_downloading_script/        # dataset fetcher + standalone Streamlit downloader
deploy/                         # ECS task definition
```

## Getting started

### Prerequisites

- Python 3.11+ (CI runs 3.11; the Docker image uses 3.12)
- An LLM API key (Groq by default) and an embedding provider

### Install

```bash
git clone https://github.com/Raghur25/edis-enterprise-document-intelligence.git
cd edis-enterprise-document-intelligence
python -m venv .venv
# Windows:        .venv\Scripts\activate
# macOS / Linux:  source .venv/bin/activate
pip install -r requirements.txt
```

For tests and linting, install the development requirements instead — they include the
runtime requirements:

```bash
pip install -r requirements-dev.txt
```

### Configure

```bash
copy .env.example .env      # Windows
# cp .env.example .env      # macOS / Linux
```

Edit `.env` and set at least the LLM and embedding provider:

```dotenv
LLM_PROVIDER=groq
GROQ_API_KEY=...

EMBEDDING_PROVIDER=huggingface
HF_TOKEN=...
```

`LLM_PROVIDER` accepts `groq`, `openai` or `google`. With `openai` you can point
`OPENAI_BASE_URL` at any OpenAI-compatible server (vLLM, LiteLLM, Ollama). Set
`CHAT_LLM_PROVIDER` to run chat on a different provider than analysis.

> `.env` is gitignored and is never committed. `.env.example` documents every option,
> including the request, retrieval and tracing knobs listed under Configuration.

### Run

```bash
uvicorn app.main:app --host 0.0.0.0 --port 8080
```

Open <http://localhost:8080>, sign up, create a knowledge base and upload documents.

| Page | URL |
|---|---|
| Product landing page | <http://localhost:8080/> |
| Workspace | <http://localhost:8080/workspace> |
| Project documentation (this README, rendered) | <http://localhost:8080/docs> |
| Interactive API reference (Swagger UI) | <http://localhost:8080/api-reference> |
| OpenAPI schema | <http://localhost:8080/openapi.json> |

### Run with Docker

A `Dockerfile` is included; it runs as a non-root user. Configuration still comes from `.env`:

```bash
docker build -t edis .
docker run --env-file .env -p 8080:8080 edis
```

### Run the standalone downloader

```bash
streamlit run data_downloading_script/streamlit_app.py
```

## API overview

All portal endpoints are under `/api` and require an authenticated browser session.
Account endpoints are under `/api/auth`.

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/health` | Service health |
| POST | `/api/auth/signup` | Create an account |
| POST | `/api/auth/login` | Sign in |
| POST | `/api/auth/logout` | Sign out |
| GET | `/api/auth/session` | Current browser session |
| GET | `/api/auth/account` | Account settings |
| PUT | `/api/auth/account/password` | Change password |
| PUT | `/api/auth/account/theme` | Save theme preference |
| GET | `/api/sessions` | List knowledge bases |
| POST | `/api/sessions` | Create a knowledge base |
| GET | `/api/sessions/{id}` | Knowledge base detail |
| DELETE | `/api/sessions/{id}` | Delete a knowledge base |
| POST | `/api/sessions/from-uploads` | Create a knowledge base from uploaded files |
| POST | `/api/sessions/{id}/documents` | Upload and index documents |
| DELETE | `/api/sessions/{id}/documents/{document_hash}` | Delete one document |
| GET | `/api/sessions/{id}/documents/{document_hash}/pages/{page}` | Cited page text |
| POST | `/api/sessions/{id}/dataset` | Index the server dataset |
| GET | `/api/dataset/files` | List the server dataset |
| POST | `/api/dataset/knowledge-bases` | Build a knowledge base from the dataset |
| GET | `/api/jobs/{job_id}` | Background job status |
| POST | `/api/sessions/{id}/chat` | Document-grounded chat |
| POST | `/api/sessions/{id}/chat/stream` | Streamed document chat (SSE) |
| POST | `/api/chat` | Stateless general chat |
| POST | `/api/chat/stream` | Streamed general chat (SSE) |
| GET | `/api/conversations` | List conversations |
| GET | `/api/conversations/{id}` | Conversation detail |
| PUT | `/api/conversations/{id}` | Rename a conversation |
| DELETE | `/api/conversations/{id}` | Delete a conversation |
| POST | `/api/analyze` | Analyze a document (may return `202` with a job) |
| POST | `/api/compare` | Compare two document versions (may return `202` with a job) |
| GET | `/api/instructions` | Instruction defaults |
| PUT | `/api/instructions/{workflow}` | Save instruction defaults |
| GET | `/api/reports` | List saved reports |
| GET | `/api/reports/{review_id}` | Saved report |
| GET | `/api/reports/{review_id}/download` | Export a report as PDF or DOCX |
| GET | `/api/reviews/{review_id}` | Review state |
| PUT | `/api/reviews/{review_id}` | Submit a review decision |

Endpoints that queue work return `202 Accepted` with a job id; poll `/api/jobs/{job_id}`.

## Configuration

All settings are read from environment variables — see `.env.example` for the full list.
Key options:

| Variable | Default | Purpose |
|---|---|---|
| `LLM_PROVIDER` | `groq` | `groq`, `openai` or `google` |
| `CHAT_LLM_PROVIDER` | *(inherits)* | Optional provider override for chat only |
| `GROQ_API_KEY` / `GROQ_CHAT_MODEL` | — / `qwen/qwen3.8-27b` | Groq credentials and model |
| `OPENAI_API_KEY` / `OPENAI_BASE_URL` / `OPENAI_CHAT_MODEL` | — / — / `gpt-4.1-mini` | OpenAI or OpenAI-compatible LLM |
| `GOOGLE_API_KEY` / `GOOGLE_CHAT_MODEL` | — / `gemini-3.5-flash-lite` | Google Gemini |
| `EMBEDDING_PROVIDER` | `huggingface` | `huggingface`, `openai` or `google` |
| `HF_TOKEN` | — | Hugging Face token for `fastembed` |
| `VECTOR_BACKEND` | `chroma` | Vector store |
| `RETRIEVAL_MIN_SIMILARITY` | `0.35` | Dense-search score cut-off |
| `RETRIEVAL_DENSE_CANDIDATES` | `20` | Dense candidates before merging |
| `RETRIEVAL_LEXICAL_CANDIDATES` | `20` | Lexical candidates before merging |
| `RETRIEVAL_CONTEXT_SIZE` | `4` | Passages sent to the model |
| `RETRIEVAL_RERANKER` | `local` | `local`, `cohere` or off |
| `RETRIEVAL_RERANKER_MODEL` | *(blank)* | Cross-encoder model id |
| `COHERE_API_KEY` | — | Required when the reranker is Cohere |
| `REQUESTS_PER_MINUTE` / `REQUESTS_PER_DAY` | `30` / `100` | Per-user request budgets |
| `AUTH_ATTEMPTS_PER_MINUTE` | `10` | Login attempt budget |
| `MAX_BACKGROUND_JOBS_PER_USER` | `2` | Concurrent background jobs |
| `MODEL_TEMPERATURE` / `MODEL_TIMEOUT_SECONDS` / `MODEL_MAX_RETRIES` | `0` / `30` / `1` | Provider behaviour |
| `LANGSMITH_TRACING` | `false` | Opt-in tracing |
| `LANGSMITH_API_KEY` / `LANGSMITH_PROJECT` / `LANGSMITH_ENDPOINT` | — | Tracing target |
| `AUTH_MODE` | `sqlite` | `sqlite`, `local` or `jwt` (production requires `jwt`) |
| `APP_ENV` | `development` | `development`, `test` or `production` |
| `CORS_ORIGINS` | `localhost:8080` | Explicit allowed origins (wildcard disabled) |

## Sample dataset

`documents/` ships a small BFSI sample so the app works immediately:

- `01_RBI` — RBI Commercial Banks KYC Directions
- `02_IRDAI` — IRDAI Master Circular on Life Insurance Products
- `03_HDFC_Life` — HDFC Life Annual Report 2024-25
- `04_LIC` — LIC Annual Report 2020-21

Use `data_downloading_script/download_document.py` to fetch additional public documents.

## Testing

```bash
pip install -r requirements-dev.txt
pytest
```

The suite covers API security and isolation, the chat graph, ingestion recovery, report
export, request logging, provider configuration and the documentation page.

Retrieval quality can be checked offline. The harness indexes a synthetic handbook and
scores each turn for groundedness, citations and retrieval behaviour:

```bash
python -m app.ai_module.evals
```

It prints a JSON report and exits non-zero if any case fails. The same requirements file
installs the linters used in CI (`flake8`, `bandit`, `pip-audit`).

## Acknowledgements

The problem statement and overall reference architecture come from the Enterprise Document
Intelligence System course project (<https://github.com/sunnysavita10/project-01-Enterprise-document-intelligent-system>).
This repository is an independent implementation and adaptation of that design.

## License

Released under the [MIT License](LICENSE).

## Security notes

- Secrets live only in `.env` (gitignored, never committed).
- No wildcard CORS; same-origin checks on state-changing requests.
- Per-user document isolation; JWT auth mode is required in production.
- Per-user request and login-attempt budgets are enforced server-side.
- Structured logs never contain API keys or document contents; provider errors are
  translated before they reach the client.
