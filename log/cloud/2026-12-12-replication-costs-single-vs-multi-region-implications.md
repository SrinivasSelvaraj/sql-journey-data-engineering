---
date: 2026-12-12
phase: cloud
topic: Replication costs: single vs multi-region implications
---

# Replication costs: single vs multi-region implications

*Cloud platforms and storage*

## Concept

Data replication across regions increases storage and network costs significantly. A single-region deployment stores one copy of your data; multi-region replication creates copies in geographically distant locations for redundancy and read latency. Each replica incurs storage costs, and *every* write operation must be replicated, creating egress charges (typically $0.02–$0.20 per GB depending on cloud provider and region pair). The cost compounds: 3-region replication can triple your storage bill and add substantial inter-region data transfer charges on top.

This matters most when you have high write volume, large datasets, or strict compliance requirements that force replication. Without it, a single regional outage loses your data, and users in distant regions experience slow queries. However, many teams over-replicate: they enable multi-region for a read-heavy analytical database that rarely changes, paying premium costs for protection they don't need.

Knowing your replication strategy is essential for query performance diagnosis. A slow query might not be algorithmic—it might be network-bound data shuffling between regions, or contention from replication lag in eventually-consistent systems.

## Practice

**Problem:** You notice your nightly ETL job that loads `job_postings_fact` has doubled in runtime and cost. The table is replicated across US-East, US-West, and EU regions. Queries from EU users are fast (local reads), but writes are slow. How do you identify the bottleneck and optimize?

```sql
-- Check replication lag and write amplification
-- (Example for BigQuery with multi-region dataset)
SELECT
  creation_time,
  row_count,
  size_bytes,
  TIMESTAMP_DIFF(CURRENT_TIMESTAMP(), creation_time, MINUTE) AS age_minutes
FROM `project.region-us.job_postings_fact.__TABLES__`
UNION ALL
SELECT
  creation_time,
  row_count,
  size_bytes,
  TIMESTAMP_DIFF(CURRENT_TIMESTAMP(), creation_time, MINUTE) AS age_minutes
FROM `project.region-eu.job_postings_fact.__TABLES__`;

-- Solution: Batch inserts into a single region, then async replicate reads
-- Load to US-East only during ETL window
INSERT INTO `project.region-us.job_postings_fact`
SELECT * FROM staging_table
WHERE job_posted_date = CURRENT_DATE();

-- For EU users, use read-only replica or cross-region query federation
-- (avoid write replication overhead for analytical workloads)
SELECT job_title_short, AVG(salary_year_avg) AS avg_salary
FROM `project.region-us.job_postings_fact`  -- Single-region source
WHERE job_location LIKE '%EU%'
GROUP BY job_title_short;
```

## Notes

- **Mistake:** Enabling multi-region replication by default on all datasets; most analytical tables don't need it. Reserve it for operational/transactional data or compliance-mandated scenarios.
- **Cost trap:** Egress charges between regions often exceed storage costs. A 100 GB daily write replicated 3× can cost $6–$12/day in transfer fees alone; yearly = $2,000–$4,000.
- **Connected topics:** Read replicas vs. write replication (different cost/consistency tradeoffs), eventual consistency vs. strong consistency, cross-region query federation (query remote region without full copy).
- **Replication lag:** Multi-region systems introduce staleness. Check your SLO: does a 5-minute lag break your use case? If not, async replication saves money.
- **Revisit:** Monitor `INFORMATION_SCHEMA.JOBS` and cloud billing reports to quantify egress costs monthly; they're often the hidden killer in multi-region architectures.
