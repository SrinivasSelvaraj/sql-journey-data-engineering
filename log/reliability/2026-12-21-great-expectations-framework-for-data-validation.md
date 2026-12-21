---
date: 2026-12-21
phase: reliability
topic: Great Expectations: framework for data validation
---

# Great Expectations: framework for data validation

*Quality, reliability and the professional layer*

## Concept

Great Expectations is a Python framework that transforms data validation from ad-hoc checks into declarative, testable contracts. Instead of writing brittle SQL queries or manual assertions scattered through your pipeline, you define *Expectations*—structured rules about what valid data looks like—and run them as first-class pipeline citizens. These checks execute before downstream processes consume bad data, catching issues at their source rather than cascading failures downstream.

It matters because pipelines fail silently all the time. A job posting with a NULL salary_year_avg doesn't break your SQL—it just silently corrupts your analytics. A date field parsed in the wrong timezone inflates numbers by hours. Without validation, you discover these problems when a stakeholder questions a metric, not when the data breaks. Great Expectations makes validation visible, repeatable, and embedded in your DAG (Airflow, dbt, etc.), so you *know* what entered your warehouse.

Without it, you're trusting that upstream systems haven't changed, that your assumptions about schema still hold, and that you'll notice when they don't. You end up owning the pipeline's correctness by accident—debugging why numbers shifted when actually the source schema changed last week.

## Practice

**Problem:** Your job_postings_fact table has become unreliable. Salary data is sometimes missing, job titles occasionally contain SQL injection attempts, the work_from_home flag is inconsistent (some rows have TRUE/FALSE, others have Yes/No strings), and job_posted_date has started arriving in future dates. You need to catch these before the fact table loads.

```sql
-- Great Expectations validation suite (Python pseudocode converted to concept)
-- In practice, you'd run this via ge.checkpoint() in your Airflow DAG

EXPECT salary_year_avg IS NOT NULL (or is_null allowed: 5% tolerance)
EXPECT salary_year_avg BETWEEN 20000 AND 500000
EXPECT job_title_short NOT LIKE '%<script>%' AND LENGTH(job_title_short) < 200
EXPECT job_work_from_home IN (TRUE, FALSE) -- strict type check
EXPECT job_posted_date <= CURRENT_DATE() -- no future dates
EXPECT job_location IS NOT NULL
EXPECT job_id IS UNIQUE AND NOT NULL

-- SQL materialization of the validation step (runs *before* your fact table insert)
WITH validation_checks AS (
  SELECT
    COUNT(*) as total_rows,
    COUNT(CASE WHEN salary_year_avg IS NULL THEN 1 END) as null_salaries,
    COUNT(CASE WHEN salary_year_avg NOT BETWEEN 20000 AND 500000 THEN 1 END) as out_of_range,
    COUNT(CASE WHEN job_work_from_home NOT IN (TRUE, FALSE) THEN 1 END) as invalid_wfh,
    COUNT(CASE WHEN job_posted_date > CURRENT_DATE() THEN 1 END) as future_dates
  FROM staging_job_postings
)
SELECT * FROM validation_checks
WHERE null_salaries > total_rows * 0.05
   OR out_of_range > 0
   OR invalid_wfh > 0
   OR future_dates > 0
-- If this query returns rows, your Airflow task fails and alerts fire
```

## Notes

- **Common mistake:** Defining Expectations too strictly early, then spending weeks adjusting thresholds. Start permissive (log-only mode), gather baseline metrics, *then* tighten. Set `result_format: SUMMARY` before `COMPLETE`.
- **Checkpoint thinking:** Great Expectations shines when integrated as a DAG task—validate staging data before the INSERT, validate after the INSERT to catch transformation bugs, validate on a schedule to catch upstream degradation.
- **Adjacent skills:** Connects directly to data contracts (soda, dbt tests, schema registries), observability (logging validation results to your warehouse for trending), and incident response (knowing *which* validation failed tells you exactly where to look).
- **Revisit:** Data profiling first (Great Expectations has built-in profilers). Expectations without understanding your baseline distribution = alert fatigue.
- **Tool integration:** dbt tests are simpler for single-column checks; Great Expectations wins when you need rich context (expectations tied to Slack alerts, metrics trending, cross-column logic).
