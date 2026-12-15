---
date: 2026-12-15
phase: cloud
topic: Cold function invocation: startup time charge consideration
---

# Cold function invocation: startup time charge consideration

*Cloud platforms and storage*

## Concept

Cold function invocation occurs when a serverless function (Lambda, Cloud Functions, etc.) starts from a completely idle state, requiring the runtime environment to be initialized before executing user code. This initialization—downloading dependencies, loading runtime, allocating memory—adds 100ms to several seconds of latency depending on the platform, language, and package size. It matters most when you're querying data frequently in short bursts or running cost-sensitive batch jobs on a tight SLA; a 2-second cold start on a function that runs for 100ms makes your query 20x slower than it should be. Without accounting for this, you'll misattribute slow queries to bad SQL or insufficient parallelism when the real bottleneck is infrastructure warm-up.

Cold starts become a hidden cost multiplier in data pipelines. Every time you invoke a new function instance—whether by scaling up, deploying new code, or letting idle time trigger recycling—you pay for startup time at full compute cost (CPU + memory reservation), yet nothing meaningful happens until the function actually runs your code. For analytical workloads querying job_postings_fact, this means a morning spike that scales to 10 parallel function instances might waste 15–20 seconds of aggregate cold-start overhead before queries begin executing.

## Practice

**Problem:** Your data team runs a daily dashboard refresh that filters job postings by location and calculates average salary. The query executes in 400ms on a warm function, but SLAs show 90th percentile latency at 2.8s. You suspect inefficient SQL, but warming tests show the function itself adds 2.4s startup overhead.

```sql
-- The SQL is fine; the problem is infrastructure
-- Solution: Pre-warm the function with a scheduled dummy invocation 
-- 2 minutes before the dashboard refresh, or use provisioned concurrency

-- Your actual query (unchanged):
SELECT 
  job_location,
  COUNT(*) as posting_count,
  ROUND(AVG(salary_year_avg), 0) as avg_salary
FROM job_postings_fact
WHERE job_posted_date >= CURRENT_DATE - INTERVAL 90 DAY
  AND job_work_from_home = FALSE
GROUP BY job_location
ORDER BY avg_salary DESC;

-- Mitigation in infrastructure layer (pseudo-code):
-- 1. Enable provisioned concurrency on function (pre-pays for N warm instances)
-- 2. Schedule EventBridge rule to invoke function every 5 min (keep-alive)
-- 3. Use connection pooling inside function to avoid database cold starts too
```

## Notes

- **Conflating SQL slowness with infrastructure slowness** is the most common trap; always profile function duration separately from query duration in your logs.
- **Provisioned concurrency is expensive but worthwhile** for predictable, recurring queries; you pay upfront per instance-hour to eliminate cold starts entirely on that capacity tier.
- **Language choice matters dramatically**: Java/C# cold starts (3–5s) dwarf Python/Node (0.5–1.5s); pick runtime based on latency budget, not just developer preference.
- **Database connection pooling is a secondary cold-start problem** often overlooked—your function warms in 500ms but then hangs 2s waiting for a new database connection; use connection pooling libraries or managed connection pools (RDS Proxy, Cloud SQL Proxy).
- **Revisit this when:** scaling from 1–2 concurrent queries to 20+, moving from scheduled batch jobs to on-demand APIs, or switching to a more expensive serverless platform where you need to justify per-millisecond costs.
