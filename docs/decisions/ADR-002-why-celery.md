# ADR-002: Use Celery for background task processing

**Status:** Accepted  
**Date:** 2025-08-15  
**Author:** Gagan

---

## Context

Document ingestion is a heavy, multi-step operation: read PDF → split into chunks → embed each chunk → store vectors in Qdrant. For a 50-page PDF, this can take 30–90 seconds depending on hardware.

If we run ingestion inside the API request, the HTTP connection stays open the entire time. The user sees a spinner. If anything fails, they lose everything. On slow machines, the FastAPI event loop gets blocked, meaning no other requests can be handled during that time.

We needed a way to run ingestion **asynchronously** — accept the upload instantly, process it in the background, and let the user check status separately.

---



## Options considered



### Option 1 — FastAPI BackgroundTasks

FastAPI has a built-in `BackgroundTasks` system. You add a task to a background queue and FastAPI runs it after returning the response.

```python
@app.post("/ingest")
async def ingest(background_tasks: BackgroundTasks, file: UploadFile):
    background_tasks.add_task(process_document, file.filename)
    return {"status": "queued"}
```

**Problems:**

- Runs **inside the same process** as the API server. If the ingestion task is CPU-heavy (embedding generation is), it competes with the event loop and slows down all other API responses.
- **No persistence.** If the server restarts mid-ingestion, the task is lost with no record.
- **No retries.** If embedding fails halfway, there is no automatic retry mechanism.
- **Cannot scale horizontally.** You cannot add more ingestion capacity without adding more API servers.
- **No task status tracking** built in — you'd have to build it yourself with Redis or a database.



### Option 2 — Python threading / multiprocessing

Manually spawning threads or processes to handle ingestion.

**Problems:**

- Requires manual queue management, error handling, and process lifecycle management.
- Extremely hard to scale, monitor, or reason about in production.
- Reinventing what task queue libraries already solve.



### Option 3 — Celery + Redis ✅ (chosen)

Celery is a distributed task queue. Tasks are defined as Python functions decorated with `@celery.task`. When triggered, the task is serialised and pushed to Redis. Separate worker processes pull tasks from Redis and execute them independently of the API server.

---



## Decision

We chose **Celery with Redis as the broker** for the following reasons:

1. **True process isolation.** Celery workers run as completely separate processes. Heavy CPU work (embedding generation) does not affect the FastAPI event loop. The API stays fast and responsive while workers do the heavy lifting.
2. **Horizontal scaling.** We can run 1 worker or 10 workers just by changing the `--concurrency` flag. In our benchmark, 3 workers processed 20 documents in 1m 35s vs 4m 20s with 1 worker — a 2.7× improvement. More workers = more parallelism with zero code changes.
3. **Task persistence.** Tasks live in Redis until a worker picks them up. If a worker crashes, the task is re-queued and retried automatically.
4. **Built-in retry logic.** We can configure `max_retries=3` and `retry_backoff=True` on any task. If embedding fails due to a transient error, Celery retries automatically.
5. **Task status tracking.** Celery's `AsyncResult` gives us task state (PENDING, STARTED, SUCCESS, FAILURE) and stores the result in Redis. Our `GET /status/{task_id}` endpoint uses this directly.
6. **Flower dashboard.** Celery ships with Flower, a real-time web UI for monitoring tasks, workers, and queues. We added it to docker-compose on port 5555.

---



## Trade-offs accepted

- **Two additional services.** We now run Redis (broker) and Celery worker containers in docker-compose. This adds startup time and memory.
- **Eventual consistency.** When a user uploads a document, there is a short delay before it is available for querying. We handle this by returning a `task_id` and a `GET /status` endpoint — the user polls until status is SUCCESS.
- **Serialisation overhead.** Task arguments are serialised to JSON before being pushed to Redis. Large file paths are fine; we never pass file contents directly through the queue.

---



## Consequences

- `POST /ingest` now returns immediately with `{task_id, status: "queued"}`.
- All ingestion logic lives in `src/workers/tasks.py`, not in the API layer.
- The self-healing `reingest_document` task is also a Celery task — triggered programmatically by `health_check.py` when quality scores drop.
- Adding more ingestion capacity in future = increase `--concurrency` or add more worker containers. Zero code changes required.

