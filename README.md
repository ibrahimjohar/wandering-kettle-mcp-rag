# The Wandering Kettle — Knowledge Assistant (MCP · RAG · ReAct)

AI Engineering — Assignment 3 (individual)
**Ibrahim Johar Farooqi** · 23K-0074 · BAI-7A · FAST-NUCES Karachi

A question-answering assistant for the fictional café *The Wandering Kettle*.
It retrieves café information from a ChromaDB vector store, exposes retrieval
as MCP tools, connects an LLM to those tools (RAG), and extends the one-shot
tool call into an iterative ReAct agent.

> **Starter code.** This project builds on
> [t-ishii66/mcp-rag-from-scratch](https://github.com/t-ishii66/mcp-rag-from-scratch)
> (imported at commit `8d5093b`), as required by the assignment. The first
> commit in this repository is the unmodified starter code; every later commit
> is my own work, so `git log` / `git diff` against that commit shows exactly
> what I changed. The step-by-step tutorial lives on the
> [original site](https://t-ishii66.github.io/mcp-rag-from-scratch/).

---

## Repository layout

| Path | What it is | Assignment part |
|------|-----------|-----------------|
| `steps/01_chromadb.py` | Vector DB example: embed, store, search | A |
| `steps/02_mcp_raw.py` | MCP in raw JSON-RPC over stdio | B |
| `steps/03_mcp_sdk.py` | MCP with the official Python SDK | B |
| `steps/04_rag.py` | LLM + MCP tool call → grounded answer | C |
| `src/server/` | MCP server (`search`, `list_documents`, `get_document`) + indexer | A–D |
| `src/client/` | Interactive client from the starter | C |
| `agent/` | **Iterative ReAct agent** (my implementation) | D |
| `data/documents/` | The 7 café source documents | — |
| `results/part_a…part_d/` | Logs, traces and test outputs used in the report | A–D |
| `report/` | Report (PDF/DOCX) | — |
| `tests/` | Starter test suite | — |

## Setup

Requirements: Docker (with Compose) and ~4 GB free disk for the models.

```bash
docker compose up -d                                   # app + ollama containers
docker compose exec ollama ollama pull qwen3:1.7b      # LLM for Parts C and D
docker compose exec app uv run pytest                  # sanity check (no LLM needed)
```

The embedding model (`intfloat/multilingual-e5-small`) downloads automatically
on first use. To try a different LLM, set `OLLAMA_MODEL`, e.g.
`OLLAMA_MODEL=qwen3:4b`.

## Running each part

```bash
# Part A — RAG pipeline
docker compose exec app uv run python steps/01_chromadb.py
docker compose exec app uv run python tools/query_chromadb.py   # interactive search

# Part B — MCP
docker compose exec app uv run python steps/02_mcp_raw.py
docker compose exec app uv run python steps/03_mcp_sdk.py

# Part C — LLM + RAG
docker compose exec app uv run python steps/04_rag.py

# Part D — ReAct agent
docker compose exec app uv run python agent/react_agent.py      # (in progress)
```

## Status

- [ ] Part A — RAG pipeline + retrieval improvement
- [ ] Part B — MCP (raw JSON-RPC + SDK) trace
- [ ] Part C — LLM + RAG, missing-information test
- [ ] Part D — iterative ReAct agent
- [ ] Report and demo video

## Deliverables

- **Report:** `report/` (added on completion)
- **Demo video:** link added on completion
