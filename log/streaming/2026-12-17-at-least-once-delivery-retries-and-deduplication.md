---
date: 2026-12-17
phase: streaming
topic: At-least-once delivery: retries and deduplication
---

# At-least-once delivery: retries and deduplication

*Streaming and distributed processing*

## Concept

At-least-once delivery means a message or event is guaranteed to be processed at least one time, but possibly more than once. This is the most practical guarantee in distributed streaming systems because it trades exactness for reliability: retrying failed messages is straightforward, but coordinating "exactly once" across failures introduces complexity and latency. Without it, you silently lose data when a consumer crashes, a network hiccup occurs, or a downstream system is temporarily unavailable.

The cost of at-least-once is **duplicate handling**. If a job posting ingestion fails midway and retries, you may insert the same job twice. Deduplication—using idempotent writes, natural keys, or explicit dedup logic—prevents duplicates from corrupting aggregates like salary averages or job counts. This matters most in fact tables and event streams where duplicates compound into wrong analytics.

The pattern relies on three things: (1) a persistent queue or log that replays messages (Kafka, Kinesis, event logs); (2) idempotent processing or state tracking so retries don't cause side effects; and (3) a way to identify what has been processed (offset commits, checkpoint files, or dedup windows).

## Practice

**Problem:** A streaming pipeline ingests job postings from a Kafka topic. Messages contain `job_id`, `job_title_short`, `salary_year_avg`, and other fields. Network failures cause Kafka to retry the same message twice. Your fact table shows duplicate rows and inflates the count of jobs posted.

```sql
-- Deduplication approach: use a natural key (job_id, job_posted_date) 
-- and only INSERT if not already present (idempotent insert).

INSERT INTO job_postings_fact (job_id, job_title_short, salary_year_avg, job_work_from_home, job_posted_date, job_location)
SELECT job_id, job_title_short, salary_year_avg, job_work_from_home, job_posted_date, job_location
FROM staging_job_postings
WHERE (job_id, job_posted_date) NOT IN (
  SELECT job_id, job_posted_date FROM job_postings_fact
)
ON CONFLICT (job_id, job_posted_date) DO NOTHING;
```

Alternatively, use a **dedup window** (keep only latest within 5 minutes by processing time):

```sql
INSERT INTO job_postings_fact
SELECT job_id, job_title_short, salary_year_avg, job_work_from_home, job_posted_date, job_location
FROM (
  SELECT *,
    ROW_NUMBER() OVER (PARTITION BY job_id, job_posted_date ORDER BY ingestion_timestamp DESC) AS rn
  FROM staging_job_postings
) deduplicated
WHERE rn = 1;
```

## Notes

- **Offset/checkpoint commits are critical**: only mark a message as processed *after* it is safely written to your table. If you commit before writing, a crash loses data; if you commit after, you may reprocess, so design for idempotence.
- **Natural keys vs. synthetic keys**: use `(job_id, job_posted_date)` as a natural key to detect duplicates; synthetic surrogate keys (auto-increment IDs) make dedup harder because retried messages get new IDs.
- **Dedup window scope matters**: dedup within a time window (e.g., 1 hour) is cheaper than querying the entire fact table; use this for high-volume streams where you expect duplicates only within a small window.
- **This connects to idempotency**: at-least-once + idempotent operations = effectively exactly-once behavior. Practice: write operations that produce the same result whether called once or many times.
- **Revisit when scaling**: dedup via `NOT IN` queries becomes slow at millions of rows; graduate to bloom filters, Redis caches, or Kafka's dedup features as volume grows.
