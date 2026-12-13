---
date: 2026-12-13
phase: cloud
topic: Shared costs: allocating common infrastructure expenses
---

# Shared costs: allocating common infrastructure expenses

*Cloud platforms and storage*

## Concept

Shared costs arise when multiple teams or queries consume common infrastructure—compute clusters, storage I/O, network egress, or database connections. Without allocation, you cannot answer why a query was slow or expensive: was it your query, or did someone else's workload saturate the resource? In cloud platforms like Snowflake, BigQuery, or Redshift, shared costs hide the true marginal expense of each job.

Allocation matters most when resources are contended. If you have a 10 TB fact table that three teams query regularly, the storage cost is real, but how much belongs to each team? When one team's full table scan blocks another team's index, who pays in latency? Without attribution, slow queries remain mysteries, and runaway costs go unoptimized. The fix is instrumentation: tag jobs with owner, project, or cost center; measure query resource consumption (CPU, I/O, duration); and divide shared costs by usage metrics.

Breaking down allocation reveals hidden inefficiencies: redundant materialized views, unindexed columns queried by everyone, or a single large table that should be partitioned. It shifts accountability from "the system is slow" to "this team's queries scan 2 TB unfiltered every day."

## Practice

**Problem:** You manage a job_postings_fact table (500M rows, 50 GB) queried by three teams: hiring, analytics, and data science. Each team runs daily jobs. Hiring filters by job_location and job_work_from_home; analytics aggregates by job_title_short; data science trains on salary_year_avg. You need to allocate storage and query costs.

```sql
-- Attribution approach: measure query resource consumption per team
WITH query_logs AS (
  SELECT
    query_id,
    user_name,
    CASE 
      WHEN user_name LIKE 'hiring_%' THEN 'Hiring'
      WHEN user_name LIKE 'analytics_%' THEN 'Analytics'
      WHEN user_name LIKE 'datascience_%' THEN 'DataScience'
    END AS team,
    bytes_scanned,
    execution_time_seconds,
    query_text,
    query_timestamp
  FROM query_history
  WHERE query_timestamp >= CURRENT_DATE - INTERVAL '30 days'
    AND table_name = 'job_postings_fact'
)
SELECT
  team,
  COUNT(query_id) AS query_count,
  SUM(bytes_scanned) / POW(10, 9) AS total_gb_scanned,
  SUM(execution_time_seconds) AS total_cpu_seconds,
  ROUND(SUM(bytes_scanned) / SUM(SUM(bytes_scanned)) OVER () * 50, 2) AS allocated_storage_gb,
  ROUND(SUM(execution_time_seconds) / SUM(SUM(execution_time_seconds)) OVER () * 100, 2) AS allocated_compute_cost_usd
FROM query_logs
GROUP BY team
ORDER BY total_gb_scanned DESC;
```

This reveals which team is driving I/O and cost, enabling targeted optimization (e.g., add a job_location index for Hiring, partition by job_posted_date for sequential analytics scans).

## Notes

- **Hidden redundancy trap:** Teams often build separate derivative tables (filtered job_postings for each use case) to avoid shared I/O, multiplying storage costs. Measure total footprint before optimizing allocation.
- **Attribution is not perfection:** Allocating by bytes_scanned is intuitive but imperfect (some queries hit cache, others full-scan). Use multiple signals: CPU time, concurrent slots, peak memory. No single metric is complete.
- **Connects to:** query optimization (why was this query slow?), data partitioning and indexing (reduce bytes scanned), cost governance (set budgets per team), and data lineage (track upstream consumers of shared assets).
- **Common mistake:** Allocating only storage, not compute. Query cost often dominates; a team running full table scans weekly can dwarf storage fees. Always instrument both.
- **Revisit this when:** scaling the warehouse, adding new teams or use cases, or when a query unexpectedly becomes slow (check if a sibling job is running concurrently).
