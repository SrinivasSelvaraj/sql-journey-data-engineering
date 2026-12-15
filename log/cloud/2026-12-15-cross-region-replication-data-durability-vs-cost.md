---
date: 2026-12-15
phase: cloud
topic: Cross-region replication: data durability vs cost
---

# Cross-region replication: data durability vs cost

*Cloud platforms and storage*

## Concept

Cross-region replication copies data across geographically distant cloud regions to protect against regional outages and ensure business continuity. It trades increased storage and network costs for higher durability and availability guarantees. Without it, a single region failure (datacenter fire, network partition, provider incident) means total data loss or prolonged unavailability—acceptable only for non-critical or easily reconstructible data.

The durability benefit compounds with scale: a 11-nines durability SLA in one region becomes insufficient when a region goes down for hours. Replication adds latency to writes (synchronous replication is slower; asynchronous risks data loss) and storage footprint (you pay per GB-month in each region). The cost-durability tradeoff forces a decision: replicate everything, replicate critical tables only, or accept regional failure modes.

Understand your cloud provider's replication model: S3 cross-region replication (CRR) charges for data transfer; BigQuery multi-region datasets charge higher per-query costs; Redshift Spectrum with S3 replication adds network overhead. Slow queries often stem from replication lag or querying the wrong region replica.

## Practice

**Problem:** You have a `job_postings_fact` table in US-East that powers real-time dashboards. A regional outage occurs. Your analytics queries fail, and you lose 6 hours of job posting ingestions. You need to replicate critical data to another region, but storage budgets are tight.

**Solution:** Replicate only recent, high-churn data (last 90 days) to US-West; archive older data with standard replication.

```sql
-- Primary region (US-East): replicate last 90 days to US-West
CREATE TABLE project.us_west_replica.job_postings_fact_recent AS
SELECT 
  job_id,
  job_title_short,
  salary_year_avg,
  job_work_from_home,
  job_posted_date,
  job_location
FROM project.us_east.job_postings_fact
WHERE job_posted_date >= DATE_SUB(CURRENT_DATE(), INTERVAL 90 DAY);

-- Query failover logic: check US-West if US-East is unavailable
SELECT 
  job_title_short,
  AVG(salary_year_avg) AS avg_salary,
  COUNT(*) AS posting_count
FROM 
  CASE 
    WHEN EXISTS (SELECT 1 FROM project.us_east.job_postings_fact LIMIT 1)
    THEN project.us_east.job_postings_fact
    ELSE project.us_west_replica.job_postings_fact_recent
  END
WHERE job_posted_date >= DATE_SUB(CURRENT_DATE(), INTERVAL 7 DAY)
GROUP BY job_title_short
ORDER BY avg_salary DESC;
```

## Notes

- **Async vs Sync trap:** Asynchronous replication is cheaper (no write latency penalty) but risks data loss if the primary fails mid-replication window; sync replication guarantees durability but adds 50–300ms per write.
- **Data transfer costs dominate:** Cross-region replication charges per GB transferred, not per GB stored. High-frequency ingestions into a replicated table multiply your bandwidth bill—consider batching or selective replication of hot data only.
- **RPO vs RTO confusion:** Recovery Point Objective (RPO) = data loss tolerance (e.g., last 1 hour); Recovery Time Objective (RTO) = acceptable downtime. Replication reduces RTO but not RPO unless you use synchronous writes.
- **Replication lag debugging:** Slow queries on replicas often stem from lag—use `SHOW REPLICATION LAG` or region-specific metadata to detect stale reads; always check query execution region in logs.
- **Adjacent topics:** Partitioning + replication (replicate only recent partitions), multi-tenancy (replicate per-tenant subsets), change data capture (CDC) for selective replication, compliance regions (GDPR data residency).
