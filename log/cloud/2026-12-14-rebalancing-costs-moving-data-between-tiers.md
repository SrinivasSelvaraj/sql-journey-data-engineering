---
date: 2026-12-14
phase: cloud
topic: Rebalancing costs: moving data between tiers
---

# Rebalancing costs: moving data between tiers

*Cloud platforms and storage*

## Concept

Rebalancing costs occur when data moves between storage tiers (hot/frequent access, cool/infrequent, archive) or when queries trigger unintended data retrieval from expensive tiers. Cloud providers charge for both the data transfer itself and for accessing data stored in cheaper tiers—moving a 100 GB dataset from archive to hot storage can cost $1–5 per GB plus query compute costs. This matters most when your access patterns change: a "cold" dataset that suddenly gets queried daily, or a retention policy that automatically archives old data but your analytics team still runs reports against it. Without understanding rebalancing costs, queries that *should* be cheap (scanning archived partitions) become expensive, and migration operations that seem like cleanup actually incur significant charges.

## Practice

**Problem:** You have 3 years of `job_postings_fact` data. Recent postings (last 90 days) live in hot storage; older data was moved to cool tier to save money. A stakeholder requests a report comparing salary trends across all 3 years. A naive query scans the entire table, triggering retrieval of cool-tier data at $0.01/GB. Your dataset is 500 GB; the query costs $5+ just in data retrieval before compute charges.

```sql
-- ❌ Expensive: pulls cold data unintentionally
SELECT 
  EXTRACT(YEAR FROM job_posted_date) AS year,
  AVG(salary_year_avg) AS avg_salary
FROM job_postings_fact
GROUP BY year;

-- ✅ Cost-aware: query only recent hot data, use pre-aggregated archive summaries
WITH recent AS (
  SELECT 
    EXTRACT(YEAR FROM job_posted_date) AS year,
    AVG(salary_year_avg) AS avg_salary,
    COUNT(*) AS record_count
  FROM job_postings_fact
  WHERE job_posted_date >= CURRENT_DATE - INTERVAL 90 DAY
  GROUP BY year
),
archive_summary AS (
  SELECT year, avg_salary, record_count
  FROM job_postings_archive_yearly_summary  -- pre-computed, lives in cool tier
  WHERE year < EXTRACT(YEAR FROM CURRENT_DATE) - 1
)
SELECT * FROM recent
UNION ALL
SELECT * FROM archive_summary;
```

## Notes

- **Partition pruning is your best friend:** Always filter on date/tier partition keys before aggregating; query engines like BigQuery and Redshift use partition elimination to avoid scanning cold storage entirely.
- **Pre-aggregate for archives:** Compute yearly/monthly summaries and store them separately in cool tier; answering trend questions becomes a metadata lookup, not a full scan.
- **Monitor actual vs. estimated costs:** Cloud bills often surprise because rebalancing costs aren't always visible in query plans; use cost analysis tools (BigQuery BI Engine, Redshift Advisor) to spot expensive data movements.
- **Connects to:** data lifecycle management (retention policies), query optimization (partition pruning), and infrastructure as code (automated archive policies that someone forgets to document).
- **Revisit this when:** you inherit a legacy warehouse, add a new analytics use case, or see unexpected increases in data transfer charges on your bill.
