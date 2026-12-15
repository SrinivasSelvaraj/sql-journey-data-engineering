---
date: 2026-12-15
phase: cloud
topic: Throttling charges: exceeding rate limits
---

# Throttling charges: exceeding rate limits

*Cloud platforms and storage*

## Concept

Rate limiting and throttling are mechanisms cloud platforms use to protect infrastructure stability and enforce fair resource allocation. When you exceed the provisioned throughput for a database, storage service, or API, the platform either rejects requests (hard limit) or delays them (soft throttle), incurring charges for retry logic, failed operations, and extended query duration. This matters because a single misconfigured batch job can trigger exponential backoff retries that multiply your API call count by 10–100×, turning a $1 query into a $50 bill and causing cascading timeouts downstream.

Throttling becomes invisible when query patterns fit within reserved capacity, but becomes acute under three conditions: (1) sudden traffic spikes (a popular job posting goes viral), (2) full-table scans on unindexed columns during peak hours, or (3) dozens of concurrent jobs competing for the same provisioned throughput. Without understanding throttling, you'll see slow queries and assume you need a faster machine rather than recognizing you've hit a platform limit and need either to increase reserved capacity, batch requests smarter, or redesign your access pattern.

## Practice

**Problem:** You're running an hourly job that filters 50M job postings by `job_posted_date` and exports results to S3. It works fine off-hours but fails with 429 (Too Many Requests) errors during business hours, multiplying costs by 3×. Diagnose: are you hitting rate limits, and how do you fix it?

```sql
-- Problematic query: unfiltered scan at peak time, no batching
SELECT job_id, job_title_short, salary_year_avg, job_location
FROM job_postings_fact
WHERE job_posted_date >= CURRENT_DATE - INTERVAL 1 DAY
ORDER BY job_posted_date DESC;

-- Solution: batch by partition, add exponential backoff client-side, and spool smaller chunks
WITH date_range AS (
  SELECT CAST(job_posted_date AS DATE) as batch_date
  FROM job_postings_fact
  WHERE job_posted_date >= CURRENT_DATE - INTERVAL 1 DAY
  GROUP BY CAST(job_posted_date AS DATE)
)
SELECT job_id, job_title_short, salary_year_avg, job_location
FROM job_postings_fact
WHERE job_posted_date = (SELECT batch_date FROM date_range LIMIT 1)
ORDER BY job_posted_date DESC
LIMIT 100000;  -- Export in smaller chunks, retry with exponential backoff
```

## Notes

- **Confusing slow queries with throttling:** Always check platform metrics (read units consumed, throttle events) before adding indexes or hardware; a 10-second query limited by throttle won't improve with a bigger machine.
- **Retry storms:** Naive retry logic without exponential backoff (jitter) can amplify throttle charges 10× by hammering the same hot partition repeatedly; use SDK-native retry policies.
- **Reserved capacity vs. on-demand:** Most cloud DBs (DynamoDB, BigQuery slots, Redshift concurrency) charge monthly for reserved throughput; calculate break-even before scaling to handle spikes.
- **Adjacent: connection pooling, batch write windows, and read replica sharding** all mitigate throttling by distributing load; throttling is a symptom of poor request design, not a problem to solve with money alone.
- **Cost visibility:** Enable detailed logging (CloudWatch, BigQuery audit logs) to tag throttle events by job and replay slow traces; flying blind on throttling is how $10k/month bills appear suddenly.
