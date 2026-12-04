---
date: 2026-12-04
phase: modelling
topic: Aggregate fact tables: pre-computed rollups and their maintenance
---

# Aggregate fact tables: pre-computed rollups and their maintenance

*Data modelling and warehousing*

## Concept

An aggregate fact table is a pre-computed summary of detailed transactions, storing rolled-up metrics at a chosen grain (e.g., per day, per region, per job category). Instead of querying millions of individual job postings every time you need "average salary by location," you query a much smaller aggregate table that already contains those sums, counts, and averages. This trades storage and ETL complexity for query speed and predictable performance.

Without aggregate tables, analytical queries become expensive. A dashboard that joins job postings across three dimensions, filters by date range, and groups by five attributes might scan millions of rows repeatedly. Aggregate tables eliminate that scan—the answer is already there. They become essential when your fact table grows beyond millions of rows or when the same aggregations power multiple dashboards and reports.

The cost is maintenance: every time new raw facts arrive, the aggregate must be recalculated or incrementally updated. If that process breaks or lags, queries return stale or incomplete results. The contract between the aggregate and its source must be clear and monitored.

## Practice

**Problem:** Your analytics team runs a daily dashboard showing average salary, job count, and remote-work percentage by job_title_short and job_location. The job_postings_fact table now has 50 million rows and dashboard queries are timing out. You need an aggregate table that pre-computes these metrics daily.

```sql
-- Create the aggregate fact table at the grain of job_title_short, location, and date
CREATE TABLE job_postings_agg_daily (
    job_title_short VARCHAR,
    job_location VARCHAR,
    snapshot_date DATE,
    job_count INT,
    avg_salary_year DECIMAL(10, 2),
    pct_remote DECIMAL(5, 2),
    min_salary_year DECIMAL(10, 2),
    max_salary_year DECIMAL(10, 2),
    inserted_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (job_title_short, job_location, snapshot_date)
);

-- ETL: Run daily after raw data loads
INSERT INTO job_postings_agg_daily
SELECT
    job_title_short,
    job_location,
    job_posted_date AS snapshot_date,
    COUNT(*) AS job_count,
    AVG(salary_year_avg) AS avg_salary_year,
    SUM(CASE WHEN job_work_from_home THEN 1 ELSE 0 END) * 100.0 / COUNT(*) AS pct_remote,
    MIN(salary_year_avg) AS min_salary_year,
    MAX(salary_year_avg) AS max_salary_year
FROM job_postings_fact
WHERE job_posted_date = CURRENT_DATE - 1  -- Yesterday's new postings only
GROUP BY job_title_short, job_location, job_posted_date
ON CONFLICT (job_title_short, job_location, snapshot_date)
DO UPDATE SET
    job_count = EXCLUDED.job_count,
    avg_salary_year = EXCLUDED.avg_salary_year,
    pct_remote = EXCLUDED.pct_remote,
    min_salary_year = EXCLUDED.min_salary_year,
    max_salary_year = EXCLUDED.max_salary_year;

-- Dashboard query: now sub-millisecond
SELECT
    job_title_short,
    job_location,
    snapshot_date,
    job_count,
    avg_salary_year,
    pct_remote
FROM job_postings_agg_daily
WHERE snapshot_date BETWEEN '2024-01-01' AND '2024-01-31'
ORDER BY avg_salary_year DESC;
```

## Notes

- **Grain mismatch**: Define your aggregate grain (daily? by region? by category?) before building it. Changing it later means rebuilding and rewriting downstream queries. Document the grain clearly in a data dictionary.
- **Staleness risk**: If the ETL job fails silently, dashboards show outdated answers. Use monitoring alerts on aggregate row counts and last-refresh timestamps.
- **Double-counting**: Be careful with additive vs. non-additive measures. Counts and sums aggregate cleanly across time; averages and percentiles do not—you must store numerator and denominator separately or recalculate from the detail.
- **Conformed dimensions**: Keep aggregate tables joined to the same dimension tables (date, location, job titles) so business users see consistent definitions everywhere.
- **Incremental refresh patterns**: Full rebuilds are expensive at scale. Use insert-only or upsert patterns (as shown) to process only new or changed raw facts, then merge results into the aggregate.
