---
date: 2026-12-21
phase: reliability
topic: Deequ: distributed data quality checks
---

# Deequ: distributed data quality checks

*Quality, reliability and the professional layer*

## Concept

Deequ is an open-source library built on Apache Spark that enables programmatic, scalable data quality checks across distributed datasets. Rather than writing ad-hoc validation queries, you define quality constraints—completeness, uniqueness, range checks, pattern matching—that run efficiently on large data volumes and produce metrics you can threshold, alert on, and version.

What breaks without it: data pipelines inherit garbage silently. A nullable column you assumed was populated, a salary field that accepted negative values, a date that was never validated—these corrupt downstream models, analytics, and decisions before anyone notices. Manual spot-checks don't scale; they're reactive, tribal knowledge, and prone to drift. Deequ makes validation systematic and repeatable, turning it from a toil task into an observable contract.

It matters most when you own a pipeline end-to-end—when bad data reaching consumers reflects on you. It's the layer between "my code runs" and "my data is trustworthy."

## Practice

**Problem**: Your `job_postings_fact` table has incomplete coverage. You need to ensure salary data is present for at least 90% of records, job titles are non-empty, posting dates fall within the last 3 years, and job locations don't contain obvious junk (nulls or single characters).

```sql
-- Deequ-equivalent validation (pseudocode in SQL for clarity)
SELECT
  COUNT(*) as total_records,
  COUNT(CASE WHEN salary_year_avg IS NOT NULL THEN 1 END) as salary_non_null,
  ROUND(100.0 * COUNT(CASE WHEN salary_year_avg IS NOT NULL THEN 1 END) / COUNT(*), 2) as salary_completeness_pct,
  COUNT(CASE WHEN job_title_short IS NULL OR job_title_short = '' THEN 1 END) as invalid_titles,
  COUNT(CASE WHEN job_posted_date < CURRENT_DATE - INTERVAL '3 years' OR job_posted_date > CURRENT_DATE THEN 1 END) as out_of_range_dates,
  COUNT(CASE WHEN job_location IS NULL OR LENGTH(job_location) <= 1 THEN 1 END) as invalid_locations
FROM job_postings_fact;

-- Assertions:
-- salary_completeness_pct >= 90
-- invalid_titles = 0
-- out_of_range_dates = 0
-- invalid_locations / total_records < 0.05
```

In Deequ (Python/Scala), this becomes a reusable check suite you version, schedule, and alert on—with automatic profiling if you skip the assertions.

## Notes

- **Profiling vs. verification**: Deequ shines at both—run it without assertions first to *understand* your data distribution, then lock in constraints. Many skip profiling and write brittle checks.
- **Threshold fatigue**: Set thresholds too tight and you'll ignore alerts; too loose and they're noise. Start conservative, loosen as your data stabilizes.
- **Connects to**: data contracts (Deequ enforces them), observability/monitoring (emit metrics to your dashboard), and lineage (know which table broke the chain).
- **Common mistake**: treating Deequ as a cleanup tool. It validates; it doesn't fix. Pair it with a quarantine or remediation workflow downstream.
- **Worth revisiting**: how to integrate Deequ results into dbt tests or Great Expectations—the ecosystem is converging, and tool choice matters less than consistency.
