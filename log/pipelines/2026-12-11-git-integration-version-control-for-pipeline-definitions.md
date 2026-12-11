---
date: 2026-12-11
phase: pipelines
topic: Git integration: version control for pipeline definitions
---

# Git integration: version control for pipeline definitions

*Pipelines and orchestration*

## Concept

Git version control for pipeline definitions ensures that every change to DAGs, SQL transforms, and orchestration configs is tracked, reviewable, and reversible. Without it, you lose the ability to audit who changed what, when, and why—and you cannot safely roll back a pipeline that broke production. This is especially critical in data engineering because a single misconfigured transformation can corrupt months of downstream analytics.

Version control also enables branching workflows: develop and test pipeline changes on feature branches before merging to main, which then triggers production deployments. Tools like dbt, Airflow, and Prefect all expect pipeline code to live in Git; your CI/CD system polls the repo and deploys on merge. Without Git integration, you're managing pipeline versions manually, which scales poorly and creates silent failures.

The core failure mode is "pipeline drift"—changes made directly in the UI or via ad-hoc scripts that never get committed. Six months later, you have no record of why a transform behaves differently in prod than in your local environment. Git forces a commit-and-review gate, making pipeline changes as deliberate as code changes.

## Practice

**Problem:** Your data team frequently updates the salary calculation logic for `job_postings_fact`, but changes are inconsistent across environments. You need to version-control the transform and ensure only reviewed changes reach production.

```sql
-- pipelines/transforms/job_postings_fact.sql
-- Tracked in Git; deployed via CI/CD on merge to main
-- Commit hash: a1b2c3d | Author: data-eng | Date: 2024-01-15

{{ config(
    materialized='table',
    schema='analytics'
) }}

SELECT
    job_id,
    job_title_short,
    CASE 
        WHEN salary_year_avg > 150000 THEN 'senior'
        WHEN salary_year_avg > 80000 THEN 'mid'
        ELSE 'junior'
    END AS salary_band,
    job_work_from_home,
    job_posted_date,
    job_location,
    CURRENT_TIMESTAMP AS dbt_loaded_at
FROM {{ source('raw', 'job_postings') }}
WHERE job_posted_date >= DATEADD(day, -90, CURRENT_DATE)
```

This file lives in `git` and is reviewed in a pull request before merge. Any rollback is `git revert <commit>`, not manual SQL edits.

## Notes

- **Mistake:** Committing secrets (API keys, DB passwords) in pipeline code. Use `.gitignore` and environment variable injection via your orchestrator instead.
- **Mistake:** Merging pipeline changes without running them on a staging branch first. Always gate production deployments on a passing CI/CD test suite.
- **Connection:** Git + CI/CD + schema versioning form the triad of safe pipeline deployment; none work in isolation.
- **Revisit:** How to structure `.dbt/profiles.yml` and `airflow.cfg` so they reference secrets managers, not committed credentials.
- **Adjacent:** Merge request templates that require a data contract change log (schema additions, breaking renames) reduce downstream breakage.
