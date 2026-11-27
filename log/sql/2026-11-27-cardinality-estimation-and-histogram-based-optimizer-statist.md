---
date: 2026-11-27
phase: sql
topic: Cardinality estimation and histogram-based optimizer statistics
---

# Cardinality estimation and histogram-based optimizer statistics

*SQL for analytics and engineering*

## Concept

Cardinality estimation is the query optimizer's prediction of how many rows will pass through each step of a query plan. The optimizer uses **histogram-based statistics**—distributions of column values stored in system catalogs—to estimate selectivity (what fraction of rows survive a filter). When estimates are accurate, the optimizer chooses efficient join orders and access methods; when estimates are wildly wrong, it may pick a nested-loop join when a hash join would be 100× faster, or scan a table when an index would be better.

Histogram statistics break down when: (1) data distributions shift after the stats were last gathered (e.g., job salaries spike, but the histogram is months old), (2) column values are highly skewed (a few job titles dominate, but the histogram assumes uniformity), or (3) predicates combine in ways the optimizer cannot decompose (e.g., `WHERE salary > 100000 AND job_title_short = 'Data Analyst'` requires knowing the correlation between salary and title, which simple column histograms miss).

Without reliable cardinality estimates, you get plan disasters: full table scans instead of index seeks, Cartesian products from misestimated join selectivity, or memory-intensive sorts that spill to disk. In interviews, this matters because you must recognize when a query plan is bad *despite* looking syntactically correct, and understand why—often it's a cardinality surprise.

## Practice

**Problem:** You are querying `job_postings_fact` to find remote data analyst roles posted in the last 90 days with salary > $120k. The table has 500k rows. You write this query and notice the optimizer chooses a full table scan instead of an index on `job_posted_date`. Why might this happen, and how do you fix it?

```sql
-- Original query: assumes optimizer will use an index on job_posted_date
SELECT job_id, job_title_short, salary_year_avg, job_location
FROM job_postings_fact
WHERE job_posted_date >= CURRENT_DATE - INTERVAL '90 days'
  AND job_title_short = 'Data Analyst'
  AND salary_year_avg > 120000
  AND job_work_from_home = TRUE;

-- Solution: Gather fresh histogram statistics
-- (Syntax varies by DB; example for PostgreSQL)
ANALYZE job_postings_fact;

-- If the full table scan persists, check the selectivity estimate:
EXPLAIN (ANALYZE, BUFFERS) 
SELECT job_id, job_title_short, salary_year_avg, job_location
FROM job_postings_fact
WHERE job_posted_date >= CURRENT_DATE - INTERVAL '90 days'
  AND job_title_short = 'Data Analyst'
  AND salary_year_avg > 120000
  AND job_work_from_home = TRUE;

-- If the histogram underestimates (e.g., predicts 50 rows but finds 50k),
-- rewrite to give the optimizer a better hint by filtering in stages
-- or by collecting sample statistics on multi-column correlations:
-- For immediate relief, use an index hint or materialized subquery:
SELECT job_id, job_title_short, salary_year_avg, job_location
FROM (
  SELECT * FROM job_postings_fact
  WHERE job_posted_date >= CURRENT_DATE - INTERVAL '90 days'
  -- This pushes the most selective filter first; forces indexed access
) filtered
WHERE job_title_short = 'Data Analyst'
  AND salary_year_avg > 120000
  AND job_work_from_home = TRUE;
```

## Notes

- **Stale statistics kill plans:** Always run `ANALYZE` / `UPDATE STATISTICS` after bulk loads or major data shifts. Set up automated stats gathering in production.
- **Skewed distributions fool uniform histograms:** If 90% of job postings are "Software Engineer," a histogram bucketing by title may drastically underestimate selectivity of `job_title_short = 'Data Analyst'`.
- **Multi-column predicates break independence:** Histograms treat columns independently, but salary and job title are often correlated (data analysts rarely earn $500k). The optimizer cannot see this without extended statistics or column groups.
- **EXPLAIN (ANALYZE, BUFFERS) is your diagnostic tool:** Compare estimated vs. actual row counts at each node to spot where the optimizer's model broke down.
- **Bridges to: index design, join order optimization, cost-based vs. rule-based optimization, and adaptive query execution** (modern engines replan mid-flight if cardinality estimates miss badly).
