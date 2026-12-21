---
date: 2026-12-21
phase: reliability
topic: Drift detection: schema and distribution changes
---

# Drift detection: schema and distribution changes

*Quality, reliability and the professional layer*

## Concept

Drift detection is the continuous monitoring of data for two distinct failure modes: **schema drift** (structural changes like dropped columns, type conversions, or new required fields) and **distribution drift** (statistical changes in values, like salary ranges shifting or work-from-home ratios inverting). Schema drift breaks pipelines immediately; distribution drift breaks them subtly—your ETL runs successfully but feeds stale assumptions to analytics and ML models, producing silent failures that compound over time.

The stakes rise as you move from building pipelines to owning them. Early-stage work tolerates manual discovery: "the salary column changed types, we'll fix it tomorrow." Owned pipelines must catch drift programmatically before it reaches consumers. Without drift detection, you inherit technical debt: downstream teams discover issues through corrupted reports, model accuracy decays unnoticed, and you lose credibility when the pipeline is "working" but delivering wrong answers.

Drift detection is not validation—it doesn't judge rightness, only change. A source system adding a new required field or shifting from USD to EUR are legitimate business events, not errors. Your job is to surface the change fast enough to decide: is this expected? Do we need to adapt? Or is this a misconfiguration upstream?

## Practice

**Problem:** The job_postings_fact table is ingested daily from a source API. Last week, job_title_short values shifted from 4–8 categories to 15+. Salary distributions changed: job_work_from_home went from 23% true to 61% true in a single day. You need to detect both changes and alert, without blocking the pipeline.

```sql
-- Schema drift detection
CREATE OR REPLACE TABLE job_postings_schema_audit AS
SELECT
  CURRENT_DATE() as audit_date,
  column_name,
  data_type,
  is_nullable,
  LAG(data_type) OVER (PARTITION BY column_name ORDER BY audit_date) as prev_type,
  CASE WHEN data_type != LAG(data_type) OVER (PARTITION BY column_name ORDER BY audit_date) 
    THEN 'TYPE_CHANGED' ELSE 'OK' END as schema_status
FROM information_schema.columns
WHERE table_schema = 'analytics' AND table_name = 'job_postings_fact'
ORDER BY audit_date DESC, column_name;

-- Distribution drift detection
WITH daily_stats AS (
  SELECT
    CURRENT_DATE() as stat_date,
    'salary_year_avg' as metric,
    APPROX_QUANTILES(salary_year_avg, 100)[OFFSET(50)] as p50,
    APPROX_QUANTILES(salary_year_avg, 100)[OFFSET(95)] as p95,
    AVG(salary_year_avg) as mean_val,
    STDDEV(salary_year_avg) as stddev_val,
    COUNT(*) as row_count
  FROM job_postings_fact
  WHERE job_posted_date = CURRENT_DATE()
  UNION ALL
  SELECT
    CURRENT_DATE(),
    'job_work_from_home_rate',
    ROUND(100 * SUM(CAST(job_work_from_home AS INT64)) / COUNT(*), 2) as pct_true,
    NULL, NULL, NULL, COUNT(*)
  FROM job_postings_fact
  WHERE job_posted_date = CURRENT_DATE()
)
SELECT
  curr.stat_date,
  curr.metric,
  curr.p50 as current_p50,
  LAG(curr.p50) OVER (PARTITION BY curr.metric ORDER BY curr.stat_date) as prev_p50,
  CASE 
    WHEN ABS(curr.p50 - LAG(curr.p50) OVER (PARTITION BY curr.metric ORDER BY curr.stat_date)) 
      > 0.2 * LAG(curr.p50) OVER (PARTITION BY curr.metric ORDER BY curr.stat_date)
    THEN 'DRIFT_DETECTED' ELSE 'OK' 
  END as drift_status
FROM daily_stats curr
ORDER BY curr.stat_date DESC, curr.metric;
```

## Notes

- **Schema drift catches fast, distribution drift catches late.** Automate schema checks in pre-load validation; distribution checks are cheaper to run as post-load audits on aggregates, not raw rows. Use quantiles (p50, p95, p99) rather than raw min/max—they're robust to outliers.

- **Drift ≠ bad data.** A sudden shift in work-from-home prevalence might reflect a real business change (remote roles trending), not a bug. Your alert system should *surface*, not *block*—let humans decide.

- **Connects to data contracts.** Drift detection without a contract (expected ranges, acceptable domains, SLA for change notification) becomes noise. Define what "acceptable drift" looks like per field before you instrument.

- **Watch the metadata layer.** Track not just values but column adds, deletions, and renames. Many teams miss schema drift because they query information
