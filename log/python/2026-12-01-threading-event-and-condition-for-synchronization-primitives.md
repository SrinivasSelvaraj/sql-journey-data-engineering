---
date: 2026-12-01
phase: python
topic: threading.Event and Condition for synchronization primitives
---

# threading.Event and Condition for synchronization primitives

*Python for data engineering*

## Concept

`threading.Event` and `threading.Condition` are synchronization primitives that allow threads to coordinate execution without busy-waiting or race conditions. An `Event` is a simple flag—one thread sets it, others wait for it; a `Condition` pairs a lock with a wait queue, letting threads signal each other when state changes. In data pipelines, these matter when you have producer-consumer patterns: a loader thread fetches raw data, a validator thread waits for it, a writer thread waits for validation. Without them, you either spin in loops (wasting CPU) or access shared state unsafely (corrupting data). They're lightweight alternatives to queues when you need to broadcast "ready" or "done" signals across multiple workers.

## Practice

**Problem:** A data pipeline extracts job postings incrementally. A loader thread reads from an API and stores raw records in a shared list. A cleaner thread must wait until at least 10 records exist before processing, then signals the writer thread that cleaned data is ready. Avoid polling and ensure no data is processed twice.

```sql
-- Schema: job_postings_staging (raw API data)
CREATE TABLE job_postings_staging (
    record_id SERIAL PRIMARY KEY,
    raw_json JSONB,
    loaded_at TIMESTAMP DEFAULT NOW()
);

-- Schema: job_postings_fact (cleaned, deduplicated)
CREATE TABLE job_postings_fact (
    job_id INT PRIMARY KEY,
    job_title_short VARCHAR(100),
    salary_year_avg DECIMAL(10,2),
    job_work_from_home BOOLEAN,
    job_posted_date DATE,
    job_location VARCHAR(200),
    cleaned_at TIMESTAMP DEFAULT NOW()
);

-- Insert cleaned records (idempotent via ON CONFLICT)
INSERT INTO job_postings_fact 
  (job_id, job_title_short, salary_year_avg, job_work_from_home, job_posted_date, job_location)
SELECT 
  (raw_json->>'job_id')::INT,
  raw_json->>'job_title_short',
  (raw_json->>'salary_year_avg')::DECIMAL,
  (raw_json->>'job_work_from_home')::BOOLEAN,
  (raw_json->>'job_posted_date')::DATE,
  raw_json->>'job_location'
FROM job_postings_staging
ON CONFLICT (job_id) DO NOTHING;
```

Python equivalent (synchronization):
```python
import threading

buffer = []
data_ready = threading.Event()
clean_ready = threading.Condition()

def loader():
    for record in api_fetch():
        buffer.append(record)
        if len(buffer) >= 10:
            data_ready.set()

def cleaner():
    data_ready.wait()  # block until loader signals
    cleaned = validate_batch(buffer)
    with clean_ready:
        # Update DB, then notify writer
        write_staging(cleaned)
        clean_ready.notify_all()

def writer():
    with clean_ready:
        clean_ready.wait()  # released lock, waits for signal
    write_fact(cleaned)
```

## Notes

- **Event vs. Condition:** `Event` is stateful (stays set until reset); `Condition` is transient (signal wakes waiting threads once, then clears). Use `Event` for one-time gates ("pipeline initialized"), `Condition` for repeated coordination ("batch ready").
- **Lock reuse:** Always acquire the `Condition`'s internal lock with `with` before calling `wait()` or `notify()`; forgetting this causes deadlocks or missed signals.
- **Spurious wakeups:** Threads may wake from `wait()` without being signaled; always recheck your predicate in a loop: `while not ready: condition.wait()`.
- **Connects to:** `queue.Queue` (higher-level, usually better for pipelines), `multiprocessing` (for CPU-bound tasks where threads hit the GIL), and database-level sequences/transactions (the actual source of truth for idempotence).
- **Testing gotcha:** Synchronization bugs are timing-dependent; use `pytest-timeout` and run tests repeatedly; consider a fake clock (like `freezegun`) for deterministic testing of retry logic.
