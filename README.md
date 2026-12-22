# RAG

The design and backend skeleton for a multi-tenant RAG assistant over business data.

> **Status: paused at the foundations.** The scope, architecture and decision records are written, and the FastAPI skeleton has settings, logging, error handling and tests. **Retrieval and answering are not built here.** For a working system, see [ExcelRAG](https://github.com/Sarthak-builds/ExcelRAG).

## What is here

| Path | Contents |
|---|---|
| [`docs/prd/PRD.md`](docs/prd/PRD.md) | Product requirements |
| [`docs/architecture/`](docs/architecture/) | High-level design, data flows, failure handling |
| [`docs/adr/`](docs/adr/) | Decision records: tenant isolation, data boundaries, layering |
| `backend/` | FastAPI skeleton: domain, application, adapters and interfaces |

## Run the tests

Needs [uv](https://docs.astral.sh/uv/).

```bash
cd backend
uv sync
uv run pytest
```
