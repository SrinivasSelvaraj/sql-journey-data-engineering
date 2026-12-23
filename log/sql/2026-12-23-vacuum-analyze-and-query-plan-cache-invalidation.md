---
date: 2026-12-23
phase: sql
topic: VACUUM, ANALYZE, and query plan cache invalidation
---

# VACUUM, ANALYZE, and query plan cache invalidation

*SQL for analytics and engineering*

## Concept

**VACUUM** reclaims disk space and updates the visibility map in PostgreSQL (and similar engines) after bulk deletes or updates. Without it, dead tuples linger, table bloat increases, and sequential scans slow down. It runs automatically via autovacuum but may be triggered manually before heavy analytical workloads to ensure a clean slate.

**ANALYZE** refreshes table statistics (row counts, column distributions, NULL ratios) that the query planner uses to choose execution strategies. Stale statistics cause the optimizer to pick poor plans—full table scans instead of index lookups, nested loop joins instead of hash joins. After bulk inserts or deletes, the planner's assumptions diverge from reality until ANALYZE runs.

**Query plan cache invalidation** happens when statistics change, schema changes occur (column drops, constraint additions), or the query text changes. If a plan is cached and stats become outdated, the engine may execute an inefficient cached plan rather than replan. Manual intervention (ANALYZE, dropping caches, or parameter changes) forces replanning. This matters most in long-running analytical systems where data distributions shift significantly between queries.

## Practice

**Problem:** You load 500K new job postings into `job_postings_fact` via a bulk INSERT. Subsequent queries filtering by `job_work_from_home = TRUE` and `salary_year_avg > 150000` run slowly. The query planner estimates only 10 rows will match, but the actual result set is 50K rows. The join to a downstream table times out.

**Solution:**

```sql
-- After bulk insert, reclaim space and refresh statistics
VACUUM ANALYZE job_postings_fact;

-- (Optional) If the table is very large, use VACUUM FULL to defragment
-- VACUUM FULL job_postings_fact;  -- locks table, use off-hours

-- Verify statistics were updated
SELECT schemaname, tablename, n_live_tup, n_dead_tup, last_vacuum, last_analyze
FROM pg_stat_user_tables
WHERE tablename = 'job_postings_fact';

-- Now re-run your query; planner should replan with accurate stats
SELECT job_id, job_title_short, salary_year_avg
FROM job_postings_fact
WHERE job_work_from_home = TRUE
  AND salary_year_avg > 150000
LIMIT 10;

-- If plan is still wrong, check column-level stats
SELECT attname, n_distinct, correlation
FROM pg_stats
WHERE tablename = 'job_postings_fact'
  AND attname IN ('job_work_from_home', 'salary_year_avg');
```

## Notes

- **Autovacuum lag**: Autovacuum may not trigger immediately after bulk loads. For time-sensitive analytics, manually run `VACUUM ANALYZE` rather than waiting.
- **Index bloat**: VACUUM cleans the heap but not indexes; use `REINDEX` if index bloat is severe or combine with index recreation during maintenance windows.
- **Statistics sampling**: ANALYZE uses a sample (default_statistics_target) to estimate distributions; increase it for critical columns with `ALTER TABLE ... ALTER COLUMN ... SET STATISTICS 1000`.
- **Plan cache in application layers**: ORM frameworks and connection pools often cache prepared statements; invalidating server-side stats doesn't purge client-side plan caches—redeploy or recycle connections.
- **Related topics**: query plan hints (pg_hint_plan), cost model tuning (random_page_cost, cpu_tuple_cost), and EXPLAIN ANALYZE for verification.
