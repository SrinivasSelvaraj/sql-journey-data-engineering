---
date: 2026-12-07
phase: pipelines
topic: Idempotency: safe re-execution and duplicate prevention
---

# Idempotency: safe re-execution and duplicate prevention

*Pipelines and orchestration*

## Concept

Idempotency means running a pipeline step multiple times produces the same result as running it once. In data engineering, this is critical because failures happen—network timeouts, partial writes, scheduler retries—and you need confidence that rerunning won't corrupt your data or create duplicates. Without idempotency, a failed job that retries might insert the same record twice, aggregate metrics incorrectly, or leave your warehouse in an inconsistent state.

The key is designing operations so they are **deterministic and state-safe**: use upserts (merge) instead of inserts, deduplicate before aggregation, make transformations based on input data alone (not system time or sequence), and employ surrogate keys to track what's been processed. Idempotency is not about preventing retries—it's about making retries harmless.

This matters most in orchestration tools like Airflow, Prefect, or dbt, where task failures and reruns are expected. A non-idempotent pipeline forces you to manually intervene, roll back, or restart from scratch, defeating the purpose of automation.

## Practice

**Problem:** Job postings are ingested hourly from an API. Each run fetches all postings from the past 7 days, so the same job_id may appear in multiple ingestion batches. You need to load them into `job_postings_fact` without duplicates, always keeping the most recent version of each posting.

```sql
-- Idempotent upsert: safe to re-run without duplicating or losing updates
MERGE INTO job_postings_fact AS target
USING (
  SELECT 
    job_id,
    job_title_short,
    salary_year_avg,
    job_work_from_home,
    job_posted_date,
    job_location,
    ROW_NUMBER() OVER (PARTITION BY job_id ORDER BY _ingested_at DESC) AS rn
  FROM staging_job_postings
  WHERE _ingested_at >= CURRENT_DATE - INTERVAL 7 DAY
) AS source
ON target.job_id = source.job_id
  AND source.rn = 1
WHEN MATCHED THEN
  UPDATE SET
    job_title_short = source.job_title_short,
    salary_year_avg = source.salary_year_avg,
    job_work_from_home = source.job_work_from_home,
    job_posted_date = source.job_posted_date,
    job_location = source.job_location
WHEN NOT MATCHED THEN
  INSERT (job_id, job_title_short, salary_year_avg, job_work_from_home, job_posted_date, job_location)
  VALUES (source.job_id, source.job_title_short, source.salary_year_avg, source.job_work_from_home, source.job_posted_date, source.job_location);
```

The merge deduplicates within the batch (via `ROW_NUMBER`), matches on `job_id`, and either updates existing or inserts new. Running this twice produces identical results.

## Notes

- **State tracking beats timestamps:** Store `_processed_id` or `_last_seen_checkpoint` to track what's been processed, not just timestamps—clocks can drift or repeat.
- **Avoid triggers and external side effects:** Idempotency breaks if your SQL calls external APIs, sends emails, or relies on `CURRENT_TIMESTAMP` in key logic. Push those side effects downstream or gate them behind idempotent checks.
- **Deduplication is upstream:** Deduplicate in staging/transformation, not in the merge itself. Use `DISTINCT`, `ROW_NUMBER`, or explicit grain validation before the final load.
- **Connects to:** atomic transactions, exactly-once semantics, dead-letter queues, and schema versioning; also essential for dbt's `incremental` materialization models.
- **Revisit:** Test idempotency by manually re-running your pipeline on production data; audit logs and row counts are your friends for detecting silent duplicates.
