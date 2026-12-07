---
date: 2026-12-07
phase: pipelines
topic: Atomic writes: all-or-nothing transaction semantics
---

# Atomic writes: all-or-nothing transaction semantics

*Pipelines and orchestration*

## Concept

Atomic writes guarantee that a data operation completes entirely or not at all—no partial states. In pipelines, this means if your ETL job crashes mid-load, the target table either has the old complete data or the new complete data, never a mix. Without atomicity, a failed pipeline leaves inconsistent state: downstream jobs read corrupted or incomplete data, alerting systems fail silently, and debugging becomes a detective story.

Atomicity matters most at critical junctures: when inserting fact tables that drive dashboards, when updating slowly-changing dimensions, or when replacing lookup tables that hundreds of queries depend on. It also matters when a single logical operation spans multiple writes—for example, loading job_postings_fact while simultaneously updating a metadata table that tracks load timestamps. If the first succeeds and the second fails, consumers see new data but outdated metadata.

Without atomic writes, you either retry blindly (inserting duplicates), skip failed records silently (losing data), or manually reconcile state (operational nightmare). Most data warehouses provide transactional guarantees, but achieving atomicity requires deliberate design: staging tables, explicit commits, and understanding your platform's transaction boundaries.

## Practice

**Problem:** You're loading 50,000 job postings into job_postings_fact from an upstream API. Network failures are common. You need to ensure that either all 50,000 rows land cleanly or the table is left untouched—no partial loads that corrupt downstream salary aggregations.

```sql
BEGIN TRANSACTION;

-- Stage: load into temporary table (isolated from readers)
CREATE TEMP TABLE staging_job_postings AS
SELECT 
  job_id,
  job_title_short,
  salary_year_avg,
  job_work_from_home,
  job_posted_date,
  job_location
FROM external_api_feed
WHERE job_posted_date = CURRENT_DATE;

-- Validate: check row count matches expectation
IF (SELECT COUNT(*) FROM staging_job_postings) < 49000 THEN
  ROLLBACK;
  RAISE EXCEPTION 'Row count anomaly: fewer than 49000 rows loaded. Rolling back.';
END IF;

-- Atomic swap: truncate and insert as single unit
TRUNCATE TABLE job_postings_fact;
INSERT INTO job_postings_fact 
SELECT * FROM staging_job_postings;

-- Commit only after all writes succeed
COMMIT;
```

## Notes

- **Staging table pattern:** Always load into a temporary/staging table first, validate it, then atomically swap into production. This decouples the risky I/O from the critical write.
- **Idempotency vs. atomicity:** Atomicity alone doesn't prevent duplicate runs. Pair it with idempotent logic (upsert, deduplication keys, or deterministic job IDs) so reruns are safe.
- **Platform differences:** Most SQL warehouses (Postgres, Snowflake, BigQuery) support transactions, but commit semantics vary. BigQuery's statement-level atomicity differs from Postgres' session-level control—know your engine.
- **Cost of full table rewrites:** TRUNCATE + INSERT is atomic but slow for massive tables. Consider merge/upsert statements or partition-level swaps to reduce lock time and replay window.
- **Connects to:** idempotency (handle retries), observability (log transaction outcome, not just row counts), and dead-letter queues (capture rows that fail validation before the atomic write).
