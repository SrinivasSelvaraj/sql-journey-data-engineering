---
date: 2026-12-24
phase: sql
topic: Query result caching: within-session vs cross-session invalidation
---

# Query result caching: within-session vs cross-session invalidation

*SQL for analytics and engineering*

## Concept

Query result caching stores computed results in memory to avoid re-executing identical queries. **Within-session caching** keeps results only for the current connection/transaction lifetime—useful when the same query runs multiple times in one script or dashboard load, but invalidates when the session ends. **Cross-session caching** persists results across different user connections, requiring explicit invalidation logic when underlying tables change, and is riskier because stale data may serve many users simultaneously.

The distinction matters most in analytics because queries often run repeatedly (dashboard refreshes, reporting jobs, exploratory analysis loops). Without session-scoped invalidation, you risk returning stale salary aggregates or outdated job counts. Without cross-session awareness, you either over-cache (wasting memory on results never reused) or under-cache (defeating the purpose for high-traffic queries). The invalidation strategy—whether tied to table mutations, explicit TTL, or manual refresh—determines whether cached results stay correct.

## Practice

**Problem:** You're building an analytics query that runs in a Jupyter notebook. Users run a query to find the average salary for remote jobs by title, then filter, transform, and re-query the same underlying aggregation multiple times in the same session. The underlying `job_postings_fact` table is immutable during the session but refreshes nightly. Write a query that benefits from within-session caching and explain why cross-session caching would be risky here.

```sql
-- Within-session approach: compute aggregation once, reuse in session
WITH remote_salary_summary AS (
  SELECT 
    job_title_short,
    COUNT(*) as job_count,
    AVG(salary_year_avg) as avg_salary,
    PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY salary_year_avg) as median_salary
  FROM job_postings_fact
  WHERE job_work_from_home = TRUE
    AND salary_year_avg IS NOT NULL
  GROUP BY job_title_short
)
SELECT *
FROM remote_salary_summary
WHERE avg_salary > 100000
ORDER BY avg_salary DESC;

-- If this query is re-run in the same session by the user (filtering on 
-- different thresholds, joining to other tables), the cache eliminates 
-- re-aggregation. Cross-session caching would be risky because the 
-- job_postings_fact refreshes nightly—a user on day 1 and day 2 
-- would see identical cached results despite new job postings.
```

## Notes

- **Cache invalidation timing:** Within-session works because session duration is known and short; cross-session requires monitoring `job_postings_fact.job_posted_date` or a metadata `last_refresh` timestamp to know when to drop the cache.
- **Common mistake:** Caching aggregations across sessions without tracking whether the source table changed; this silently returns stale salary statistics and breaks analytics trust.
- **Related topics:** Query plan optimization (caching is a last resort after fixing joins/indexes), materialized views (formalized cross-session caching), and cache invalidation patterns (TTL vs. event-driven).
- **Interview angle:** Expect follow-ups on *how* to detect staleness (triggers? audit tables? application logic?) and trade-offs between consistency and performance.
- **Revisit:** Test within-session caching in your SQL engine (many support `CREATE TEMP TABLE` or `WITH` clause reuse); for cross-session, prototype with a simple `last_computed_at` column in a metadata table.
