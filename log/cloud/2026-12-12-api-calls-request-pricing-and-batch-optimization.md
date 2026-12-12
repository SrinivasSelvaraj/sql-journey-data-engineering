---
date: 2026-12-12
phase: cloud
topic: API calls: request pricing and batch optimization
---

# API calls: request pricing and batch optimization

*Cloud platforms and storage*

## Concept

Cloud platforms charge for API calls by volume, latency, and data scanned—not just storage. A single unbatched query hitting an API endpoint 1,000 times costs 1,000× more than one batched call returning the same data. This matters because slow dashboards and high bills often stem from repeated small requests rather than query logic. Without batching awareness, you'll pay for redundant round-trips; without understanding request pricing, you can't distinguish between a slow query (inefficient logic) and a slow query (expensive scanning or network overhead).

The difference is stark: retrieving job posting locations via 10,000 individual API calls to a geocoding service costs thousands of dollars and takes hours. The same data fetched once and joined locally costs cents. Rate limits compound the problem—APIs often throttle unbatched clients, forcing retries and exponential backoff, multiplying both time and cost.

## Practice

**Problem:** You need to enrich 50,000 job postings with salary bands (low/medium/high) based on `salary_year_avg`. Currently, your pipeline calls an external salary-classification API once per row. How do you batch this to reduce API calls by 99%?

```sql
-- BEFORE: 50,000 API calls
-- SELECT job_id, salary_year_avg FROM job_postings_fact WHERE salary_year_avg IS NOT NULL
-- Then loop: for each row, call API('classify', salary_year_avg)

-- AFTER: 1 API call + 1 local join
WITH salary_bands AS (
  SELECT 
    CASE 
      WHEN salary_year_avg < 60000 THEN 'low'
      WHEN salary_year_avg < 120000 THEN 'medium'
      ELSE 'high'
    END AS band,
    COUNT(*) AS job_count,
    AVG(salary_year_avg) AS avg_salary
  FROM job_postings_fact
  WHERE salary_year_avg IS NOT NULL
  GROUP BY band
)
SELECT 
  j.job_id,
  j.job_title_short,
  j.salary_year_avg,
  CASE 
    WHEN j.salary_year_avg < 60000 THEN 'low'
    WHEN j.salary_year_avg < 120000 THEN 'medium'
    ELSE 'high'
  END AS salary_band
FROM job_postings_fact j
WHERE j.salary_year_avg IS NOT NULL;
```

## Notes

- **N+1 query antipattern:** Fetching one job, then its location details separately, then its salary history—each in its own API call—is the fastest way to destroy performance and budget. Always denormalize or batch-join first.
- **Request vs. scan pricing confusion:** Some APIs (Snowflake, BigQuery) charge for data scanned, not requests. A single query scanning 10 GB is more expensive than 100 small queries scanning 100 MB each. Know your platform's model.
- **Batch size limits:** APIs often cap batch sizes (e.g., max 1,000 records per call). Calculate optimal batch size: total_rows ÷ platform_batch_limit = minimum_calls_needed.
- **Caching & memoization are orthogonal:** Batching reduces API calls; caching reduces repeat computation. Use both—batch your first call, cache the result for downstream queries.
- **Monitor request latency in logs:** Slow jobs aren't always slow queries. Check CloudWatch/logs for API response times; a 10-second query on a fast API may actually be 2 seconds of SQL + 8 seconds of network overhead.
