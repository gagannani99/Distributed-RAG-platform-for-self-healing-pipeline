# ADR-001: Use Qdrant as the vector database

**Status:** Accepted  
**Date:** 2025-08-15  
**Author:** Gagan

---

## Context

The RAG platform needs a vector database to store and search document embeddings. When a user asks a question, we embed the question and search for the most semantically similar chunks. The choice of vector DB affects search speed, accuracy, scalability, and operational complexity.

We evaluated three options before deciding.

---

## Options considered

### Option 1 — ChromaDB

ChromaDB is the most popular choice in RAG tutorials. It is easy to set up (pure Python, no Docker needed) and works well for small projects.

**Problems:**

- Not designed for production workloads. Struggles beyond a few hundred thousand vectors.
- No built-in support for filtering by metadata at scale.
- Limited monitoring and observability.
- No concept of distributed deployment or sharding.



### Option 2 — FAISS (Facebook AI Similarity Search)

FAISS is a library, not a database. It is extremely fast for pure vector search and is used inside large systems at Meta.

**Problems:**

- It is a library, not a server. You have to build persistence, APIs, and metadata filtering yourself.
- No REST API out of the box — hard to integrate across services.
- No native support for real-time updates. Rebuilding the index on every new document is expensive.
- Not suitable as a standalone microservice.



### Option 3 — Qdrant ✅ (chosen)

Qdrant is a purpose-built vector database written in Rust. It runs as a Docker container with a REST + gRPC API, supports rich metadata filtering, and has production-grade features like sharding and replication.

---



## Decision

We chose **Qdrant** for the following reasons:

1. **Docker-native.** Runs as a container with one line: `docker run qdrant/qdrant`. Integrates cleanly into our docker-compose setup alongside Redis and the FastAPI app.
2. **REST + gRPC API.** The Python client (`qdrant-client`) wraps both. Our FastAPI service and Celery workers can talk to Qdrant over the network — no shared memory or process coupling.
3. **Metadata filtering.** We store `source_file`, `chunk_index`, and `text` alongside each vector. Qdrant lets us filter search results by source file — this is essential for the self-healing pipeline, which needs to delete and re-insert all vectors for a specific document.
4. **Production scalability.** Qdrant supports HNSW indexing (fast approximate nearest neighbour search), sharding across nodes, and replication. If we scale to 1M+ documents, we can shard without changing application code.
5. **Free and open source.** Runs entirely locally with no API keys, no costs, and no data leaving the machine.

---



## Trade-offs accepted

- **More services to run.** Qdrant adds one container to docker-compose. This is a minor overhead.
- **Heavier than ChromaDB for local dev.** On machines with less than 8GB RAM, Qdrant can feel slow to start. ChromaDB would start faster.
- **Less tutorial coverage.** Most RAG tutorials use ChromaDB, so copy-pasting code from online sources requires adaptation.

---



## Consequences

- All vector operations go through `src/ingestion/vector_store.py`, which wraps the `qdrant-client`.
- The self-healing pipeline's delete-and-reingest pattern relies on Qdrant's `delete` by filter — this would not be possible with FAISS.
- Future scaling (if needed) can use Qdrant Cloud without changing the application code — just swap the connection URL.

