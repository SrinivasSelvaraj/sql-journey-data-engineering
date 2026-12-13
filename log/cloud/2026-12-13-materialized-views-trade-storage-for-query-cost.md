---
date: 2026-12-13
phase: cloud
topic: Materialized views: trade storage for query cost
---

# Materialized views: trade storage for query cost

*Cloud platforms and storage*

## Concept

A materialized view is a database object that stores the *results* of a query physically on disk, rather than recomputing it every time. When you query a materialized view, you're reading pre-aggregated or pre-joined data instead of scanning raw tables. This trades storage cost (keeping duplicate data) for query cost (avoiding expensive aggregations, joins, or window functions repeatedly).

Materialized views matter most when the same expensive query runs frequently and the underlying data doesn't change constantly. For example, if you run a dashboard query that joins three tables and aggregates 100M rows, materializing it means every dashboard refresh hits a small pre-computed table instead. Without materialization, you either accept slow dashboards or waste compute rerunning the same calculation.

They break down when you ignore refresh lag. A materialized view becomes stale if the source data changes and the view isn't refreshed. This creates a silent correctness problem: your query returns "correct" data that's actually three days old. Cloud platforms charge for both storage (keeping the view) and compute (refreshing it), so you must justify both costs against staleness tolerance.

## Practice

**Problem:** A reporting team queries `job_postings_fact` hundreds of times per day, always asking: "How many remote jobs by title and salary band were posted each week?" This aggregation scans 50M rows every time and takes 8 seconds.

```sql
-- Original expensive query (runs hundreds of times daily)
SELECT 
  DATE_TRUNC('week', job_posted_date) AS week,
  job_title_short,
  CASE 
    WHEN salary_year_avg < 60000 THEN '<60k'
    WHEN salary_year_avg < 100000 THEN '60-100k'
    ELSE '100k+'
  END AS salary_band,
  COUNT(*) AS posting_count
FROM job_postings_fact
WHERE job_work_from_home = TRUE
GROUP BY 1, 2, 3;

-- Solution: Create materialized view
CREATE MATERIALIZED VIEW mv_remote_jobs_by_week AS
SELECT 
  DATE_TRUNC('week', job_posted_date) AS week,
  job_title_short,
  CASE 
    WHEN salary_year_avg < 60000 THEN '<60k'
    WHEN salary_year_avg < 100000 THEN '60-100k'
    ELSE '100k+'
  END AS salary_band,
  COUNT(*) AS posting_count
FROM job_postings_fact
WHERE job_work_from_home = TRUE
GROUP BY 1, 2, 3;

-- Queries now hit the view (sub-second response)
SELECT * FROM mv_remote_jobs_by_week WHERE week >= CURRENT_DATE - INTERVAL '8 weeks';

-- Refresh on schedule (e.g., daily)
REFRESH MATERIALIZED VIEW CONCURRENTLY mv_remote_jobs_by_week;
```

## Notes

- **Refresh strategy matters.** `REFRESH MATERIALIZED VIEW CONCURRENTLY` locks fewer reads but requires a unique index; full refresh locks the view. Choose based on staleness tolerance and lock sensitivity.
- **Storage overhead is real.** A materialized view duplicates data. If your base table is 10 GB and the view is 2 GB, you're paying for 12 GB total. Only materialize if query savings justify it.
- **Staleness is invisible.** Users see fast queries and assume current data. Document refresh frequency and timestamp the view if end-users need to verify freshness.
- **Adjacent concept:** incremental materialization (only updating changed rows) and query result caching (temporary, automatic) offer middle grounds. Some platforms (Snowflake, BigQuery) blur these lines with auto-caching.
- **When to revisit:** if queries against the view become slow (the view itself needs an index), or if refresh time grows (source data got larger), you've hit limits and need to rethink the aggregation level or refresh frequency.
