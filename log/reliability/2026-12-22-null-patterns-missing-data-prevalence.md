---
date: 2026-12-22
phase: reliability
topic: Null patterns: missing data prevalence
---

# Null patterns: missing data prevalence

*Quality, reliability and the professional layer*

## Concept

Null patterns—the systematic distribution and clustering of missing data—reveal whether missing values are random, structural, or indicative of data quality issues. Unlike simply counting nulls, understanding *why* and *where* they occur determines whether you can safely impute, exclude, or flag records downstream. A pipeline owner must distinguish between expected nulls (a job has no remote option, so `job_work_from_home` is legitimately null) and warning-sign nulls (salary is null in 60% of recent postings, suggesting upstream collection failure).

Missing data breaks trust when it silently biases analysis. If `salary_year_avg` is null only for jobs posted by certain recruiters, any salary analysis becomes recruiter-biased. If `job_location` is null for all remote roles, your geographic reporting is systematically wrong. Without documenting null patterns, you inherit technical debt: downstream consumers don't know whether to drop those rows, fill them, or escalate. Ownership means catching and explaining these patterns before stakeholders build decisions on incomplete data.

## Practice

**Problem:** You inherit the `job_postings_fact` table and notice salary data is sparse. You need to report what percentage of jobs have salary information, whether missingness clusters by job type or posting date, and flag which job titles are most affected—so you can decide whether to investigate the source or document the limitation.

```sql
WITH null_patterns AS (
  SELECT
    job_title_short,
    COUNT(*) as total_jobs,
    SUM(CASE WHEN salary_year_avg IS NULL THEN 1 ELSE 0 END) as null_salary_count,
    ROUND(100.0 * SUM(CASE WHEN salary_year_avg IS NULL THEN 1 ELSE 0 END) / 
      COUNT(*), 2) as null_salary_pct,
    SUM(CASE WHEN job_work_from_home IS NULL THEN 1 ELSE 0 END) as null_remote_count,
    MIN(job_posted_date) as earliest_posting,
    MAX(job_posted_date) as latest_posting
  FROM job_postings_fact
  GROUP BY job_title_short
)
SELECT *
FROM null_patterns
WHERE null_salary_pct > 20
ORDER BY null_salary_pct DESC;
```

This reveals which job titles have unreliable salary data, letting you document the limitation or investigate the source system.

## Notes

- **Mistake:** Treating all nulls identically. Remote work nulls (expected) need different handling than salary nulls (suspicious). Always ask "is this null meaningful or broken?"
- **Mistake:** Dropping all rows with any null without understanding impact. You might silently exclude an entire recruiter, job type, or time period, biasing results downstream.
- **Connected:** Data profiling, source system SLAs—null patterns often point to upstream collection or ETL bugs that belong in an incident log.
- **Connected:** Documentation and data contracts—a mature pipeline includes a "null handling policy" that explains why certain fields are sparse and how consumers should treat them.
- **Worth revisiting:** Temporal null patterns (did missingness change after a date?) often signal schema migrations, API changes, or vendor issues.
