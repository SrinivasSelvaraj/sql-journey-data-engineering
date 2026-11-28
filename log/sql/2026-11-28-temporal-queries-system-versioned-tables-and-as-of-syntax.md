---
date: 2026-11-28
phase: sql
topic: Temporal queries: system-versioned tables and AS OF syntax
---

# Temporal queries: system-versioned tables and AS OF syntax

*SQL for analytics and engineering*

## Concept

System-versioned tables (also called temporal tables or slowly-changing dimensions) track data changes over time by maintaining version history. In SQL Server, PostgreSQL, and other systems, you can query a table **as it existed at a specific point in time** using the `AS OF` syntax, without needing to manually manage history tables or ETL pipelines. This is critical for analytics because it lets you reconstruct historical state for accurate cohort analysis, churn measurement, or audit trails—a query run today can answer "what was true on January 15th?" without data loss.

Without temporal tables, you either lose historical changes (overwriting old values) or manually maintain shadow tables and join logic, which introduces complexity and bugs. When you need to correlate job postings with salary data as it existed when the posting went live, or measure how many positions changed from remote to on-site, `AS OF` queries become the clean, performant way to capture that logic. The database engine handles version selection internally, eliminating row-level filtering overhead.

However, not all databases support this natively: SQL Server and PostgreSQL 14+ have native temporal table support, but MySQL, SQLite, and older versions require custom versioning. Understanding `AS OF` syntax also trains you to think about data lineage and time-travel queries—skills that transfer to data warehouse modeling (SCD Type 2), CDC pipelines, and audit logging.

## Practice

**Problem:** You have a job_postings_fact table that is system-versioned. You want to find all job postings that existed as of 2024-06-01, and compare their salary_year_avg to what those same jobs show today, to identify positions where compensation increased.

```sql
-- SQL Server or PostgreSQL 14+ with temporal tables enabled
SELECT
    today.job_id,
    today.job_title_short,
    today.job_location,
    historical.salary_year_avg AS salary_on_2024_06_01,
    today.salary_year_avg AS salary_today,
    today.salary_year_avg - historical.salary_year_avg AS salary_increase
FROM
    job_postings_fact FOR SYSTEM_TIME AS OF '2024-06-01' AS historical
INNER JOIN
    job_postings_fact AS today
    ON historical.job_id = today.job_id
WHERE
    today.salary_year_avg > historical.salary_year_avg
ORDER BY
    salary_increase DESC;
```

This joins the June 1st snapshot against the current state, surfacing positions where salaries have risen. The `FOR SYSTEM_TIME AS OF` syntax tells the engine to materialize the historical version; no manual date-range logic needed.

## Notes

- **Temporal table setup overhead**: System-versioned tables require explicit DDL configuration (e.g., `WITH SYSTEM_VERSIONING = ON` in SQL Server, or `system_time_period` in PostgreSQL). Many interview environments won't have this pre-configured; clarify assumptions early.
- **AS OF is point-in-time, not range**: `AS OF '2024-06-01'` gives you state *at* that moment, not between two dates. For ranges, use `BETWEEN` with `SYSTEM_TIME` (e.g., `FOR SYSTEM_TIME BETWEEN '2024-01-01' AND '2024-06-01'`).
- **Performance: no magic, but clean execution plans**: `AS OF` doesn't magic away filtering; the optimizer still scans history tables, but *without* you writing join conditions. Query plans show temporal range predicates pushed down efficiently—watch for index usage on version timestamps.
- **SCD Type 2 sibling**: This is closely related to Slowly Changing Dimensions Type 2 in data warehouses (effective_date, end_date columns). Temporal tables automate what SCD Type 2 handles manually; understand both to appreciate the trade-off between native DB support and ETL flexibility.
- **Common mistake**: forgetting that `AS OF` returns a *read-only snapshot*—you cannot `INSERT/UPDATE` through a temporal query. It's for analysis and joins only; modifications go against the current version.
