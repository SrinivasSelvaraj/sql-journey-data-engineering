---
date: 2026-12-14
phase: cloud
topic: Egress charges: avoiding expensive data movement
---

# Egress charges: avoiding expensive data movement

*Cloud platforms and storage*

## Concept

Egress charges are fees cloud providers impose when data leaves their infrastructure—typically charged per GB transferred out of the region, to the internet, or between regions. Unlike ingress (free or cheap), egress costs accumulate silently and can dwarf compute expenses. A single unoptimized ETL job exporting 500 GB monthly can cost $20–50/month in egress alone; at scale, this easily becomes thousands.

The trap is invisible: a query runs "fast" in terms of execution time but pulls massive result sets across region boundaries or downloads raw data unnecessarily. Without awareness, teams optimize for query speed while hemorrhaging money on data movement. This matters most when joining tables across regions, exporting raw data instead of aggregates, or replicating entire datasets for a simple report.

## Practice

**Problem:** You need a daily report of average salaries by job title for remote positions, but the job_postings_fact table (2 TB uncompressed) lives in us-east-1 and your BI tool runs in eu-west-1. A naive SELECT * and export would move terabytes monthly.

```sql
-- ❌ Expensive: exports all columns, all rows across regions
SELECT * FROM job_postings_fact 
WHERE job_work_from_home = true;

-- ✅ Optimized: aggregate and filter before movement
SELECT 
  job_title_short,
  ROUND(AVG(salary_year_avg), 2) as avg_salary,
  COUNT(*) as job_count
FROM job_postings_fact 
WHERE job_work_from_home = true
  AND job_posted_date >= CURRENT_DATE - INTERVAL 1 DAY
GROUP BY job_title_short
ORDER BY avg_salary DESC;
```

The optimized version reduces data movement by ~99%: instead of exporting billions of rows with all columns, only the aggregated result set (typically <1 MB) crosses regions.

## Notes

- **Materialized views and staging tables** in the source region reduce repeated egress; compute once, query locally many times.
- **Partitioning and clustering** enable predicate pushdown—only relevant data moves; pair with WHERE clauses that filter early.
- **Compression and columnar formats** (Parquet, ORC) shrink egress volume; important for exports but query engines should compress automatically.
- **Cross-region replication is deceptive**: syncing a replica for "redundancy" doubles egress costs; evaluate if read-heavy workloads justify it.
- **Related concepts**: data locality, query cost analysis tools (BigQuery BI Engine, Redshift Advisor), and the distinction between *compute* cost and *storage* cost—egress is often forgotten in cost audits.
