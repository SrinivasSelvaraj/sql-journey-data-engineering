---
date: 2026-12-09
phase: pipelines
topic: Caching strategies: invalidation and TTL
---

# Caching strategies: invalidation and TTL

*Pipelines and orchestration*

## Concept

Caching strategies determine *how long* cached data remains valid and *what triggers* its removal. Two approaches dominate: **Time-To-Live (TTL)** sets an absolute expiration window (e.g., refresh every 24 hours), while **invalidation** reactively purges cache when upstream data changes. In data pipelines, choosing between them shapes reliability and freshness tradeoffs—TTL is predictable but risks stale results during critical refreshes, while invalidation is precise but requires upstream signals you may not have.

Without deliberate caching strategy, pipelines either recompute expensive aggregations on every run (wasting resources) or serve stale insights to stakeholders (breaking trust). The danger sharpens in orchestration: a job that depends on cached state needs to know *when that cache expires* to avoid cascading failures. Misconfigured TTL leaves you discovering staleness in production; missing invalidation logic means your pipeline doesn't react when a critical upstream table updates.

## Practice

**Problem:** You maintain a nightly dashboard of salary trends aggregated from `job_postings_fact`. The aggregation is expensive (joins, window functions), but job postings update sporadically throughout the day. You cache results with a 24-hour TTL, but stakeholders complain the dashboard shows outdated salaries when new high-paying roles post mid-day. Design a hybrid: keep the cheap 24-hour refresh, but invalidate early if a large salary spike arrives.

```sql
-- Invalidation trigger: detect outlier salary postings
CREATE TABLE job_postings_cache (
  cache_key STRING,
  aggregated_salary_p50 DECIMAL(10, 2),
  aggregated_salary_p95 DECIMAL(10, 2),
  cache_timestamp TIMESTAMP,
  cache_ttl_hours INT DEFAULT 24
);

-- Check if new postings exceed recent p95 by >20%
WITH recent_cache AS (
  SELECT aggregated_salary_p95
  FROM job_postings_cache
  WHERE cache_key = 'salary_trend_all'
    AND cache_timestamp > CURRENT_TIMESTAMP - INTERVAL '24 HOUR'
  ORDER BY cache_timestamp DESC
  LIMIT 1
),
new_outliers AS (
  SELECT COUNT(*) as spike_count, MAX(salary_year_avg) as max_new_salary
  FROM job_postings_fact
  WHERE job_posted_date >= CURRENT_DATE
    AND salary_year_avg > (SELECT aggregated_salary_p95 * 1.2 FROM recent_cache)
)
-- Invalidation signal: if spike detected, return -1 (expire immediately)
SELECT 
  CASE 
    WHEN spike_count > 0 THEN -1
    ELSE 24
  END as effective_ttl_hours
FROM new_outliers;
```

## Notes

- **TTL-only risk**: A 24-hour cache that hasn't updated at hour 25 serves week-old salaries. Always pair TTL with a "must-refresh" check on pipeline start.
- **Invalidation overhead**: Detecting stale cache requires querying upstream tables (checksums, max timestamps, row counts). This adds latency; use sampling or thresholds to avoid making invalidation itself a bottleneck.
- **Orchestration coupling**: If Job A depends on Job B's cache, explicitly model the dependency. When B invalidates, A should rerun or fail loudly rather than silently using expired data.
- **Watch out for clock skew**: TTL calculations across distributed systems drift; use UTC, centralized timestamps, and always log cache age in pipeline output for debugging.
- **Adjacent patterns**: Related to idempotency (retries shouldn't corrupt cache), data contracts (downstream needs to know cache freshness SLA), and observability (emit cache-hit/miss metrics to detect staleness feedback loops).
