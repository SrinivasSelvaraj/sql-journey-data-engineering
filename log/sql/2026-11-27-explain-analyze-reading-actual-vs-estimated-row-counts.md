---
date: 2026-11-27
phase: sql
topic: EXPLAIN ANALYZE: reading actual vs estimated row counts
---

# EXPLAIN ANALYZE: reading actual vs estimated row counts

*SQL for analytics and engineering*

## Concept

`EXPLAIN ANALYZE` executes a query and returns both the **planner's estimated row counts** (from statistics) and the **actual row counts** that flowed through each operator. When estimates match reality, the optimizer chose a good plan. When they diverge dramatically—especially early in the plan tree—the optimizer made poor decisions about join order, index usage, or aggregation strategy, leading to slow execution.

The gap matters most at plan nodes where cardinality drives method selection: a 10× underestimate might cause the planner to pick a Nested Loop join instead of a Hash Join, or skip a beneficial index entirely. Without `ANALYZE`, you're debugging blind—you see a slow query but don't know if the plan itself is fundamentally wrong or if the data distribution changed since the last statistics update.

Stale or missing statistics are the root cause: if a table has never been analyzed, or histogram buckets don't capture skew, the planner's estimates become fiction. This breaks in production when a filter that *should* eliminate 99% of rows actually eliminates 50%, ballooning memory use and runtime.

## Practice

**Problem:** A query joining `job_postings_fact` with an internal `applications` table is running 10 seconds instead of the expected 100ms. You suspect the planner is making a poor join-order decision.

```sql
EXPLAIN ANALYZE
SELECT 
  j.job_title_short,
  COUNT(*) as application_count,
  AVG(j.salary_year_avg) as avg_salary
FROM job_postings_fact j
INNER JOIN applications a ON j.job_id = a.job_id
WHERE j.job_posted_date >= '2024-01-01'
  AND a.status = 'hired'
GROUP BY j.job_title_short
ORDER BY application_count DESC;
```

Compare the `Rows` (estimated) vs `Actual Rows` at each step. If the Filter on `job_postings_fact` estimates 50,000 rows but actually finds 5,000, the subsequent join plan was optimized for the wrong cardinality. Update statistics (`ANALYZE job_postings_fact;`) and re-run. If the join estimates 500 rows but produces 50,000, the join condition may be filtering less than expected, or statistics on the `applications` table need refreshing.

## Notes

- **Estimation vs. reality gap** is not a bug—it's signal. A 2× error is normal; 100× means statistics are stale or the predicate distribution is pathological. Always check table size first with `SELECT pg_size_pretty(pg_total_relation_size('table_name'));`.
- **Run ANALYZE after bulk loads or ETL**: Statistics are point-in-time snapshots. If you load 10M rows into a 100M-row table, old statistics are misleading. Many teams automate this in their ETL pipeline.
- **Actual Rows = 0 at a node is a plan killer**: If an upstream filter was supposed to pass 100 rows but passes 0, check for logic errors (impossible WHERE clauses, outer join confusion) before blaming the planner.
- **Memory and buffers matter too**: Look at `Buffers: shared hit/read` lines to spot full table scans or index thrashing; high buffer activity often correlates with row-count mismatches.
- **Revisit: index design and join selectivity**: A bad plan + wrong indexes is a double hit. Use `EXPLAIN ANALYZE` output to identify missing indexes (Seq Scans where you'd expect index usage) and confirm selectivity assumptions with actual counts.
