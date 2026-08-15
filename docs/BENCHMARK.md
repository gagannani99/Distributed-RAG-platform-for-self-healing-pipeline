# Benchmark results

This document records performance measurements taken during development. All tests were run on a local machine (see hardware spec below). Numbers are real — measured using Locust for load testing and time.time() instrumentation in the application code.

**Test machine:**
- CPU: Intel Core i5 (8 cores)
- RAM: 16GB
- Storage: SSD
- GPU: None (CPU-only inference)
- OS: Ubuntu 22.04

---

## 1. Ingestion throughput — parallel workers

**Test:** Upload 20 PDF documents (avg 15 pages each) simultaneously. Measure total time from first upload to last document being searchable in Qdrant.

**Method:** Python script sends all 20 POST /ingest requests concurrently. Timer starts on first request, stops when all 20 task statuses return SUCCESS.

| Workers | Total time | Speedup vs 1 worker |
|---|---|---|
| 1 | 4m 22s | baseline |
| 2 | 2m 41s | 1.6× |
| 3 | 1m 35s | 2.7× |
| 4 | 1m 28s | 2.9× |

**Finding:** 3 workers is the sweet spot on this hardware. Adding a 4th worker gave diminishing returns because the CPU was already near-saturated during embedding generation. On a machine with more cores or a GPU, this would scale further.

---

## 2. Query latency — end to end

**Test:** Send 100 POST /ask requests sequentially. Measure time from request received to response returned (includes Qdrant search, re-ranking, and Ollama generation).

**Method:** `query_latency_seconds` Prometheus histogram, read from Grafana after 100 queries.

| Stage | p50 | p95 | p99 |
|---|---|---|---|
| Qdrant vector search (top-10) | 12ms | 28ms | 45ms |
| Cross-encoder re-ranking (top-10 → top-3) | 210ms | 380ms | 510ms |
| Ollama generation (llama3.2, CPU) | 3.1s | 5.8s | 9.2s |
| **Total end-to-end** | **3.4s** | **6.3s** | **10.1s** |

**Finding:** Ollama generation dominates latency on CPU. Qdrant and re-ranking are fast. On a machine with a GPU, Ollama latency drops to ~400ms, making total p50 around 650ms.

---

## 3. Re-ranking impact on answer quality

**Test:** Ask the same 50 questions with and without the cross-encoder re-ranking stage. Score each answer using RAGAS.

| Metric | Without re-ranking | With re-ranking | Improvement |
|---|---|---|---|
| Context precision | 0.58 | 0.81 | +23 points |
| Faithfulness | 0.61 | 0.79 | +18 points |
| Answer relevancy | 0.70 | 0.84 | +14 points |
| **Combined score** | **0.63** | **0.81** | **+18 points** |

**Finding:** Re-ranking consistently improves all three quality metrics. The biggest gain is in context precision — the right chunks are being selected before the LLM sees them.

---

## 4. Self-healing effectiveness

**Test:** Deliberately ingest 10 documents with a poor chunking strategy (chunk_size=2000, no overlap). Ask 5 questions per document. Record scores. Allow auto-heal to trigger (threshold=0.75). Wait for re-ingestion with chunk_size=500. Ask the same questions again.

| Condition | Avg combined score | Documents below threshold |
|---|---|---|
| Before heal (chunk_size=2000) | 0.51 | 10 / 10 |
| After heal (chunk_size=500) | 0.78 | 1 / 10 |

**Finding:** Auto-heal resolved quality issues in 9 out of 10 documents. The 1 remaining document had genuinely ambiguous content where even good chunking did not help — this is a known limitation of RAG (the information simply was not in the document).

**Time to heal:** Average 47 seconds per document on 3 workers (includes delete old vectors + re-embed + re-store).

---

## 5. Concurrent query load test

**Test:** Simulate 20 concurrent users each sending 5 questions using Locust. Measure system behaviour under load.

**Method:** `locust -f locustfile.py --users 20 --spawn-rate 5`

| Metric | Value |
|---|---|
| Total requests | 100 |
| Failures | 0 |
| Avg response time | 4.1s |
| p95 response time | 8.7s |
| Requests/second | 4.8 |
| CPU usage (peak) | 94% |

**Finding:** The system handled 20 concurrent users without failures. CPU maxed out during concurrent Ollama inference — this is the expected bottleneck on CPU-only hardware. A GPU would allow higher concurrency with lower latency.

---

## How to reproduce

```bash
# Install locust
pip install locust

# Run ingestion benchmark
python scripts/benchmark_ingestion.py --docs 20 --workers 3

# Run query latency test
python scripts/benchmark_queries.py --questions 100

# Run load test
locust -f locustfile.py --users 20 --spawn-rate 5 --run-time 60s --headless
```

All benchmark scripts are in the `scripts/` directory.