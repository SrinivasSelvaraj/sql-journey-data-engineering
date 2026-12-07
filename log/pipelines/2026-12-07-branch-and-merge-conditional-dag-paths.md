---
date: 2026-12-07
phase: pipelines
topic: Branch and merge: conditional DAG paths
---

# Branch and merge: conditional DAG paths

*Pipelines and orchestration*

## Concept

Conditional DAG paths allow you to branch execution logic based on runtime state, so downstream tasks only run when their conditions are met. Instead of a linear pipeline that always executes every step, you create decision points—if data quality passes, enrich it; if not, halt and alert. This is critical because production pipelines encounter real failures: missing data, schema mismatches, upstream delays. Without branching, you either fail the entire run or waste compute processing invalid inputs. With it, you can skip enrichment on bad data, trigger alternative paths (like using cached results), or fail fast with clear causality.

Conditional branching also enables resource optimization. A pipeline might load 10M rows but only need to transform 2M based on a filter—branch before the expensive join. Or run expensive ML scoring only on new records flagged by an upstream deduplication task. This pattern is native to modern orchestrators (Airflow's `BranchPythonOperator`, dbt's `meta` tags + selection, Dagster's `DynamicOutput`), but the SQL logic and state checks that drive the conditions must be explicit and auditable.

## Practice

**Problem:** You have a job postings table loaded daily. You need to enrich remote positions with remote-work benefits data (slow join), but only if at least 100 new remote postings arrived since yesterday. Otherwise, skip enrichment and use cached results. The pipeline must fail loudly if data freshness is unknown.

```sql
-- Step 1: Check freshness and count remote jobs
WITH freshness_check AS (
  SELECT
    MAX(job_posted_date) as latest_date,
    CURRENT_DATE - MAX(job_posted_date) as days_stale,
    COUNT(*) FILTER (WHERE job_work_from_home = TRUE) as remote_count
  FROM job_postings_fact
),
branch_decision AS (
  SELECT
    CASE
      WHEN days_stale > 1 THEN 'FAIL_STALE'
      WHEN remote_count >= 100 THEN 'ENRICH'
      ELSE 'USE_CACHE'
    END as branch_path,
    remote_count,
    latest_date
  FROM freshness_check
)
SELECT * FROM branch_decision;

-- Step 2: Conditional downstream logic (pseudo-code pattern)
-- IF branch_path = 'ENRICH' THEN
--   JOIN job_postings_fact WITH remote_benefits_dim ON job_id
-- ELSE IF branch_path = 'USE_CACHE' THEN
--   SELECT * FROM job_postings_enriched_cache
-- ELSE
--   RAISE ERROR 'Data freshness violation: ' || latest_date
```

## Notes

- **Don't branch on assumptions.** Write the decision logic as a data query, not in orchestrator code. If the branching rule lives only in Python, debugging a wrong path choice means reading code, not running SQL. Store the decision result so you can audit why a path was taken.

- **Fail early, fail loud.** A "USE_CACHE" branch should still validate cache freshness. Silent fallbacks hide data quality debt. If the condition for a path isn't met, raise an exception with context rather than defaulting.

- **Track branch lineage.** Log which path each run took and why. This becomes invaluable when downstream stakeholders ask "why did this metric drop?" and the answer is "we used a 10-day-old cache instead of live data."

- **Connect to: idempotency.** Branches enable safe reruns—if a task already ran and succeeded, a conditional path can skip it on retry. Pairs well with incremental load markers.

- **Revisit: state management.** Conditional DAGs store implicit state (cached results, checkpoint markers, freshness timestamps). Without explicit state versioning, you risk a branch taking the wrong path after a manual fix or backfill.
