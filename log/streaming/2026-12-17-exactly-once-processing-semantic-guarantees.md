---
date: 2026-12-17
phase: streaming
topic: Exactly-once processing: semantic guarantees
---

# Exactly-once processing: semantic guarantees

*Streaming and distributed processing*

## Concept

Exactly-once processing means every input event is reflected in the output state exactly one time—not zero (lost), not multiple times (duplicated). In streaming systems, this matters because network failures, process crashes, and retries are not edge cases; they're guaranteed to happen. Without exactly-once guarantees, a single late retry of a failed write can cause revenue to be counted twice, user metrics to inflate, or inventory to become inconsistent.

Exactly-once requires three moving parts: *idempotent writes* (same input always produces the same output, retries are safe), *deduplication* (tracking which inputs were already processed), and *atomic state updates* (the output and offset commit must succeed together or both fail). Most frameworks achieve this by assigning unique IDs to events, storing a "processed set," and only advancing the checkpoint after the result is durably written.

The problem: a job posting gets counted as "new salary entry" twice because the downstream consumer crashed after updating the salary table but before committing its offset. On restart, it re-reads the same message. The solution: exactly-once semantic + idempotent upsert (use job_id as the primary key, so the second insert updates instead of duplicating).

## Practice

**Problem:** You're running a streaming job that aggregates average salary by job_title_short from job_postings_fact. A batch of 100 postings is processed, the aggregation completes, but the offset commit fails. The job restarts and reprocesses the same 100 rows. Without exactly-once, your salary averages now reflect phantom duplicates, throwing off downstream salary comparisons by 2–5%.

**Solution using idempotent state:**

```sql
-- Exactly-once via upsert with deterministic keys
-- Use job_id as deduplication key; store processed offset range in a state table

CREATE TABLE salary_by_title_state AS
SELECT 
  job_title_short,
  COUNT(DISTINCT job_id) as posting_count,
  AVG(salary_year_avg) as avg_salary,
  MAX(job_posted_date) as last_updated
FROM job_postings_fact
GROUP BY job_title_short;

-- On each micro-batch, upsert instead of append:
MERGE INTO salary_by_title_state t
USING (
  SELECT 
    job_title_short,
    COUNT(DISTINCT job_id) as posting_count,
    AVG(salary_year_avg) as avg_salary,
    MAX(job_posted_date) as last_updated
  FROM job_postings_fact
  WHERE job_posted_date BETWEEN ? AND ?  -- idempotent window
  GROUP BY job_title_short
) s
ON t.job_title_short = s.job_title_short
WHEN MATCHED THEN UPDATE SET
  posting_count = s.posting_count,
  avg_salary = s.avg_salary,
  last_updated = s.last_updated
WHEN NOT MATCHED THEN INSERT *;

-- Atomic: commit offset only after MERGE succeeds
```

## Notes

- **Exactly-once ≠ exactly-once per key**: a single event can appear multiple times if keyed differently. Use deterministic, immutable keys (job_id, timestamp) not system-generated IDs.
- **At-least-once + idempotence ≈ exactly-once**: if your writes are idempotent (upsert, not append), you can survive retries. This is cheaper than distributed consensus and works well for fact tables.
- **Offset management is critical**: the offset must commit *after* the state write succeeds and *before* the next batch starts. This is why Kafka offsets are stored in topics, not in-memory.
- **Watch for time-windowed aggregations**: reprocessing old data can silently re-trigger closed windows if not guarded by watermarks and state expiration.
- **Related concepts**: idempotency keys, deduplication windows, transactional writes, watermarks, state backends (RocksDB, Redis). Revisit if moving to Flink or Spark Structured Streaming.
