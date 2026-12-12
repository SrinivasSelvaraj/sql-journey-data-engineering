---
date: 2026-12-12
phase: cloud
topic: CDN usage: accelerating data delivery geography
---

# CDN usage: accelerating data delivery geography

*Cloud platforms and storage*

## Concept

A Content Delivery Network (CDN) caches and serves data from edge locations geographically closer to end users, reducing latency and bandwidth costs. Without a CDN, every request travels to your origin server—if your database is in `us-east-1` and a user queries from Tokyo, that round-trip is 150–200ms of latency alone. CDNs matter most when you serve repeated, cacheable content (dashboards, reports, API responses) to globally distributed users, or when you're pulling large static datasets frequently.

The cost impact is real: data transfer out of your cloud region typically costs $0.02–0.12 per GB, but a CDN often costs $0.085 per GB while dramatically cutting origin bandwidth and improving perceived query speed. Without a CDN, slow queries often aren't slow because the query is bad—they're slow because data traveled 10,000 km to reach the user.

## Practice

**Problem:** Your analytics team in Singapore runs hourly reports querying `job_postings_fact` from an S3 bucket in `us-west-2`. Each report pulls 500 MB of aggregated data. Queries take 3 seconds. After running 50 times per day, you're paying for 25 GB of cross-region transfer daily. How do you reduce latency and cost?

```sql
-- Original: query from us-west-2, user in Singapore
SELECT 
  job_work_from_home,
  COUNT(*) as job_count,
  AVG(salary_year_avg) as avg_salary
FROM job_postings_fact
WHERE job_posted_date >= CURRENT_DATE - INTERVAL '7 days'
GROUP BY job_work_from_home;

-- Solution: Configure CloudFront CDN distribution pointing to S3 bucket
-- Set cache control headers on query results (300 seconds TTL):
-- Cache-Control: max-age=300, public
-- After first query, 49 subsequent queries hit Singapore edge cache (50ms instead of 3s)
-- Daily cost: 25 GB × $0.085/GB (CDN) + 500 MB × $0.02/GB (origin) ≈ $2.13
-- vs. 25 GB × $0.12/GB (direct transfer) = $3.00/day, plus 50× latency improvement
```

## Notes

- **Cache invalidation risk**: CDN TTL must balance freshness against cost. Job posting data changes hourly—set `max-age=300` (5 min), not 24h, or stale salary data breaks decisions.
- **Queryable vs. static**: CDNs cache HTTP responses, not queries. Serve pre-aggregated reports or Parquet files, not raw tables. If your query changes shape per request, CDN helps less.
- **Cold start penalty**: First query still hits origin (3s). Only subsequent identical requests benefit (50ms). Dashboard users benefit more than ad-hoc explorers.
- **Adjacent: regional read replicas** — An alternative is replicating the entire database to `ap-southeast-1`, which guarantees data locality but costs 2–3× more than CDN for read-heavy workloads.
- **Revisit: query cost breakdown** — Always profile whether latency is network (fix with CDN/replicas) or compute (fix by pushing filters, partitioning, or caching at application layer). A slow query from 1km away is still slow.
