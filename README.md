# Self-Healing Distributed RAG Pipeline

A production-hardened Retrieval-Augmented Generation (RAG) system that doesn't just answer questions — it evaluates every answer it gives and automatically repairs itself when quality drops.

---

## What is RAG in the first place?

Think of RAG as giving an LLM a "cheat sheet" before it answers. Instead of relying on what the model memorized during training, you first find the most relevant documents from your own data, stuff them into the LLM's context window, and then ask it to answer using only those.

This project is the production-hardened, self-repairing version of a standard RAG pipeline.

---

## Architecture Overview

![Query and Ingestion Pipeline Flow](images/query-pipeline-flow.png)

## The Two Pipelines Inside This Project

There are really two separate flows running at different times.

### 1. Ingestion Pipeline (runs once, when documents are added)

- Reads raw files (PDFs, Confluence pages, API docs)
- Splits them into small overlapping chunks — imagine cutting a book into 500-word pages with 100-word overlaps so context isn't lost at the cuts
- Converts each chunk into a vector embedding — a list of numbers that captures the semantic meaning
- Stores those vectors in **Qdrant**

### 2. Query Pipeline (runs on every user question, in real time)

- The user's question is also converted to a vector
- **Qdrant** finds the top-k chunks whose vectors are most "similar" (mathematically close)
- A **re-ranker** reorders those chunks by relevance — this is the improvement over basic RAG
- The chunks go to **Ollama** (a local LLM), which reads them and writes a grounded answer with source citations

---

## What Makes It "Distributed"

The word "distributed" here means the ingestion workload is spread across multiple worker processes. When you upload 10,000 documents, you don't process them one by one — you put them into a **Celery** task queue backed by **Redis**, and multiple workers pick them up and process in parallel. This is what shows you didn't just build the happy path — you thought about scale.

---

## The Self-Healing Part — The Real Differentiator

![Self-Healing Eval Pipeline](images/self-healing-eval.png)

The self-healing part is what separates this from a basic RAG system. Every single answer the system produces is automatically evaluated on three dimensions:

**Context precision** asks: *"Did we actually retrieve the right chunks?"*
If someone asks about Kubernetes deployments but the retriever pulled chunks about Docker networking, the precision is low. This usually means the chunking strategy was wrong — chunks were too large and mixed topics.

**Faithfulness** asks: *"Did the LLM make things up, or did it stick to what the chunks actually said?"*
This is hallucination detection. You compare what the LLM said against the source chunks it was given. If the LLM said "the API supports 100 concurrent connections" but no chunk mentioned that number, faithfulness is low.

**Answer relevancy** asks: *"Did the answer actually address the question?"*
Sometimes the retriever pulls real, faithful chunks, but they're about a tangentially related topic. The answer sounds authoritative but misses the point.

When the combined score drops below a threshold (say **0.75**), the system doesn't just log a warning — it automatically fires a Celery background task to re-ingest that document with a different chunking strategy, re-embeds it, and updates Qdrant. That's the **"self-healing"** — the pipeline fixes itself without human intervention.

---

## Tech Stack Mapping (Azure → Local/Open-Source)

| Tool | Replaces | Cost | Purpose |
|---|---|---|---|
| **Ollama** | Azure OpenAI | Free, runs on your CPU/GPU | LLM inference (self-hosted) |
| **Qdrant** | Azure Cognitive Search | Free, runs in Docker | Vector store & similarity search |
| **Redis** | Azure Cache | Free, runs in Docker | Message broker backing the task queue |
| **Celery** | Azure Service Bus | Free, Python library | Distributed task queue for parallel ingestion |
| **Prometheus + Grafana** | Azure Monitor | Free, runs in Docker | Observability & metrics dashboards |
| **FastAPI** | Azure API Management | Free, Python library | API layer |
| **RAGAS** | No Azure equivalent | Free, Python library | Automatic quality scoring & self-healing trigger (Context Precision, Faithfulness, Answer Relevancy) |

The delta from a standard Azure-based RAG setup: replace Azure services with local, free equivalents, add parallel ingestion workers with Celery + Redis, and bolt on the eval pipeline. The eval pipeline is the genuinely new piece — it's what makes this project stand out.

---

## Project Structure

```
rag-platform/
  src/                          — all application code
    api/
      main.py                   — FastAPI app, routes, startup
      models.py                 — Pydantic request/response models
      dependencies.py           — shared deps (qdrant client, etc)
    ingestion/
      chunker.py                — PDF → chunks (configurable size)
      embedder.py                — text → vectors (sentence-transformers)
      vector_store.py           — Qdrant CRUD operations
      pipeline.py                — orchestrates chunker → embedder → store
    retrieval/
      searcher.py                — query embedding + Qdrant search
      reranker.py                — cross-encoder re-ranking (top 10 → top 3)
      generator.py                — build prompt + call Ollama
    workers/
      celery_app.py               — Celery config, Redis broker setup
      tasks.py                    — process_document, reingest_document tasks
    eval/
      scorer.py                   — RAGAS: precision, faithfulness, relevancy
      health_check.py             — threshold logic, triggers heal task
      database.py                 — SQLite: store all scores + timestamps
    monitoring/
      metrics.py                  — Prometheus counters, histograms, gauges
  tests/
    test_ingestion.py             — chunker, embedder, vector store tests
    test_retrieval.py             — search, re-rank, generator tests
    test_eval.py                  — scoring, threshold, heal trigger tests
    test_api.py                   — endpoint integration tests
    conftest.py                   — shared fixtures (test PDFs, mock clients)
  docs/
    decisions/
      ADR-001-why-qdrant.md
      ADR-002-why-celery.md
      ADR-003-why-reranking.md
    architecture.png              — Excalidraw export
    BENCHMARK.md                  — your load test numbers
  docker/
    prometheus.yml                — scrape config
    grafana-dashboard.json        — exported dashboard
    Dockerfile                    — multi-stage build for the API
  .github/
    workflows/
      test.yml                   — runs pytest on every push
  docker-compose.yml               — api, worker, qdrant, redis, prometheus, grafana
  requirements.txt                 — prod dependencies
  requirements-dev.txt             — pytest, httpx, faker
  .env.example                     — OLLAMA_URL, QDRANT_URL, REDIS_URL
  .gitignore
  README.md                        — your portfolio centrepiece
```

---

## Summary

This system takes a standard RAG pipeline and adds two things that make it production-grade:

1. **Scale** — distributed ingestion via Celery + Redis workers
2. **Reliability** — an automatic eval loop that detects bad answers and re-ingests the source document with a better chunking strategy, without any human intervention
