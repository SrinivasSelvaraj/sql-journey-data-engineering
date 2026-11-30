---
date: 2026-11-30
phase: python
topic: shelve for persistent mutable state between runs
---

# shelve for persistent mutable state between runs

*Python for data engineering*

## Concept

`shelve` is Python's persistent dictionary module that serializes mutable state to disk, allowing you to maintain state across pipeline runs without database dependencies. Unlike `pickle`, which requires you to manage file I/O and naming, `shelve` provides a dict-like interface where changes are automatically written to disk. This matters in data pipelines when you need to track incremental processing (last processed ID, deduplication sets, job metadata caches) without spinning up PostgreSQL or Redis for development and testing.

The danger without it: you either lose state between runs and reprocess everything, or you couple your pipeline to a database too early when you're still experimenting. This slows iteration and makes unit tests flaky because they depend on external services. `shelve` lets you prototype statefulness locally, then graduate to real persistence later.

## Practice

**Problem:** You're incrementally loading job postings. You need to track which `job_id` values you've already processed to avoid duplicate inserts, and remember the highest `job_posted_date` seen so far to only fetch new postings in the next run.

```sql
-- Without shelve: you'd have to query max(job_posted_date) every run
SELECT MAX(job_posted_date) FROM job_postings_fact;
SELECT job_id FROM job_postings_fact WHERE job_posted_date >= ?;

-- With shelve (Python side):
import shelve
state = shelve.open('pipeline_state')
last_date = state.get('last_job_posted_date', '2020-01-01')
seen_ids = state.get('seen_job_ids', set())

# After processing new postings:
for posting in new_postings:
    if posting['job_id'] not in seen_ids:
        seen_ids.add(posting['job_id'])
        state['seen_job_ids'] = seen_ids
        state['last_job_posted_date'] = posting['job_posted_date']
        insert_into_database(posting)
```

## Notes

- **Don't store state in shelve for production**: use it for local development and testing. Graduate to event logs, offset tables, or message queues for real pipelines.
- **Shelve is not thread-safe**: wrap access in locks if your pipeline uses threading; better to use multiprocessing or message queues.
- **Connected to: idempotency and watermarking**—shelve helps you implement checkpoints, but think about what state you actually need. Often a watermark (last processed timestamp) is enough; don't over-persist.
- **Common mistake: forgetting to close the shelf**—use `with shelve.open()` context manager or explicitly call `.close()` to avoid corruption.
- **Revisit when**: you move to Airflow (use XComs or task state), Spark (use checkpoints), or Kafka (use consumer offsets). The *concept* of tracked state stays; the *mechanism* changes.
