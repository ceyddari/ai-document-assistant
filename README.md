# AI Document Assistant

**Chat with your PDFs, privately.** Upload documents, ask questions in plain language, and get
answers that cite the exact document and page they came from.

It is a full-stack Retrieval-Augmented Generation (RAG) app in which every model runs on your own
machine through [Ollama](https://ollama.com), so your documents are never sent to an outside service.

> The interface and the answers are in Turkish, and keyword search is tuned for Turkish text.

## Features

- **Cited answers**: every answer links back to the document, page and passage it relies on.
- **Citation checking**: claims are compared with the source text. When the evidence is thin, you
  get a partial answer instead of an invented one.
- **Hybrid search**: vector similarity (pgvector) combined with PostgreSQL full-text search, plus an
  optional local reranker.
- **Summaries and comparisons**: each section is summarized after upload, so a summary covers the
  whole document. Comparison questions search each side separately.
- **Real conversations**: follow-up questions use the chat history, and answers stream as they are
  written.
- **Personal or team use**: sign up on your own or with an organization. Each workspace sees only
  its own documents and chats.
- **Document library**: folders, duplicate detection, background processing and retry on failure.

## How it works

```mermaid
flowchart TB
    subgraph Indexing
        direction LR
        A[PDF] --> B[Extract text<br/>page by page] --> C[Split into<br/>chunks] --> D[Embed<br/>BGE-M3]
    end
    subgraph Answering
        direction LR
        F[Question] --> G[Rewrite using<br/>chat history] --> H[Hybrid<br/>search] --> I[Generate answer<br/>Qwen3 8B] --> J[Check<br/>citations] --> K[Answer<br/>+ sources]
    end
    Indexing --> E[(PostgreSQL + pgvector)] --> Answering
```

Clear-cut questions take a fast path and stream right away. Ambiguous ones, comparisons, and drafts
that fail the citation check go through a stricter verification step.

## Tech stack

| Layer | Technologies |
| --- | --- |
| Backend | Python 3.13, FastAPI, SQLAlchemy 2 (async), Alembic |
| Database | PostgreSQL 17, pgvector |
| AI | Ollama, Qwen3 8B, BGE-M3, LangChain, ONNX Runtime (optional reranker) |
| Frontend | React 19, TypeScript, Vite |
| Tooling | Docker Compose, Pytest, Ruff |

## Quick start

You only need [Docker Desktop](https://www.docker.com/products/docker-desktop/) and
[Ollama](https://ollama.com). The first run downloads about 6 GB of models and takes a few minutes.

**Windows:** double-click `start-local.cmd`.

**macOS / Linux:**

```bash
ollama pull bge-m3 && ollama pull qwen3:8b && docker compose up -d --build
```

Then open <http://127.0.0.1:5173>. The interactive API docs are at <http://127.0.0.1:8000/docs>.

To stop the app, run `docker compose down`. Your documents and data are kept.

## Configuration

The defaults work out of the box. To change them, copy [`.env.example`](.env.example) to `.env`.
The most useful settings:

| Variable | Purpose |
| --- | --- |
| `OLLAMA_LLM_MODEL` | Model that writes the answers (`qwen3:8b`) |
| `OLLAMA_EMBEDDING_NUM_GPU` | `0` runs embeddings on the CPU, recommended for 8 GB GPUs |
| `RAG_ADAPTIVE_QUALITY` | `false` sends every question through full verification |
| `RAG_SECTION_SUMMARIES` | Summarizes each section in the background after upload |
| `RAG_RERANK_ENABLED` | Turns on the local reranker (see below) |
| `MAX_UPLOAD_SIZE_MB` | Maximum PDF size (`10`) |

<details>
<summary><b>Enable the optional reranker</b></summary>

The reranker reorders the top search results on the CPU when no source clearly stands out. Download
its weights once:

```bash
docker compose run --rm --no-deps api python scripts/evaluate_retrieval.py --prepare-reranker
```

Then set `RAG_RERANK_ENABLED=true` in `.env` and run `docker compose up -d --build api`.

</details>

## Development

<details>
<summary><b>Run locally with hot reload</b></summary>

Requires Python 3.13, Node.js, Docker Desktop and Ollama with both models pulled. The commands are
for PowerShell.

```powershell
docker compose stop web api
docker compose up -d db

py -V:3.13 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -e ".\apps\api[dev]"
Copy-Item .env.example .env   # skip if you already have one

python -m alembic -c apps/api/alembic.ini upgrade head
python -m uvicorn app.main:app --app-dir apps/api --reload
```

In a second terminal:

```powershell
cd apps/web
npm install
npm run dev
```

</details>

<details>
<summary><b>Tests and evaluation</b></summary>

```powershell
python -m ruff check apps/api
python -m pytest apps/api/tests
```

`apps/api/scripts/evaluate_retrieval.py` measures search and answer quality against your own test
cases. The case format is described at the top of the script.

</details>

```
apps/api      FastAPI backend: routes, services, models, migrations, tests
apps/web      React + TypeScript interface
compose.yaml  PostgreSQL, API and web containers
```

## Roadmap

- Member invitations and organization management
- Persistent job queue for background work
- OCR for scanned PDFs
- Observability and production deployment
