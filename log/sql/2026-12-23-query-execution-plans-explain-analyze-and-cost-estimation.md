---
date: 2026-12-23
phase: sql
topic: Query execution plans: EXPLAIN ANALYZE and cost estimation
---

# Query execution plans: EXPLAIN ANALYZE and cost estimation

*SQL for analytics and engineering*

## Concept

EXPLAIN ANALYZE shows *both* the planner's cost estimates and actual runtime statistics, revealing where queries diverge from expectations. The planner estimates rows, CPU, I/O, and execution nodes; ANALYZE runs the query and captures real measurements. This gap between estimate and reality is where most performance problems hide—a node estimated to return 100 rows that actually returns 1M rows signals missing statistics, stale indexes, or cardinality estimation bugs.

Cost is abstract (measured in planner units, not milliseconds) but directional: higher cost usually means more I/O or CPU. The planner chooses between sequential scan, index scan, hash join, nested loop, and sort strategies by picking the lowest-cost path. Without understanding how cost drives those choices, you can't reason about why a query uses a full table scan instead of an index, or why adding a filter doesn't speed things up.

Mastering EXPLAIN ANALYZE is non-negotiable in interviews: you show you can spot the actual bottleneck (not guess), propose fixes (partition pruning, missing index, stale statistics), and verify them. It transforms "this query is slow" into "rows at step X exceeded estimate by 50×; we need a histogram on column Y" or "index on (a, b) reduced the join cost from 50k to 2k."

## Practice

**Problem:** You're asked to optimize a query that finds all remote work-from-home jobs posted in the last 90 days with salary above 150k. It runs in 8 seconds. Write an EXPLAIN ANALYZE output interpreter—then show how to diagnose the slow step.

```sql
EXPLAIN ANALYZE
SELECT job_id, job_title_short, salary_year_avg, job_posted_date
FROM job_postings_fact
WHERE job_work_from_home = true
  AND salary_year_avg > 150000
  AND job_posted_date >= CURRENT_DATE - INTERVAL '90 days'
ORDER BY salary_year_avg DESC;
```

**Diagnosis flow:**
- If the plan shows `Seq Scan on job_postings_fact` with actual rows ≫ estimated rows → statistics are stale; run `ANALYZE job_postings_fact`.
- If `Filter: job_work_from_home = true` shows 95% of rows filtered but happens *after* a join → push the predicate down earlier.
- If `Sort` step dominates runtime (Planning Time: 0.1ms, Execution Time: 7500ms) → add index `CREATE INDEX idx_remote_salary_date ON job_postings_fact(job_work_from_home, salary_year_avg DESC, job_posted_date)` to avoid in-memory sort.

## Notes

- **Never trust the estimate alone:** A planner showing "cost=0.1..10" is worthless if actual execution reads 10GB. Always run ANALYZE, not just EXPLAIN.
- **Pushdown predicates matter:** Filters applied early (in WHERE) are cheaper than filters applied after joins or sorts; EXPLAIN shows this clearly when you see `Filter` nodes higher in the tree than expected.
- **Index selectivity vs. cost trade-off:** A query using an index might have *higher* planner cost than a seq scan if the planner expects to fetch most rows anyway; ANALYZE reveals whether the estimate was wrong or the index genuinely didn't help.
- **Statistics decay:** After bulk inserts/deletes, run `ANALYZE table_name` to refresh row count estimates; without it, plans become progressively worse.
- **Adjacent topics:** Cardinality estimation, index selection (B-tree vs. hash vs. partial), join algorithms (hash join scales better for large mismatches), and partition elimination in time-series tables all show up in EXPLAIN output.
