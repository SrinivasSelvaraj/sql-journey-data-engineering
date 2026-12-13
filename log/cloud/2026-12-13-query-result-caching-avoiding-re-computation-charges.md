---
date: 2026-12-13
phase: cloud
topic: Query result caching: avoiding re-computation charges
---

# Query result caching: avoiding re-computation charges

*Cloud platforms and storage*

## Concept

Query result caching stores the output of a completed query so identical requests return cached data instead of re-scanning tables. On cloud platforms like BigQuery, Snowflake, and Redshift, you pay per byte scanned—not per query—so re-running the same query on unchanged data wastes money. Most platforms cache results for 24 hours by default, but only if the query is *exactly* identical (same SQL text, same parameters) and the underlying tables haven't been modified.

Caching becomes critical in dashboards, reports, and iterative analysis where analysts run similar queries multiple times. Without it, a dashboard refreshing every 15 minutes might scan gigabytes unnecessarily. Breaking caching happens when you change whitespace, add comments, use different functions (`CURRENT_DATE()` vs hardcoded dates), or modify table data between runs—each is treated as a new query.

The cost impact is substantial: a 10 GB query run 20 times without caching costs 200 GB of scans; with caching, the first run costs 10 GB and the remaining 19 hit the cache for near-zero cost.

## Practice

**Problem:** Your analytics team runs a morning report querying job postings from the last 90 days, filtered by work-from-home status. Three analysts independently run similar queries within 30 minutes, each scanning the full table. How do you cache effectively?

```sql
-- BAD: These do NOT share cache (whitespace, function differences)
SELECT job_title_short, AVG(salary_year_avg)
FROM job_postings_fact
WHERE job_work_from_home = TRUE 
  AND job_posted_date >= CURRENT_DATE() - 90
GROUP BY job_title_short;

-- BAD: Same query, different formatting — cache miss
SELECT job_title_short,AVG(salary_year_avg) FROM job_postings_fact 
WHERE job_work_from_home=TRUE AND job_posted_date>=CURRENT_DATE()-90 
GROUP BY job_title_short;

-- GOOD: Hardcode date, exact formatting, store as view or materialized query
SELECT job_title_short, AVG(salary_year_avg)
FROM job_postings_fact
WHERE job_work_from_home = TRUE 
  AND job_posted_date >= '2024-09-15'
GROUP BY job_title_short;

-- BEST: Create materialized table or scheduled query
CREATE TABLE job_postings_90d_wfh AS
SELECT job_title_short, AVG(salary_year_avg) as avg_salary, COUNT(*) as count
FROM job_postings_fact
WHERE job_work_from_home = TRUE 
  AND job_posted_date >= '2024-09-15'
GROUP BY job_title_short;
```

## Notes

- **Avoid `CURRENT_DATE()`, `NOW()`, `RAND()`**: These non-deterministic functions change per execution, breaking cache every time. Use hardcoded dates for cacheable queries or refresh schedules for materialized tables.
- **Monitor query statistics**: Most platforms show cache hit/miss in query execution details. BigQuery shows "Cache" in bytes processed; Snowflake shows "Result reuse" in query history—check these to validate caching is working.
- **Connected to: query optimization & cost governance**: Caching is half the puzzle; the other half is writing efficient queries (using partitions, clustering, pruning columns). Both reduce bytes scanned.
- **Watch metadata changes**: Renaming columns, adding/dropping fields, or changing table schemas invalidates cache. Plan schema carefully to minimize churn.
- **Trade-off with freshness**: Aggressive caching (long TTL) reduces cost but may serve stale data. Set cache duration based on data SLA, not just cost—a stale salary report is worse than a 20% cost overage.
