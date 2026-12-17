---
date: 2026-12-17
phase: streaming
topic: Two-phase commit: coordinating source and sink atomicity
---

# Two-phase commit: coordinating source and sink atomicity

*Streaming and distributed processing*

## Concept

Two-phase commit (2PC) is a distributed transaction protocol that ensures atomicity across a source system and a sink system by splitting the commitment into a prepare phase and a commit phase. In streaming contexts, this means: (1) the source acknowledges it can durably record the data, (2) the sink confirms it can write the data, and only then do both actually commit. Without 2PC, you face the classic problem of partial failures—data written to the sink but not acknowledged at the source (causing reprocessing and duplicates), or the inverse (data lost). 

The practical urgency emerges in exactly-once semantics pipelines where late or out-of-order arrivals meet stateful transformations. Kafka Connect with transactional writes to PostgreSQL, or Flink reading from Kafka and writing to S3, depend on 2PC to avoid the gap between "message consumed" and "file written." If the job crashes between these two states, you either replay and duplicate, or lose events silently.

Without 2PC coordination, streaming systems degrade to at-least-once or at-most-once guarantees—acceptable for metrics and dashboards, but dangerous for financial transactions, inventory, or audit logs. The cost is latency (waiting for two round-trips) and operational complexity (both systems must support transactions), which is why many real-world pipelines accept at-least-once and deduplicate downstream instead.

## Practice

**Problem:** You ingest job postings from an external API into Kafka. A streaming job reads from Kafka, enriches each posting with salary data, and must write atomically to both a PostgreSQL fact table and an idempotent S3 parquet sink. Currently, posts are sometimes written to S3 but lost from PostgreSQL (or vice versa) when the enrichment job crashes. How do you ensure no data is split across systems?

```sql
-- Pseudo-code showing the 2PC pattern:
-- Step 1: Prepare phase (source: Kafka offset, sink: PostgreSQL transaction)
BEGIN TRANSACTION;
INSERT INTO job_postings_fact 
  (job_id, job_title_short, salary_year_avg, job_work_from_home, job_posted_date, job_location)
VALUES (?, ?, ?, ?, ?, ?)
  ON CONFLICT (job_id) DO UPDATE SET salary_year_avg = EXCLUDED.salary_year_avg;

-- Step 2: Prepare phase (sink: S3 write staged to temp location, not committed)
-- (Application writes parquet to s3://bucket/temp/job_posting_<uuid>.parquet)

-- Step 3: Both systems prepared; now commit atomically
COMMIT;  -- PostgreSQL commits; application atomically renames temp to final location
-- (s3://bucket/temp/... → s3://bucket/final/job_posting_<uuid>.parquet)

-- Step 4: Only after both succeed, acknowledge the Kafka offset
-- (Flink/Kafka client calls offsetCommit or marks message as processed)
```

The key: PostgreSQL transaction + atomic S3 rename + Kafka offset commit are ordered so that if any step fails before all three complete, the job restarts from the last committed offset and retries idempotently.

## Notes

- **Common mistake:** Committing the Kafka offset *before* the sink write completes. If the sink crashes, you've already forgotten about that message. Always offset-commit last.
- **Exactly-once is expensive:** 2PC adds latency (prepare + commit round-trips) and requires both systems to support transactions. Many teams use at-least-once + idempotent keys (like `job_id` UNIQUE constraints) and accept duplicate-removal complexity instead.
- **Idempotency is your safety net:** Even with 2PC, replay the entire pipeline with the same input and get the same output (via `ON CONFLICT DO UPDATE` or partition-and-overwrite in S3). This decouples the protocol from the application logic.
- **Adjacent topics:** Exactly-once semantics, transactional writes, watermarks and event time, and checkpoint barriers in Flink—all pivot on the same goal of coordinating state across distributed boundaries.
- **Revisit:** The tradeoff between consistency (2PC) and availability (eventual consistency + reconciliation jobs). Most modern streaming platforms lean toward the latter for scalability.
