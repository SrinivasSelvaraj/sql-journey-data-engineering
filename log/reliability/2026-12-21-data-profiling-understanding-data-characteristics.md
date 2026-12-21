---
date: 2026-12-21
phase: reliability
topic: Data profiling: understanding data characteristics
---

# Data profiling: understanding data characteristics

*Quality, reliability and the professional layer*

## Concept

Data profiling is the systematic analysis of data distributions, patterns, completeness, and anomalies—before you build transformations on top of it. It answers: What's actually in this dataset? What's missing? What's wrong? A pipeline builder writes code that *assumes* data looks correct. Someone trusted to own it profiles first, documents findings, and builds guardrails based on reality.

This matters most at three moments: when inheriting a new source, after schema changes, and before defining SLAs. A missing profile is why production pipelines fail silently—salary values suddenly become NULL, locations appear in unexpected formats, or date ranges shift. You ship downstream bad data and discover it three layers later when a dashboard breaks.

Without profiling, you're flying blind. You don't know if 10% null values are acceptable, if job_posted_date sometimes lands in 2050, or if salary_year_avg contains outliers that represent data entry errors. Profiling transforms that ambiguity into documented facts, which becomes your foundation for validation rules and alerting.

## Practice

**Problem:** You inherit the job_postings_fact table. You need to understand data quality before writing any dependent logic. What are the actual value distributions, missing data patterns, and anomalies?

```sql
-- Data profiling query for job_postings_fact
SELECT
  'job_id' as column_name,
  COUNT(*) as total_records,
  COUNT(DISTINCT job_id) as distinct_count,
  COUNT(*) - COUNT(DISTINCT job_id) as duplicates,
  NULL as null_count,
  NULL as min_val,
  NULL as max_val
FROM job_postings_fact

UNION ALL

SELECT
  'salary_year_avg',
  COUNT(*),
  COUNT(DISTINCT salary_year_avg),
  0,
  COUNT(*) - COUNT(salary_year_avg),
  CAST(MIN(salary_year_avg) AS STRING),
  CAST(MAX(salary_year_avg) AS STRING)
FROM job_postings_fact

UNION ALL

SELECT
  'job_posted_date',
  COUNT(*),
  COUNT(DISTINCT job_posted_date),
  0,
  COUNT(*) - COUNT(job_posted_date),
  CAST(MIN(job_posted_date) AS STRING),
  CAST(MAX(job_posted_date) AS STRING)
FROM job_postings_fact

UNION ALL

SELECT
  'job_work_from_home',
  COUNT(*),
  COUNT(DISTINCT job_work_from_home),
  0,
  COUNT(*) - COUNT(job_work_from_home),
  NULL,
  NULL
FROM job_postings_fact;

-- Supplemental: check salary outliers and location patterns
SELECT
  PERCENTILE_CONT(0.25) OVER () as q1_salary,
  PERCENTILE_CONT(0.50) OVER () as median_salary,
  PERCENTILE_CONT(0.75) OVER () as q3_salary,
  PERCENTILE_CONT(0.95) OVER () as p95_salary
FROM job_postings_fact
WHERE salary_year_avg IS NOT NULL
LIMIT 1;

SELECT job_location, COUNT(*) as freq FROM job_postings_fact GROUP BY job_location ORDER BY freq DESC LIMIT 20;
```

## Notes

- **Don't assume schema = reality.** A BOOLEAN column might contain NULLs, strings, or unexpected values. A DATE column might have future dates or epoch defaults. Profile every time.
- **Profile is not validation.** Profiling *documents* what exists. Validation *enforces* what should exist. Do profiling first, then use those findings to build validation rules (dbt tests, Great Expectations, etc.).
- **Automate ongoing profiles.** Run profiling queries as scheduled jobs, store results in a metadata table, and alert when distributions shift. This catches silent data degradation before it breaks pipelines.
- **Connects to:** schema discovery, data quality frameworks (dbt, GX), anomaly detection, and SLA definition. Profiling is the input to all of these.
- **Revisit after:** schema migrations, source system changes, significant business logic changes, or when a downstream consumer reports unexpected behavior.
