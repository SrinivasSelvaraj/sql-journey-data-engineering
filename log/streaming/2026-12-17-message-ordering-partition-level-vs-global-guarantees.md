---
date: 2026-12-17
phase: streaming
topic: Message ordering: partition-level vs global guarantees
---

# Message ordering: partition-level vs global guarantees

*Streaming and distributed processing*

## Concept

Message ordering guarantees determine whether your system preserves sequence relationships within a partition (partition-level) or across your entire topic/stream (global). **Partition-level ordering** means events assigned to the same partition arrive in sent order at consumers, but events across partitions have no guaranteed sequence. **Global ordering** requires all events system-wide to be totally ordered, which is expensive and rarely needed. Most streaming systems (Kafka, Pulsar) guarantee partition-level ordering by default; achieving global ordering requires single-partition designs or external coordination, both bottlenecks.

When this matters: job posting updates (delete, repost, salary correction) must be processed in order *per job* to avoid inconsistent state—a deletion followed by an update should never reverse into an update then deletion. Without partition-level guarantees, your fact table corrupts. However, you don't need global guarantees; job #101's events can be reordered relative to job #202's events without semantic harm, as long as job #101's stream is consistent.

What breaks without it: exactly-once semantics fail, deduplication logic collapses, late-arriving corrections overwrite recent data incorrectly, and aggregations become non-deterministic. In SQL pipelines, you lose idempotency and reproducibility across reruns.

## Practice

**Problem:** You ingest job postings from multiple recruiters into Kafka, keyed by `job_id`. A job is posted, then immediately updated with a corrected salary. If a consumer processes updates out of order, it writes the corrected salary first, then overwrites it with the original. How do you ensure the fact table always holds the latest state?

```sql
-- Use a window and row_number to enforce ordering per job_id
-- Assume stream arrives with job_id, salary_year_avg, event_timestamp, operation_type

CREATE TABLE job_postings_fact AS
SELECT
    job_id,
    job_title_short,
    salary_year_avg,
    job_work_from_home,
    job_posted_date,
    job_location
FROM (
    SELECT
        job_id,
        job_title_short,
        salary_year_avg,
        job_work_from_home,
        job_posted_date,
        job_location,
        ROW_NUMBER() OVER (PARTITION BY job_id ORDER BY event_timestamp ASC, operation_sequence ASC) AS rn
    FROM raw_job_events
)
WHERE rn = 1  -- Keep only the latest event per job_id
    AND operation_type = 'UPSERT';

-- Alternatively, use DISTINCT ON (PostgreSQL) or window functions to deduplicate:
SELECT DISTINCT ON (job_id)
    job_id,
    job_title_short,
    salary_year_avg,
    job_work_from_home,
    job_posted_date,
    job_location
FROM raw_job_events
ORDER BY job_id, event_timestamp DESC, operation_sequence DESC;
```

## Notes

- **Partition key choice is critical:** keying by `job_id` ensures all updates to a single job land in one partition and stay ordered; keying randomly defeats ordering guarantees.
- **Exactly-once semantics depends on idempotent writes:** partition ordering alone isn't enough; you need deduplication tokens (e.g., `operation_sequence`) to handle retries and duplicates.
- **Rebalancing and consumer lag interact:** during partition rebalancing, slow consumers may miss ordering contracts if state isn't snapshotted; use changelog topics or event sourcing for recovery.
- **Global ordering anti-pattern:** don't force everything into one partition hoping for global order—you'll bottleneck throughput and lose parallelism. Design your domain to work with partition-level guarantees instead.
- **Relates to:** event sourcing (append-only logs preserve order), idempotency keys, watermarks/late data handling in windowed aggregations, and state store consistency in stream processors.
