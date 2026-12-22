---
date: 2026-12-22
phase: reliability
topic: Pattern discovery: frequency distributions and outliers
---

# Pattern discovery: frequency distributions and outliers

*Quality, reliability and the professional layer*

## Concept

Frequency distributions reveal the shape of your data: which values are common, rare, or impossible. Outliers are data points that deviate significantly from the expected distribution—they signal either real anomalies, data quality issues, or misunderstanding of your domain. As a pipeline owner, you must distinguish between legitimate outliers (a VP earning $500k) and corrupt ones (a salary of $999,999,999). Without this lens, you normalize garbage into reports and decisions.

Frequency analysis catches systematic problems early: missing categories, skewed distributions, or clustering that shouldn't exist. It's the bridge between raw ingestion and trusted data. When you skip this, you inherit technical debt: downstream teams lose confidence, alerting rules become brittle, and you spend weeks debugging why last month's numbers don't match this month's.

## Practice

**Problem:** A data analyst reports that Q3 job postings show wildly inconsistent salary data. Some roles have no salary, others have impossibly high values. You need to assess data quality before this feeds into hiring dashboards.

```sql
WITH salary_analysis AS (
  SELECT 
    job_title_short,
    COUNT(*) as posting_count,
    COUNT(salary_year_avg) as salary_provided,
    ROUND(100.0 * COUNT(salary_year_avg) / COUNT(*), 1) as pct_salary_coverage,
    PERCENTILE_CONT(0.25) WITHIN GROUP (ORDER BY salary_year_avg) as q1,
    PERCENTILE_CONT(0.50) WITHIN GROUP (ORDER BY salary_year_avg) as median,
    PERCENTILE_CONT(0.75) WITHIN GROUP (ORDER BY salary_year_avg) as q3,
    STDDEV(salary_year_avg) as stddev
  FROM job_postings_fact
  WHERE job_posted_date >= CURRENT_DATE - INTERVAL '90 days'
    AND salary_year_avg IS NOT NULL
  GROUP BY job_title_short
)
SELECT 
  job_title_short,
  posting_count,
  pct_salary_coverage,
  median,
  ROUND(q1 - 1.5 * (q3 - q1), 0) as outlier_floor,
  ROUND(q3 + 1.5 * (q3 - q1), 0) as outlier_ceiling,
  stddev
FROM salary_analysis
WHERE posting_count >= 10
ORDER BY stddev DESC;
```

Then identify the actual outliers:
```sql
SELECT 
  job_id, job_title_short, salary_year_avg, job_location, job_posted_date
FROM job_postings_fact
WHERE job_posted_date >= CURRENT_DATE - INTERVAL '90 days'
  AND salary_year_avg > 300000
ORDER BY salary_year_avg DESC
LIMIT 50;
```

This reveals whether high salaries cluster in specific roles/locations (legitimate) or are scattered anomalies (investigate source).

## Notes

- **Mistake:** Treating all outliers as errors. A data engineer in San Francisco earning $350k isn't wrong—it's the benchmark. Flag it only if it's isolated within that cohort.
- **Mistake:** Only checking mean/median. Use IQR (interquartile range) or z-scores; they're robust to skew and extreme values that distort averages.
- **Connection:** This feeds directly into data contracts and SLOs. Once you define "valid salary range," you can alert when ingestion violates it.
- **Revisit:** Understand your domain's natural asymmetry—salaries have a floor but no hard ceiling. Distributions won't be normal; use quantile-based methods, not normal assumptions.
- **Scaling concern:** Frequency analysis on 100M rows becomes expensive. Pre-aggregate daily or use sampling with confidence intervals for exploratory work, then validate on full data before shipping.
