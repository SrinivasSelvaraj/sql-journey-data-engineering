---
date: 2026-12-01
phase: python
topic: queue.Queue for thread-safe producer-consumer patterns
---

# queue.Queue for thread-safe producer-consumer patterns

*Python for data engineering*

## Concept

`queue.Queue` is a thread-safe FIFO buffer in Python's `threading` module that lets multiple threads safely exchange data without explicit locking. When a producer thread appends items and a consumer thread retrieves them, `Queue` handles the synchronization—blocking consumers when empty, blocking producers when full (if bounded). This matters in data pipelines because ETL often splits work across threads: one thread fetches raw records, another validates and enriches, a third writes to storage. Without `Queue`, you'd manually manage locks, condition variables, and state flags; mistakes lead to deadlocks, data loss, or race conditions on shared collections like lists.

The critical failure mode is using a plain `list` with append/pop across threads. Two threads calling `list.pop()` simultaneously can skip items or raise `IndexError` even though the list wasn't empty—CPython's GIL doesn't protect compound operations. With `queue.Queue`, `.get()` and `.put()` are atomic; timeouts prevent hangs; `.task_done()` lets you track completion. It's not a silver bullet (doesn't parallelize CPU-bound work), but it's the right tool for I/O-bound stages and job distribution.

## Practice

**Problem:** Ingest job postings from an API into a database. One thread fetches pages of job postings; another validates salary and location data, filtering out nulls; a third inserts batches into `job_postings_fact`. Without a queue, the fetcher and validator might collide on a shared list, or the inserter might see incomplete records. Use `queue.Queue` to decouple stages and add type safety.

```python
import queue
import threading
from dataclasses import dataclass
from datetime import date
from typing import Optional
import logging

logger = logging.getLogger(__name__)

@dataclass
class JobPosting:
    job_id: int
    job_title_short: str
    salary_year_avg: Optional[float]
    job_work_from_home: bool
    job_posted_date: date
    job_location: str

def fetcher(q_raw: queue.Queue, num_pages: int):
    """Simulates API fetcher; produces raw dicts."""
    for page in range(num_pages):
        raw_records = [
            {"id": page*10+i, "title": f"Engineer", "salary": 95000+i*5000, 
             "remote": i%2==0, "posted": "2025-01-15", "loc": "SF"}
            for i in range(10)
        ]
        for record in raw_records:
            q_raw.put(record)
    q_raw.put(None)  # Signal end-of-stream

def validator(q_raw: queue.Queue, q_valid: queue.Queue):
    """Consumes raw, validates, produces typed JobPosting."""
    while True:
        raw = q_raw.get()
        if raw is None:
            q_valid.put(None)
            break
        try:
            if not raw.get("salary") or not raw.get("loc"):
                logger.warning(f"Skipping incomplete record: {raw}")
                continue
            posting = JobPosting(
                job_id=raw["id"],
                job_title_short=raw["title"],
                salary_year_avg=float(raw["salary"]),
                job_work_from_home=bool(raw["remote"]),
                job_posted_date=date.fromisoformat(raw["posted"]),
                job_location=raw["loc"]
            )
            q_valid.put(posting)
        except (KeyError, ValueError) as e:
            logger.error(f"Validation failed: {e}, record={raw}")
        finally:
            q_raw.task_done()

def inserter(q_valid: queue.Queue, batch_size: int = 5):
    """Consumes validated postings, batches and inserts."""
    batch = []
    while True:
        posting = q_valid.get()
        if posting is None:
            if batch:
                logger.info(f"Inserting final batch: {len(batch)} records")
                # db.insert_job_postings_fact(batch)
            break
        batch.append(posting)
        if len(batch) >= batch_size:
            logger.info(f"Inserting batch: {len(batch)} records")
            # db.insert_job_postings_fact(batch)
            batch = []
        q_valid.task_done()

# Main pipeline
q_raw = queue.Queue(maxsize=50)
q_valid = queue.Queue(maxsize=50)

t_fetch = threading.Thread(target=fetcher, args=(q_raw, 2), daemon=False)
t_val = threading.Thread(target=validator, args=(q_raw, q_valid), daemon=False)
t_insert = threading.Thread(target=inserter, args=(q_valid, 5), daemon=False)

t_fetch.start()
t_
