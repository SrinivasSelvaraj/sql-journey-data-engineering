---
date: 2026-12-07
phase: pipelines
topic: Task dependencies: hard vs soft dependencies
---

# Task dependencies: hard vs soft dependencies

*Pipelines and orchestration*

## Concept

A **hard dependency** means a downstream task cannot start until its upstream dependency completes successfully. A **soft dependency** (or trigger rule) allows downstream tasks to proceed even if the upstream task fails, skips, or times out. Hard dependencies enforce strict sequential ordering; soft dependencies enable conditional logic and graceful degradation.

Hard dependencies are the default and safest choice for most data pipelines. Use them when downstream logic requires upstream output to be valid—for example, a transformation job that reads from a staging table must wait for the load to finish. Soft dependencies matter when you have optional enrichment steps, monitoring jobs that should run regardless of success, or recovery paths. Without clarity on dependency type, pipelines either block unnecessarily (wasting compute and delaying insights) or run with incomplete data (corrupting downstream datasets and triggering cascading failures).

The orchestrator (Airflow, dbt, Dagster, etc.) implements these via task states: hard dependencies typically trigger on `SUCCESS` only, while soft dependencies use rules like `ALL_DONE`, `ONE_FAILED`, or custom conditions. Misclassifying a dependency can silently break data contracts or leave critical data stale.

## Practice

**Problem:** You have a job_postings_fact table that is loaded nightly from raw data. A downstream analytics dashboard depends on this refresh, but you also want to send a notification email after the load completes—regardless of success or failure—so the data team knows the job ran. Additionally, a data quality check should only run if the load succeeds. Model the dependencies.

```sql
-- DAG structure (pseudo-code for Airflow/dbt):

load_job_postings_fact:
  -- Raw extraction into job_postings_fact
  -- Hard dependency: nothing upstream (root task)

data_quality_check_job_postings:
  -- Runs queries like:
  SELECT COUNT(*) as job_count,
         COUNT(DISTINCT job_id) as unique_jobs,
         COUNT(*) FILTER (WHERE salary_year_avg IS NULL) as null_salaries
  FROM job_postings_fact;
  -- Hard dependency: requires load_job_postings_fact SUCCESS
  -- If load fails, this MUST NOT run (bad data would go undetected)

notify_load_complete:
  -- Sends email with job_count and load timestamp
  -- Soft dependency (trigger_rule = ALL_DONE): runs after load completes
  --   regardless of success or failure
  -- This ensures the team is always informed

refresh_analytics_dashboard:
  -- Rebuilds downstream BI tables
  -- Hard dependency: requires data_quality_check_job_postings SUCCESS
  -- If quality check fails, dashboard does not refresh (stale > corrupt)
```

## Notes

- **Soft dependencies can mask failures:** If you use soft dependencies carelessly (e.g., allowing a transform to run after a failed load), downstream consumers see incomplete or stale data without realizing it. Always ask: "Does this task need upstream output to be *correct*, or just to know what happened?"

- **Soft dependencies + alert patterns:** A common pattern is a hard dependency on the main pipeline and a soft dependency on a monitoring/notification task. This ensures alerts fire even if the pipeline fails, so you catch problems quickly.

- **State matters, not just success/failure:** Some orchestrators distinguish between FAILED, SKIPPED, UPSTREAM_FAILED, and TIMEOUT. Soft dependencies can target specific states—e.g., "run only if upstream timed out" is different from "run if upstream failed."

- **Connect to idempotency and retries:** Hard dependencies + retry logic means a task may restart multiple times before its dependents run. Soft dependencies + retries can lead to race conditions if not careful. Always pair dependency design with idempotent task logic.

- **Testing: simulate dependency failures locally:** Before deploying, mock upstream failures and verify that soft dependencies behave as intended and hard dependencies block correctly. This catches "silent data corruption" bugs early.
