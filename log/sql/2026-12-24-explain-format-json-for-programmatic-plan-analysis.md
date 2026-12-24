---
date: 2026-12-24
phase: sql
topic: EXPLAIN FORMAT JSON for programmatic plan analysis
---

# EXPLAIN FORMAT JSON for programmatic plan analysis

*SQL for analytics and engineering*

## Concept

`EXPLAIN FORMAT JSON` outputs a query execution plan as structured JSON rather than human-readable text, enabling programmatic analysis and comparison of plan metrics. This is critical when you need to extract specific costs, row estimates, or node details for automated performance validation or when reasoning about complex multi-join plans under time pressure.

Without JSON format, plan analysis depends on manual parsing of text output—error-prone and slow. JSON format lets you read `actual_rows`, `actual_time`, `startup_cost`, `total_cost`, and filter conditions directly from structured fields. This matters most when diagnosing why a query suddenly became slow: you can diff two JSON plans side-by-side, spot index changes, or verify that a filter pushed into a subquery actually happened.

The format is dialect-specific (PostgreSQL, MySQL, some others support it). In an interview, knowing this tool signals you can reason about *why* a plan is good or bad, not just whether it uses an index.

## Practice

**Problem:** You have a query joining job_postings_fact to itself (self-join to find similar postings). It's running slowly. Write an EXPLAIN command to extract the actual rows processed at each node so you can identify where the planner's estimate went wrong.

```sql
EXPLAIN (FORMAT JSON, ANALYZE, BUFFERS)
SELECT a.job_id, b.job_id, a.salary_year_avg
FROM job_postings_fact a
INNER JOIN job_postings_fact b
  ON a.job_title_short = b.job_title_short
  AND a.job_id < b.job_id
WHERE a.salary_year_avg > 100000
  AND b.job_work_from_home = TRUE
LIMIT 100;
```

The JSON output includes `actual_rows` and `planned_rows` at each step. If `actual_rows >> planned_rows` on the join, the planner underestimated and may have picked a poor join strategy.

## Notes

- **Cost units are relative, not absolute:** `startup_cost` and `total_cost` are planner estimates in arbitrary units; focus on proportions and whether `actual_time` beats the estimate.
- **ANALYZE runs the query:** Always use `ANALYZE` with `FORMAT JSON` in development/testing, never production under load. It actually executes the query to capture real metrics.
- **BUFFERS flag reveals I/O:** Add `BUFFERS` to see shared_blks_hit vs. shared_blks_read; high reads on a filtered table suggests missing index.
- **Planner estimates fail on:** correlated subqueries, non-uniform distributions, multi-condition joins without histograms. JSON exposes the gap between planned and actual.
- **Adjacent skills:** learn to read node types (Seq Scan, Index Scan, Hash Join, Nested Loop); practice spotting when a subquery should be materialized or when a CTE fence helps the planner.
