---
date: 2026-12-13
phase: cloud
topic: Data lake vs warehouse: different cost models
---

# Data lake vs warehouse: different cost models

*Cloud platforms and storage*

## Concept

A **data lake** (object storage like S3, GCS, ADLS) charges primarily for **storage volume** and **data scanned per query**, while a **data warehouse** (Redshift, BigQuery, Snowflake) charges for **compute time** and sometimes **storage separately**. This distinction fundamentally changes optimization strategy: lakes penalize wide table scans and uncompressed formats, while warehouses penalize long-running queries regardless of rows touched. Understanding your platform's pricing model is essential—a "fast" query that scans 10 TB of raw Parquet files in a lake costs dramatically more than the same query against a compressed, clustered warehouse table, even if both finish in seconds.

The cost model directly influences **architecture decisions**: data lakes encourage aggressive partitioning and columnar compression (Parquet, ORC) to reduce bytes scanned, while warehouses encourage denormalization and materialized views to reduce compute time. Without this awareness, teams build cost traps—for example, storing JSON blobs in a lake without schema enforcement leads to full-table scans on every query, or running unoptimized transformations on warehouse clusters with auto-scaling enabled burns compute credits silently.

Query slowness in lakes often reflects **I/O latency and volume**, not CPU bottlenecks, so traditional indexing doesn't help. In warehouses, slowness usually stems from **join complexity or missing statistics**, which indexes and query hints address. Conflating the two leads to wasted optimization effort.

## Practice

**Problem:** You query `job_postings_fact` daily to report average salary by job title for the last 30 days. In your data lake, this takes 45 seconds and costs $2.25 per run (scanning 150 GB). In your warehouse, it takes 8 seconds but costs $0.40 per run. The lake is slower *and* more expensive. How do you fix the lake query?

```sql
-- LAKE OPTIMIZATION: Partition by job_posted_date, compress, and project only needed columns
-- Before (full table scan): SELECT job_title_short, AVG(salary_year_avg) FROM job_postings_fact WHERE job_posted_date >= CURRENT_DATE - 30 DAYS GROUP BY job_title_short;

-- After (partition pruning + column projection + compression)
-- 1. Write as Parquet, partitioned by job_posted_date
-- 2. Query only needed columns
SELECT 
  job_title_short, 
  AVG(salary_year_avg) as avg_salary
FROM job_postings_fact
WHERE job_posted_date >= CURRENT_DATE - INTERVAL 30 DAY
GROUP BY job_title_short;

-- Result: Scans only 5 GB (30 days of partitions), ~$0.15, 12 seconds
-- WAREHOUSE: Cluster on job_posted_date, build materialized view for daily aggregates
CREATE MATERIALIZED VIEW daily_salary_by_title AS
SELECT 
  job_posted_date,
  job_title_short, 
  AVG(salary_year_avg) as avg_salary
FROM job_postings_fact
GROUP BY job_posted_date, job_title_short;

-- Query the view: now instant and uses cached compute
```

## Notes

- **Lake cost creep**: Unpartitioned tables and formats like CSV or uncompressed JSON are silent budget killers; always profile bytes scanned, not just query time.
- **Warehouse "free" queries myth**: Queries that run on reserved slots appear free but consume capacity; track slot utilization separately from query cost.
- **Adjacent: data mesh and chargeback models**—if teams don't see costs tied to their queries, they optimize for speed alone and waste shared resources.
- **Revisit after a month**: Run cost audits on slow queries; a query that seemed acceptable at 100 runs/day becomes expensive at 1000 runs/day with new automation.
- **Hybrid trap**: Moving "cold" data to lakes to save warehouse storage often backfires if queries still scan it frequently; measure query volume, not just storage footprint.
