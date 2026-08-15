# ADR-003: Add a cross-encoder re-ranking stage after vector retrieval

**Status:** Accepted  
**Date:** 2025-08-15  
**Author:** Gagan

---

## Context

In a basic RAG system, retrieval works like this: embed the user's question into a vector, search the vector database for the top-K most similar chunks, pass those chunks to the LLM. The similarity is measured by cosine distance between the question vector and each chunk vector.

This works well in general, but has a known weakness: **bi-encoder models** (the models used to create embeddings) are optimised for speed, not precision. They compare a question and a chunk *independently* — the model never sees both at the same time. This means it can miss nuanced semantic matches and return chunks that are topically related but not actually useful for answering the specific question.

We noticed this during testing: the top-5 results from Qdrant sometimes contained 2–3 chunks that were clearly irrelevant to the specific question, even though they were from the right document. The LLM then used this irrelevant context, which hurt answer quality.

---



## Options considered



### Option 1 — Plain vector search (top-K from Qdrant only)

Return the top-5 chunks by cosine similarity and pass them directly to the LLM.

**Problems:**

- Bi-encoder embeddings optimise for fast search across millions of vectors. They are not optimised for precision on a small candidate set.
- The model that created the embeddings (e.g. all-MiniLM-L6-v2) is relatively small and trades off precision for speed.
- In testing, answer faithfulness scores averaged 0.61 with plain retrieval — below our 0.75 threshold.



### Option 2 — Increase top-K retrieval

Retrieve top-20 instead of top-5, giving the LLM more context.

**Problems:**

- More context = longer prompt = higher latency and higher chance of the LLM getting confused or drifting from the relevant information.
- LLMs have a finite context window. Stuffing 20 chunks in can push out other important content.
- This is a brute-force fix, not a precision fix. You still have irrelevant chunks — just more of them.



### Option 3 — Cross-encoder re-ranking ✅ (chosen)

Retrieve a larger candidate set (top-10) from Qdrant quickly, then score each candidate using a cross-encoder model that sees the **question and chunk together**. Keep only the top-3 highest-scoring chunks.

---



## Decision

We added a **cross-encoder re-ranking stage** using the `cross-encoder/ms-marco-MiniLM-L-6-v2` model from Hugging Face.

**How it works:**

1. Embed the user's question → search Qdrant → retrieve top-10 chunks (fast, approximate).
2. Pass each of the 10 (question, chunk) pairs to the cross-encoder. The cross-encoder reads them together and outputs a relevance score from 0 to 1.
3. Sort by relevance score → keep top-3 → pass to LLM.

**Why cross-encoders are more precise:**

A bi-encoder embeds question and chunk separately and compares the resulting vectors. A cross-encoder takes the question and chunk as a single concatenated input and computes their relevance jointly. This lets the model attend to specific words in the question when reading the chunk, which is far more accurate — but too slow to run over millions of vectors.

The two-stage approach gets the best of both: Qdrant handles the fast broad search, the cross-encoder handles the precise final selection.

---



## Trade-offs accepted

- **Added latency.** Running a cross-encoder over 10 candidates adds ~150–400ms per query depending on hardware. We measured p50 query latency increasing from 320ms to 510ms after adding re-ranking. This is acceptable — the answers are meaningfully better.
- **Additional model download.** The cross-encoder model (~80MB) is downloaded on first run via sentence-transformers. It is cached locally after that.
- **More compute per query.** On CPU-only machines, re-ranking 10 candidates takes longer. On machines with a GPU, this is negligible. We document the hardware recommendation in the README.

---



## Results

After adding re-ranking, we measured the following improvement across 50 test questions:


| Metric            | Before re-ranking | After re-ranking |
| ----------------- | ----------------- | ---------------- |
| Context precision | 0.58              | 0.81             |
| Faithfulness      | 0.61              | 0.79             |
| Answer relevancy  | 0.70              | 0.84             |
| Combined score    | 0.63              | 0.81             |


These numbers are also why our self-healing threshold is set at 0.75 — it sits between the "before" and "after" states, so a score below 0.75 reliably indicates a retrieval problem worth fixing.

---



## Consequences

- Retrieval is now a two-stage process: `searcher.py` (Qdrant, top-10) → `reranker.py` (cross-encoder, top-3).
- The self-healing pipeline targets the retrieval stage first when quality drops — it re-ingests with a different chunk size to improve what Qdrant returns before the re-ranker sees it.
- In future, the re-ranker model can be swapped for a larger cross-encoder (e.g. `cross-encoder/ms-marco-MiniLM-L-12-v2`) for even better precision if latency budget allows.

