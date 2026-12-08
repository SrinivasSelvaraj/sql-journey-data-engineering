---
date: 2026-12-08
phase: pipelines
topic: Feature flags in pipelines: toggling data transformations
---

# Feature flags in pipelines: toggling data transformations

*Pipelines and orchestration*

## Concept

Feature flags in data pipelines allow you to toggle transformations, validations, and logic branches at runtime without redeploying code. Instead of baking business logic into SQL or Python, you externalize decisions—"should we apply the new salary normalization?" or "run the experimental deduplication step?"—to a configuration layer that orchestrators (Airflow, dbt, etc.) check before executing tasks.

This matters because data transformations often need to roll out gradually. You might want to test a new cleaning rule on 10% of records, disable a slow enrichment step during peak hours, or A/B test two competing aggregation methods on the same source. Without flags, each change requires code review, re-testing, and redeployment. With them, you change a JSON config and re-run the pipeline—safely and reversibly.

Without feature flags, breaking changes propagate silently into downstream tables. You deploy a stricter deduplication rule and suddenly your fact table has 20% fewer rows; nobody knows why until analysts start investigating. Feature flags force you to be explicit about *when* a transformation is active, making failures loud and rollbacks fast.

## Practice

**Problem:** Your `job_postings_fact` table needs a new transformation: standardize remote-work values (convert "yes"/"true"/1 to TRUE, everything else to FALSE). You want to validate this on a sample first, then gradually roll it out to 100% of jobs without deploying new code.

```sql
-- Create a feature flag config table
CREATE TABLE pipeline_feature_flags (
  flag_name STRING,
  is_enabled BOOLEAN,
  rollout_percentage INT,
  updated_at TIMESTAMP
);

INSERT INTO pipeline_feature_flags VALUES
  ('standardize_remote_work', TRUE, 10, CURRENT_TIMESTAMP());

-- Use the flag in your transformation
WITH flag_config AS (
  SELECT is_enabled, rollout_percentage
  FROM pipeline_feature_flags
  WHERE flag_name = 'standardize_remote_work'
),
remote_work_standardized AS (
  SELECT
    job_id,
    job_title_short,
    salary_year_avg,
    CASE
      WHEN job_work_from_home IN ('yes', 'true', '1', true) THEN TRUE
      ELSE FALSE
    END AS job_work_from_home_std,
    job_posted_date,
    job_location
  FROM {{ source('raw', 'job_postings') }}
)
SELECT
  job_id,
  job_title_short,
  salary_year_avg,
  CASE
    WHEN (SELECT is_enabled FROM flag_config) THEN
      CASE
        WHEN RAND() * 100 < (SELECT rollout_percentage FROM flag_config)
          THEN job_work_from_home_std
        ELSE job_work_from_home
      END
    ELSE job_work_from_home
  END AS job_work_from_home,
  job_posted_date,
  job_location
FROM remote_work_standardized;

-- To increase rollout, just update the config:
UPDATE pipeline_feature_flags 
SET rollout_percentage = 100 
WHERE flag_name = 'standardize_remote_work';
```

## Notes

- **Avoid flag proliferation:** Each flag adds complexity. Remove old flags after rollout completes; don't let them pile up like technical debt.
- **Config as code, not hardcode:** Store flags in a table, environment variables, or a dedicated service (LaunchDarkly, Unleash). Never in Python strings or SQL comments.
- **Canary validation matters:** Use rollout percentages with deterministic hashing (hash of `job_id % 100`) so the same records always see the same treatment across runs; random sampling will cause row count churn.
- **Connects to:** Circuit breakers (stop a pipeline if downstream errors spike), schema validation (flag a new column before making it mandatory), and gradual rollouts in dbt (via `execute` and env vars).
- **Revisit:** How flags interact with idempotency—if a flag flips mid-run, should you re-run all affected tasks? Build this into your orchestrator's retry logic.
