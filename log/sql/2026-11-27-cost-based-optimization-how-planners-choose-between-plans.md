---
date: 2026-11-27
phase: sql
topic: Cost-based optimization: how planners choose between plans
---

# Cost-based optimization: how planners choose between plans

*SQL for analytics and engineering*

## Concept

A cost-based optimizer (CBO) assigns estimated *costs* to different execution plans—based on table statistics, index availability, and operation complexity—then selects the plan with the lowest predicted cost. This is how systems like PostgreSQL, MySQL, and Snowflake decide whether to use an index scan, full table scan, nested loop join, or hash join. Without cost estimation, the planner might naively choose a sequential scan on a 1-billion-row table when an indexed lookup would run 1000× faster.

The optimizer relies on accurate statistics: row counts, cardinality estimates, NULL ratios, and value distributions. If statistics are stale or missing, the CBO may make poor choices. For instance, if the planner believes a filtered result will return 100 rows but actually returns 10 million, it might pick a nested loop join instead of a hash join, crushing performance. Understanding *why* the planner chose a plan—not just accepting its choice—is essential for debugging slow queries and writing predicates that play well with the optimizer.

## Practice

**Problem:** You need to find the average salary for work-from-home job postings in a specific location, posted in the last 90 days. Write a query and reason about whether an index on `(job_work_from_home, job_location, job_posted_date)` would help the planner choose a better plan.

```sql
SELECT 
  AVG(salary_year_avg) AS avg_salary
FROM job_postings_fact
WHERE job_work_from_home = TRUE
  AND job_location = 'San Francisco, CA'
  AND job_posted_date >= CURRENT_DATE - INTERVAL '90 days'
  AND salary_year_avg IS NOT NULL;
```

**Reasoning:** The planner estimates selectivity for each predicate. If work-from-home postings are ~30% of rows, location match is ~5%, and recency is ~40%, the combined estimate is roughly 0.3 × 0.05 × 0.40 = 0.6% of the table. With a composite index on those three columns (in order of selectivity), the planner can perform an index range scan and avoid touching the heap entirely—a huge win on a large table. Without the index or with poor column ordering, a full table scan becomes cheaper in the planner's eyes, even though a targeted index would be faster in reality.

## Notes

- **Statistics decay:** `ANALYZE` tables regularly (or enable auto-analyze) so the planner's estimates stay accurate. Stale stats lead to wrong plan choices.
- **Selectivity ordering matters:** In a composite index, put the most selective predicates first so the planner can narrow the search space quickly.
- **Join order and cardinality:** The CBO uses estimated row counts to decide join order; if it thinks one table will produce 100 rows and the other 10 million, it'll put the smaller one first to minimize comparisons.
- **EXPLAIN and EXPLAIN ANALYZE:** Always run `EXPLAIN` to see the planner's cost estimates and actual row counts; the difference reveals where your mental model diverges from reality.
- **Cost model tuning:** Systems expose parameters like `seq_page_cost` and `random_page_cost` (PostgreSQL) to tune whether sequential or index scans look cheaper; rarely needed but useful for edge cases.
