---
date: 2026-12-15
phase: cloud
topic: Memory tiering: paying for provisioned capacity
---

# Memory tiering: paying for provisioned capacity

*Cloud platforms and storage*

## Concept

Memory tiering separates compute and storage into distinct cost buckets: you pay for provisioned query compute (e.g., Redshift nodes, Snowflake credits, BigQuery slots) *regardless* of whether you use it, and separately for data stored and scanned. When you provision 2 nodes expecting high concurrency but queries run sequentially at 10% utilization, you're burning money on idle capacity. Conversely, underprovisioning causes queued queries and timeouts, making the system appear "slow" when it's actually starved.

What breaks without understanding this: you blame query performance on bad SQL when the real problem is insufficient provisioned capacity, or you over-provision to mask inefficient queries. You also miss the cost driver—a single full-table scan on a 500 GB table might scan more data than your entire monthly storage bill, but it only shows up in compute credits spent. The key insight is that "slow" and "expensive" are often the same problem: excessive data scanned due to poor partitioning, missing statistics, or missing indexes.

## Practice

**Problem:** You notice job postings queries are "slow" and suspect poor indexing. After 100 queries, your Snowflake bill jumped 40% with no additional data loaded. The query below runs every 15 minutes to find recent high-paying remote jobs, but runs in 25 seconds instead of your expected 2 seconds.

```sql
-- Current slow query: full table scan every 15 minutes
SELECT job_id, job_title_short, salary_year_avg, job_posted_date
FROM job_postings_fact
WHERE job_work_from_home = TRUE
  AND salary_year_avg > 150000
ORDER BY job_posted_date DESC
LIMIT 1000;

-- Solution: cluster and partition the table
ALTER TABLE job_postings_fact CLUSTER BY job_posted_date, job_work_from_home;

-- Or partition (if supported): reduces scanned bytes dramatically
CREATE TABLE job_postings_fact_partitioned
PARTITION BY DATE(job_posted_date)
CLUSTER BY job_work_from_home
AS SELECT * FROM job_postings_fact;

-- Now the same query prunes partitions and scanned bytes drop 90%
SELECT job_id, job_title_short, salary_year_avg, job_posted_date
FROM job_postings_fact_partitioned
WHERE job_posted_date >= CURRENT_DATE - 30
  AND job_work_from_home = TRUE
  AND salary_year_avg > 150000
ORDER BY job_posted_date DESC
LIMIT 1000;
```

## Notes

- **Bytes scanned ≠ bytes stored:** A 10 GB table scanned 50 times/day costs more than storing a 500 GB table that's queried once/month. Always check query execution plans for "total bytes scanned," not table size.
- **Provisioned capacity is sunk cost:** Whether you use 1% or 100% of your Redshift cluster, you pay the same hourly rate; this incentivizes consolidation and long-running jobs, but punishes small frequent queries.
- **Statistics and partitioning are free speedups:** Most query slowness under provisioned capacity is poor pruning; cluster keys, partition elimination, and updated table statistics often cut scanning by 80–95% with zero capacity increase.
- **Monitor credit burn per query:** Use query history logs (Snowflake `QUERY_HISTORY`, Redshift `SVL_QUERY_SUMMARY`) to find which queries consume the most credits, then optimize those first—not random "slow" ones.
- **Adjacent: data warehouse architecture (denormalization, star schema), query optimization (pushdown, predicate elimination), and BI tool caching strategies** all compound memory tiering effects.
