---
date: 2026-12-01
phase: python
topic: trio and async context managers for cancellation
---

# trio and async context managers for cancellation

*Python for data engineering*

## Concept

Trio is an async library that treats cancellation as a first-class feature through *cancellation scopes*—nested contexts that can be exited cleanly when a timeout expires, a parent task fails, or you explicitly cancel. Unlike asyncio's weak cancellation (which raises `CancelledError` but doesn't guarantee cleanup), trio's async context managers (`async with`) guarantee that `__aexit__` runs even during cancellation, allowing resources like database connections, file handles, or HTTP sessions to close properly.

This matters in data pipelines because real-world jobs fail: a database query hangs, an API rate-limits you mid-request, or upstream data is corrupt. Without proper cancellation semantics, zombie tasks pile up, connections leak, and you end up with orphaned processes consuming memory and locks. Trio's design forces you to think about cleanup explicitly—every resource acquisition pairs with guaranteed cleanup.

What breaks: in asyncio, a task cancelled mid-operation may skip cleanup code after an `await`. In trio, `nurseries` (which spawn concurrent tasks) block until all children finish or are cancelled; if a child hangs and you cancel, trio propagates the cancellation through the async context manager, ensuring `finally` blocks and `__aexit__` methods run.

## Practice

**Problem:** You're building a pipeline that fetches job postings in parallel from three REST APIs, inserts them into a fact table, and must handle timeouts and partial failures gracefully. If one API hangs for 30 seconds, the entire job should cancel, roll back the transaction, and log which postings were lost.

```sql
-- After cancellation, rollback ensures incomplete batches don't corrupt the fact table.
-- Use a transaction wrapper in your Python code with trio:

CREATE TABLE job_postings_fact (
  job_id INT PRIMARY KEY,
  job_title_short VARCHAR(100),
  salary_year_avg INT,
  job_work_from_home BOOLEAN,
  job_posted_date DATE,
  job_location VARCHAR(200),
  fetched_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  pipeline_run_id UUID NOT NULL
);

-- Pseudo-code pattern (actual implementation in Python with trio + asyncpg):
-- BEGIN TRANSACTION;
--   INSERT INTO job_postings_fact (job_id, ..., pipeline_run_id) 
--   SELECT ... FROM fetched_jobs WHERE run_id = $1;
-- ON CANCELLATION or ERROR → ROLLBACK;
```

In Python with trio: wrap your batch inserts in a `nursery` with a `move_on_after(30)` cancellation scope. When the timeout fires, trio cancels all child tasks, your async context manager's `__aexit__` rolls back the transaction, and no orphaned rows are left behind.

## Notes

- **Cancellation is not an exception to ignore**: treat `trio.Cancelled` like any other error; it's your signal to clean up. Don't swallow it with bare `except:`.
- **Nurseries + cancellation scopes compound**: a nursery waits for all children; wrap it in `move_on_after()` to enforce a deadline. If a child is stuck in a network call, cancellation propagates through the async context manager chain.
- **Connect async context managers to resource pooling**: use `trio-asyncpg` or `httpx` (which supports trio) to ensure connection pools close cleanly on cancellation, not just on normal exit.
- **Test cancellation paths explicitly**: write unit tests that deliberately cancel mid-operation (using `nursery.cancel_scope.cancel()`) to verify rollback and cleanup actually run.
- **Adjacent: structured concurrency** – trio's nursery model is the foundation; cancellation scopes add time-based and explicit termination on top. Also explore `TaskStatus` for signalling readiness across async boundaries.
