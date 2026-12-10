---
date: 2026-12-10
phase: pipelines
topic: Hooks and callbacks: pre-task and post-task actions
---

# Hooks and callbacks: pre-task and post-task actions

*Pipelines and orchestration*

## Concept

Hooks and callbacks are functions or tasks that execute *before* (pre) or *after* (post) a main task runs, decoupling setup, validation, cleanup, and notification logic from core transformation code. Pre-task hooks validate inputs, acquire resources, or stage dependencies; post-task hooks archive results, trigger downstream processes, or alert on failure. Without them, you embed these concerns directly into task logic, creating brittle pipelines that fail silently, skip cleanup on error, and obscure the actual work happening.

In orchestrators like Airflow, dbt, or Prefect, hooks are registered as operators or decorators that run unconditionally; callbacks are task-level handlers triggered on success or failure. The distinction matters: a pre-hook runs every time; a failure callback only runs if the task fails. Together they enforce the "fail loudly, rerun safely" principle—you catch problems early, clean up after yourself, and leave the system in a known state for retry.

## Practice

**Problem:** A fact table `job_postings_fact` is populated daily from upstream sources. Data quality issues (nulls in `salary_year_avg`, future dates in `job_posted_date`) are silently inserted, breaking downstream reporting. After load failure, temp staging tables are never dropped. You need to validate before insert, quarantine bad rows, and always clean up staging.

```sql
-- Pre-task hook: validate source data and quarantine bad rows
CREATE OR REPLACE PROCEDURE validate_job_postings_source()
AS $$
BEGIN
  CREATE TEMP TABLE staging_bad_rows AS
  SELECT * FROM job_postings_staging
  WHERE salary_year_avg IS NULL 
     OR job_posted_date > CURRENT_DATE
     OR job_location IS NULL;
  
  IF (SELECT COUNT(*) FROM staging_bad_rows) > 0 THEN
    INSERT INTO job_postings_quarantine
    SELECT *, CURRENT_TIMESTAMP as flagged_at, 'validation_failed' as reason
    FROM staging_bad_rows;
    
    RAISE EXCEPTION 'Found % invalid rows. Quarantined and halting.', 
      (SELECT COUNT(*) FROM staging_bad_rows);
  END IF;
END $$;

-- Main task: insert clean data only
INSERT INTO job_postings_fact
SELECT job_id, job_title_short, salary_year_avg, job_work_from_home, 
       job_posted_date, job_location
FROM job_postings_staging
WHERE salary_year_avg IS NOT NULL
  AND job_posted_date <= CURRENT_DATE
  AND job_location IS NOT NULL;

-- Post-task hook: cleanup and log success
CREATE OR REPLACE PROCEDURE cleanup_job_postings_load()
AS $$
BEGIN
  DROP TABLE IF EXISTS job_postings_staging;
  INSERT INTO load_audit_log(table_name, status, row_count, completed_at)
  SELECT 'job_postings_fact', 'success', COUNT(*), CURRENT_TIMESTAMP
  FROM job_postings_fact WHERE job_posted_date = CURRENT_DATE;
  COMMIT;
EXCEPTION WHEN OTHERS THEN
  INSERT INTO load_audit_log(table_name, status, error_message, completed_at)
  VALUES('job_postings_fact', 'failed', SQLERRM, CURRENT_TIMESTAMP);
  RAISE;
END $$;
```

## Notes

- **Mistake:** Embedding cleanup in main task logic means it only runs if the task completes; use *unconditional* post-hooks or failure callbacks to ensure cleanup always fires, even on error.
- **Mistake:** Pre-hooks that are too lenient (e.g., warn but don't fail) create a false sense of safety; fail early and explicitly so reruns address root cause, not symptoms.
- **Connected:** Hooks interact with idempotency—rerun-safe pipelines need post-hooks that log state (what did I insert?), so reruns can be idempotent (don't re-insert).
- **Connected:** Alerting and observability: post-task success callbacks should emit metrics (row counts, duration); failure callbacks should page on-call and log context for triage.
- **Revisit:** Test hooks in isolation—a buggy pre-hook that crashes can mask real data issues; a cleanup hook that doesn't roll back can leave the pipeline in a half-loaded state.
