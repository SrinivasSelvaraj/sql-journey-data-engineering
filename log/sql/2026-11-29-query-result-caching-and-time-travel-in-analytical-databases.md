---
date: 2026-11-29
phase: sql
topic: Query result caching and time-travel in analytical databases
---

# Query result caching and time-travel in analytical databases

*SQL for analytics and engineering*

## Concept

Query result caching stores the output of expensive computations so identical subsequent queries return instantly instead of re-scanning tables. In analytical databases like Snowflake, BigQuery, and Redshift, caching typically operates at the query result level (exact SQL match) or object level (table scans). Time-travel (or temporal querying) lets you query a table as it existed at a specific point in the past—critical when you need to audit state, reproduce historical calculations, or recover from accidental deletes.

Caching matters most when: (1) you have expensive aggregations or joins that run repeatedly in dashboards or reports, (2) data is immutable or changes infrequently, or (3) latency budgets are tight. Without caching, identical queries against large fact tables force redundant I/O and computation; without time-travel, you lose audit trails and reproducibility—especially damaging in regulated industries or when debugging data pipelines.

The two interact: cached results are typically snapshots at a moment in time, so querying historical versions may bypass cache. Understanding both prevents over-relying on cache (which can mask stale logic) and helps you design idempotent, auditable data workflows.

## Practice

**Problem:** You need to find the average salary for remote data engineering jobs posted in the last 30 days. This query will run hourly in a dashboard. Write it to be cache-friendly, then show how you'd verify the result against yesterday's data using time-travel.

```sql
-- Cache-friendly query: normalized, deterministic, no CURRENT_DATE
SELECT 
  ROUND(AVG(salary_year_avg), 2) AS avg_salary,
  COUNT(*) AS job_count,
  '2025-01-15'::DATE AS report_date
FROM job_postings_fact
WHERE job_title_short = 'Data Engineer'
  AND job_work_from_home = TRUE
  AND job_posted_date BETWEEN '2025-01-01' AND '2025-01-15'
GROUP BY report_date;

-- Time-travel: verify same logic against Jan 14 snapshot (Snowflake syntax)
SELECT 
  ROUND(AVG(salary_year_avg), 2) AS avg_salary,
  COUNT(*) AS job_count,
  '2025-01-14'::DATE AS report_date
FROM job_postings_fact AT (DATE => '2025-01-14'::DATE)
WHERE job_title_short = 'Data Engineer'
  AND job_work_from_home = TRUE
  AND job_posted_date BETWEEN '2024-12-31' AND '2025-01-14'
GROUP BY report_date;
```

## Notes

- **Cache busters:** Using `CURRENT_DATE`, `NOW()`, or non-deterministic functions (e.g., `RAND()`) defeats caching because the query text changes on each run. Hard-code date ranges or use stable parameters.
- **Time-travel retention:** Most systems retain 90 days of history by default; older queries require full table scans or archived snapshots. Plan retention policies based on audit and debugging needs.
- **Incremental vs. full refresh:** Caching favors immutable fact tables and slow-changing dimensions. If your source refreshes hourly, cache window shrinks; consider materialized views or incremental loading patterns instead.
- **Query plan reasoning:** A cache hit returns in milliseconds; a miss still costs full execution. Always check `EXPLAIN PLAN` and cluster/partition keys to minimize cache misses when writes add new data.
- **Adjacent topics:** Materialized views (pre-computed cache you control), clustering keys (optimize scan patterns for cache hits), and audit logs (complementary to time-travel for compliance).
