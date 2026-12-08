---
date: 2026-12-08
phase: pipelines
topic: Trigger rules: success, failure, all_done semantics
---

# Trigger rules: success, failure, all_done semantics

*Pipelines and orchestration*

## Concept

Trigger rules determine *when* a downstream task executes relative to upstream outcomes. The three core semantics—**success** (wait for all predecessors to succeed), **failure** (trigger only if predecessor fails), and **all_done** (trigger regardless of predecessor state)—control both reliability and observability in DAGs.

Without explicit trigger rules, pipelines either block indefinitely on partial failures or execute blindly over corrupt data. Success rules prevent cascading bad data. Failure rules enable recovery patterns (alerts, compensating transforms, retries). All_done rules unlock cleanup tasks (drop staging tables, close connections) that must run whether the pipeline succeeded or crashed.

The choice is load-bearing: a failure rule without monitoring creates silent data gaps; all_done without idempotency leaves half-written state; success rules alone can mask upstream issues by never surfacing them downstream.

## Practice

**Problem:** You have a job_postings_fact table that is refreshed nightly. The ETL pipeline has three stages: (1) extract raw postings into a staging table, (2) transform and deduplicate into the fact table, (3) run a data quality check. If the quality check fails, you want to: rollback the fact table to the previous version, send an alert, and log the incident—but *still* clean up the staging table regardless of outcome.

```sql
-- Pseudo-DAG configuration (Airflow/dbt-Core style)

task_extract >> task_transform
task_transform >> task_quality_check

task_quality_check.set_trigger_rule('all_done')  -- Always run

task_quality_check >>
  [task_rollback_fact, task_alert_slack, task_log_incident]

-- task_rollback_fact and task_alert_slack trigger only on failure
task_rollback_fact.set_trigger_rule('one_failed')
task_alert_slack.set_trigger_rule('one_failed')

-- Cleanup task runs regardless of quality_check outcome
task_cleanup_staging.set_trigger_rule('all_done')

-- SQL within tasks
-- task_extract:
INSERT INTO job_postings_staging 
SELECT * FROM raw_job_api_feed WHERE fetched_at > NOW() - INTERVAL 1 DAY;

-- task_transform:
DELETE FROM job_postings_fact WHERE job_posted_date >= CURRENT_DATE;
INSERT INTO job_postings_fact 
SELECT DISTINCT job_id, job_title_short, salary_year_avg, 
       job_work_from_home, job_posted_date, job_location 
FROM job_postings_staging 
WHERE salary_year_avg IS NOT NULL;

-- task_quality_check:
SELECT CASE 
  WHEN COUNT(*) < (SELECT COUNT(*) FROM job_postings_fact WHERE job_posted_date = CURRENT_DATE - 1) * 0.9
  THEN RAISE EXCEPTION 'Quality check failed: row count drop > 10%'
  ELSE 'PASS'
END 
FROM job_postings_fact WHERE job_posted_date = CURRENT_DATE;

-- task_cleanup_staging:
DROP TABLE IF EXISTS job_postings_staging;
```

## Notes

- **Success + all_done confusion:** `all_done` does not mean "ignore failures upstream"—it means "run me anyway, but I should check parent state inside my logic." Conflate them and you'll transform corrupted data silently.

- **Missing failure handlers:** A `one_failed` or `all_failed` rule is useless without a downstream task that actually *remediates*. Otherwise you have visibility but no recovery.

- **Idempotency is prerequisite:** All_done tasks (cleanup, retries) must be idempotent. Running `DROP TABLE` twice is safe; running `INSERT INTO fact` twice without deduplication is not.

- **Connect to:** task retry policies (how many times before marking failed?), XComs / data contracts (passing state between tasks), and backfill logic (re-running with success rules on historical data).

- **Revisit:** Test trigger rules in a DAG with synthetic failures (intentional exceptions) before production. Easy to assume success path and discover `all_done` behavior only after a 3 AM page.
