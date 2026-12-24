---
date: 2026-12-24
phase: sql
topic: Materialized views: refresh strategies and staleness trade-offs
---

# Materialized views: refresh strategies and staleness trade-offs

*SQL for analytics and engineering*

## Concept

A materialized view is a database object that stores the **result set of a query physically on disk**, unlike a standard view which recomputes on every access. This matters because analytics queries often join large fact and dimension tables, aggregate millions of rows, or perform expensive transformations—operations that become prohibitively slow when repeated hundreds of times daily. The trade-off is **staleness**: a materialized view contains only data as fresh as its last refresh. Without a refresh strategy, users query stale data and may make decisions on outdated information; without understanding staleness tolerance, teams over-refresh (wasting compute) or under-refresh (losing trust in the system).

The key decision point is determining **when and how often to refresh**. Full refreshes rebuild the entire view from scratch—safe but expensive for large datasets. Incremental refreshes only process new or changed rows since the last refresh—fast but require careful logic to handle late-arriving data, deletions, and slowly-changing dimensions. The refresh strategy must balance query performance (the reason for materializing) against freshness requirements and infrastructure cost.

Without materialized views, expensive aggregations become bottlenecks; without a principled refresh strategy, they become liabilities—either starving resources or serving misleading data.

## Practice

**Problem:** You manage a job postings analytics platform. Business stakeholders want a dashboard showing average salary by job title and work-from-home status, updated hourly. The base `job_postings_fact` table has 50 million rows and grows by ~100k rows daily. Direct queries on aggregation take 45 seconds; the dashboard refreshes every 10 minutes and needs results in <2 seconds.

Create a materialized view with an hourly full refresh strategy that supports the dashboard query pattern efficiently.

```sql
-- Create the materialized view
CREATE MATERIALIZED VIEW salary_by_title_wfh_mv AS
SELECT
    job_title_short,
    job_work_from_home,
    COUNT(*) AS posting_count,
    AVG(salary_year_avg) AS avg_salary,
    MIN(salary_year_avg) AS min_salary,
    MAX(salary_year_avg) AS max_salary,
    MAX(job_posted_date) AS latest_posting_date
FROM job_postings_fact
WHERE salary_year_avg IS NOT NULL
GROUP BY job_title_short, job_work_from_home;

-- Index to support dashboard queries by title
CREATE INDEX idx_salary_mv_title ON salary_by_title_wfh_mv(job_title_short);

-- Refresh strategy: hourly full refresh via scheduled job
-- (Pseudo-code; exact syntax varies by database: Postgres, Snowflake, BigQuery, etc.)
-- In Postgres: REFRESH MATERIALIZED VIEW CONCURRENTLY salary_by_title_wfh_mv;
-- In Snowflake: ALTER MATERIALIZED VIEW salary_by_title_wfh_mv REFRESH;

-- Dashboard query now executes in <100ms
SELECT
    job_title_short,
    job_work_from_home,
    posting_count,
    avg_salary
FROM salary_by_title_wfh_mv
WHERE job_title_short = 'Data Engineer'
ORDER BY avg_salary DESC;
```

## Notes

- **Staleness tolerance is a business decision, not a technical one.** Confirm with stakeholders: is 1-hour staleness acceptable? The answer determines refresh frequency and cost. Hourly may be right for dashboards; near-real-time ETL may need micro-batch or streaming.

- **Full vs. incremental refresh trade-off:** Full refreshes are simpler and correct but costly on massive datasets; incremental requires tracking change data (CDC), handling late-arriving facts, and managing surrogate key logic—use incremental only when full refresh time exceeds your SLA.

- **Concurrency matters.** In Postgres, `REFRESH MATERIALIZED VIEW CONCURRENTLY` locks reads during refresh; standard refresh blocks all access. Plan refresh windows carefully or use read replicas.

- **Measure what matters.** Track view staleness (time since last refresh), refresh duration, and query latency separately. A 10-minute refresh that takes 2 minutes gives you an 8-minute staleness window; if users query at minute 9, they see 9-minute-old data.

- **Adjacent concepts to revisit:** incremental materialization patterns (CDC, change tables), slowly-changing dimensions (SCD Type 2 for dimension tables), query plan analysis to confirm the materialized view is actually being used, and cost optimization (consider partitioned or tiered views for different freshness tiers).
