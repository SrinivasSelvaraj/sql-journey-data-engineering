---
date: 2026-12-15
phase: cloud
topic: Load balancer costs: distribution across endpoints
---

# Load balancer costs: distribution across endpoints

*Cloud platforms and storage*

## Concept

Load balancers distribute incoming traffic across multiple backend endpoints (database replicas, API servers, compute nodes). Each request routed through a load balancer incurs a per-request or per-GB charge, plus potential data transfer costs between regions. When traffic concentrates on a single endpoint—due to uneven hashing, sticky sessions, or geography-based routing—you pay for load balancer overhead without gaining horizontal scalability benefits. The endpoint becomes a bottleneck while you're billed for underutilized capacity elsewhere.

Uneven distribution breaks auto-scaling efficiency: your system may scale additional endpoints that remain idle while the primary endpoint throttles. It also masks query performance issues; a slow query looks like a load balancer misconfiguration rather than a schema problem. In data warehouse contexts, skewed data distribution across shards causes some nodes to scan vastly more rows than others, forcing the entire query to wait on the slowest shard.

Understanding where your requests land—and paying attention to request counts per endpoint—is essential for cost accountability. Cloud bills often hide this detail; you see total load balancer charges without visibility into whether traffic is evenly spread.

## Practice

**Problem:** Your analytics team runs a nightly job querying `job_postings_fact` filtered by `job_location`. Traffic from this job concentrates on the US-East database replica while your US-West replica remains underutilized. You're paying load balancer charges for traffic you're not distributing.

```sql
-- Problem query: filters by job_location, likely hashed to single shard
SELECT job_id, job_title_short, salary_year_avg
FROM job_postings_fact
WHERE job_location = 'New York, NY'
  AND job_posted_date >= CURRENT_DATE - INTERVAL '30 days';

-- Solution: distribute by job_id hash to spread load evenly across replicas
SELECT job_id, job_title_short, salary_year_avg
FROM job_postings_fact
WHERE job_location = 'New York, NY'
  AND job_posted_date >= CURRENT_DATE - INTERVAL '30 days'
  AND job_id % 2 = 0  -- forces hash distribution, or use load balancer hints
ORDER BY job_id;

-- Better: add a computed partition key if schema allows
ALTER TABLE job_postings_fact ADD COLUMN shard_key AS (job_id % replica_count);
CREATE INDEX idx_shard_key ON job_postings_fact(shard_key, job_location);
```

## Notes

- **Sticky sessions hurt distribution:** if your load balancer pins a user/session to one endpoint for connection pooling, single-user bulk jobs concentrate traffic. Use connection pooling at the application layer instead.
- **Sampling and monitoring:** instrument your application to log which endpoint served each query. Compare request counts per replica weekly; >20% skew warrants investigation.
- **Geography-based routing is deceptive:** routing by region (e.g., US-East queries to US-East replica) seems logical but can hide imbalanced workloads; a single large query in one region pays full load balancer overhead.
- **Data skew ≠ load balancer skew:** even with perfect distribution, if 80% of rows live in one shard due to partitioning strategy, you still pay for scanning idle replicas. This is a schema design problem, not load balancing.
- **Cost appears in unexpected line items:** load balancer charges, data transfer between availability zones, and cross-region replication costs are often separate line items on cloud bills. Connect them to query patterns monthly.
