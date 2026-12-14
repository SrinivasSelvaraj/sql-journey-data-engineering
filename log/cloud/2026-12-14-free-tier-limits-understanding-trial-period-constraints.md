---
date: 2026-12-14
phase: cloud
topic: Free tier limits: understanding trial period constraints
---

# Free tier limits: understanding trial period constraints

*Cloud platforms and storage*

## Concept

Free tier limits impose hard constraints on cloud platform resources—storage capacity, query volume, compute time, or data transfer—designed to prevent runaway costs during trials. These limits are often invisible until exceeded, causing queries to fail silently, return partial results, or incur unexpected charges. Understanding them is critical because a slow query is often not slow logic; it's throttling, quota exhaustion, or hitting a concurrent request ceiling.

The most common free tier constraints are: storage (e.g., 5 GB in BigQuery sandbox), monthly query volume (e.g., 1 million API calls), concurrent slots (e.g., 100 queries at once), or data scanned per month (e.g., 1 TB in Snowflake trial). When you breach these, behavior depends on the platform—some queue requests, others reject them outright, and some silently sample or aggregate your data, poisoning analysis without warning.

Knowing your limits is defensive engineering. Before profiling a "slow" query, verify: Am I within quota? Have I hit concurrent limits? Is my account throttled? This separates real performance problems from infrastructure constraints and prevents wasted debugging effort.

## Practice

**Problem:** You're querying `job_postings_fact` to build a dashboard showing average salary by location. After 15 minutes, the query returns incomplete results (only 3 locations instead of 50). No error message appears.

**Root cause:** Free tier limit on data scanned (100 GB quota) was exceeded; the platform auto-sampled your table.

**Solution:** Rewrite to scan less data by filtering on date range and aggregating before the full GROUP BY:

```sql
SELECT 
  job_location,
  ROUND(AVG(salary_year_avg), 2) AS avg_salary,
  COUNT(*) AS job_count
FROM job_postings_fact
WHERE job_posted_date >= DATE_SUB(CURRENT_DATE(), INTERVAL 90 DAY)
  AND salary_year_avg IS NOT NULL
  AND job_work_from_home = TRUE
GROUP BY job_location
HAVING COUNT(*) >= 10
ORDER BY avg_salary DESC;
```

This reduces scanned data by ~70% (time-window filter) and excludes nulls before aggregation.

## Notes

- **Quota exhaustion ≠ slow query**: Check your account dashboard first. A "slow" result is often a capped or sampled dataset, not inefficient SQL.
- **Free tier traps**: trials often auto-upgrade to paid after day 30 or first limit breach; read the fine print on data retention, renewal, and billing triggers.
- **Concurrent slots vs. storage**: a query can be fast but *queue* behind others if you're sharing free-tier compute; request pooling differs by platform (BigQuery slots vs. Snowflake warehouse).
- **Cost attribution**: connect free tier limits to cost tracking—each scanned GB, API call, or transferred TB may map to a hidden micro-cost post-trial.
- **Related**: row-level security filters, table partitioning strategies, and materialised views all interact with quota accounting; some platforms charge quota on scanned raw data, others on filtered result sets.
