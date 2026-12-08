---
date: 2026-12-08
phase: pipelines
topic: A/B testing frameworks: pipeline variant selection
---

# A/B testing frameworks: pipeline variant selection

*Pipelines and orchestration*

## Concept

A/B testing frameworks require pipeline logic to route traffic or data through mutually exclusive variant branches, then track which variant was assigned. Without explicit variant selection in your pipeline, you lose the ability to reproducibly map events back to their experimental condition—a failed join or missing metadata means invalidated analysis. This is especially critical in data engineering because variants often influence downstream transformations (different ML models, feature sets, or business rules), and reproducibility depends on deterministic, logged assignment.

Variant selection typically happens at an early pipeline stage and must be: (1) deterministic given a user/entity ID, so the same user always sees the same variant in reruns, (2) logged in a fact table or event stream so analysis can join back to assignment, and (3) configured externally (not hardcoded) so you can flip treatments without redeploying. Without this, you end up with silent data quality issues where variant assignment drifts mid-experiment or gets lost on job retry.

## Practice

**Problem:** You ingest job postings daily. Product wants to A/B test a new salary estimation model on 50% of postings (control uses historical average, treatment uses ML model). Your pipeline must:
- Deterministically assign each job posting to control or treatment based on job_id
- Persist the assignment so downstream jobs can join it
- Handle late arrivals (a reposted job should keep its original assignment)
- Log the assignment date so you can audit which variant was live when

**Solution:**

```sql
-- Step 1: Create variant assignment fact table (runs once or on config change)
CREATE TABLE job_posting_ab_assignments (
  job_id INT,
  variant STRING,
  assigned_date DATE,
  experiment_id STRING,
  PRIMARY KEY (job_id, experiment_id)
);

-- Step 2: Deterministic assignment logic (use job_id hash % 100 < 50 for 50/50 split)
INSERT INTO job_posting_ab_assignments
SELECT
  jp.job_id,
  CASE 
    WHEN ABS(FARM_FINGERPRINT(CAST(jp.job_id AS STRING)) % 100) < 50 THEN 'treatment'
    ELSE 'control'
  END AS variant,
  CURRENT_DATE() AS assigned_date,
  'salary_model_v2' AS experiment_id
FROM job_postings_fact jp
LEFT JOIN job_posting_ab_assignments existing
  ON jp.job_id = existing.job_id
  AND existing.experiment_id = 'salary_model_v2'
WHERE existing.job_id IS NULL
  AND jp.job_posted_date >= CURRENT_DATE() - 1;

-- Step 3: Join assignment in downstream processing
SELECT
  jp.job_id,
  jp.job_title_short,
  jp.salary_year_avg,
  CASE
    WHEN assign.variant = 'treatment' THEN ml_estimate_salary(jp.job_title_short, jp.job_location)
    ELSE jp.salary_year_avg
  END AS final_salary,
  assign.variant,
  assign.assigned_date
FROM job_postings_fact jp
INNER JOIN job_posting_ab_assignments assign
  ON jp.job_id = assign.job_id
WHERE jp.job_posted_date >= CURRENT_DATE() - 7;
```

## Notes

- **Idempotency trap:** Use LEFT JOIN to existing assignments to prevent re-randomizing on replay; variant assignment is a one-time decision, not recalculated each run.
- **Hash function choice matters:** FARM_FINGERPRINT, MD5, or CRC32 must be stable across runs and languages; document which one and use it consistently across all pipelines.
- **Late arrivals and backfill:** If you backfill historical data after the experiment ends, decide whether to assign retroactively (biased) or exclude old data (safest).
- **Configuration as data:** Store experiment_id, start_date, end_date, split ratio in a config table; reference it in your assignment logic so product can toggle experiments without code changes.
- **Connects to:** feature flags (runtime variant selection), experiment tracking systems (MLflow, Kubeflow), and reproducibility/idempotency patterns; also adjacent to cohort/segmentation logic in CDPs.
