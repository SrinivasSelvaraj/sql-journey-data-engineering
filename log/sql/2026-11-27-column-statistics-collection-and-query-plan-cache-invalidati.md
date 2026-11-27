---
date: 2026-11-27
phase: sql
topic: Column statistics collection and query plan cache invalidation
---

# Column statistics collection and query plan cache invalidation

*SQL for analytics and engineering*

## Concept

Column statistics are metadata the query optimizer uses to estimate row counts, selectivity, and cost—guiding join order, index choice, and parallelization decisions. The optimizer relies on histograms, cardinality, and NULL counts to decide whether a full table scan or index lookup is cheaper. Without fresh statistics, the planner makes guesses; it might choose a nested-loop join when a hash join would be 100× faster, or scan a 1 billion-row table when an index would return 10 rows.

Query plan cache invalidation occurs when statistics become stale or the schema changes—the cached plan based on old assumptions suddenly performs poorly on new data distributions. This is especially painful in analytics where data volumes grow over time: a plan optimized for 1 million rows fails catastrophically at 100 million rows because the selectivity estimates are off by orders of magnitude.

Modern systems (PostgreSQL, Snowflake, BigQuery) auto-collect stats, but manual collection becomes critical after bulk loads, significant data shifts, or in engineered systems where you control the refresh cycle. Invalidation happens implicitly in some systems (PostgreSQL invalidates on schema change) or requires explicit cache clearing in others (SQL Server `sp_recompile`, Oracle `dbms_stats.flush_database_monitoring_info`).

## Practice

**Problem:** You inherit a slow report querying `job_postings_fact`. The query filters by `job_work_from_home = TRUE` and groups by `job_title_short`. It was fast six months ago but now times out. The table grew from 50k to 2M rows; the percentage of remote jobs dropped from 60% to 5%. The optimizer still plans as if 60% are remote, causing a poor join strategy downstream.

```sql
-- Collect fresh statistics on the table
ANALYZE job_postings_fact;

-- PostgreSQL: explicitly collect stats with higher sample rate
ANALYZE job_postings_fact (job_work_from_home, job_title_short);

-- Or in systems like Snowflake (compute stats explicitly):
-- ALTER TABLE job_postings_fact REFRESH METADATA;

-- Then verify the plan changed:
EXPLAIN (ANALYZE, BUFFERS)
SELECT job_title_short, COUNT(*) as remote_job_count
FROM job_postings_fact
WHERE job_work_from_home = TRUE
GROUP BY job_title_short
ORDER BY remote_job_count DESC
LIMIT 10;

-- Clear plan cache if needed (varies by system):
-- PostgreSQL: DISCARD PLANS;
-- SQL Server: DBCC FREEPROCCACHE;
-- Oracle: ALTER SYSTEM FLUSH SHARED_POOL;
```

## Notes

- **Stale stats cause cascading failures:** a poor estimate at one join feeds wrong cardinality downstream, compounding bad decisions across the entire plan tree.
- **Volume growth is the common trigger:** analytics tables that grow 10–100× benefit from re-analysis; set up scheduled `ANALYZE` jobs after major ETL runs or on a cadence (daily/weekly).
- **Histogram skew matters most:** if `job_work_from_home` has highly skewed distribution (5% vs 60%), the optimizer *must* know the current ratio or it will misestimate selective filters badly.
- **Plan cache != query result cache:** clearing the plan cache does not affect cached query results; you may need to also invalidate application or materialized view caches if the plan change affects freshness assumptions.
- **Adjacent topics:** query plan hints (forcing index or join type when stats mislead), execution plan analysis tools (`EXPLAIN`), and cost model tuning (how the optimizer weights CPU vs I/O vs memory).
