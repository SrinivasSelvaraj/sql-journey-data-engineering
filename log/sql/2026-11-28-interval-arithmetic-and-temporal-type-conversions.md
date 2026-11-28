---
date: 2026-11-28
phase: sql
topic: Interval arithmetic and temporal type conversions
---

# Interval arithmetic and temporal type conversions

*SQL for analytics and engineering*

## Concept

Interval arithmetic and temporal type conversions are operations that manipulate dates, timestamps, and time spans to answer questions like "what happened in the last 30 days?" or "how long between event A and event B?" Without precision here, queries silently produce wrong results: a `DATE` compared to a `TIMESTAMP` may truncate or behave unexpectedly across time zones; adding days to a date in one database dialect differs from another; and interval calculations can overflow or lose precision. The core challenge is that SQL systems treat temporal types strictly—implicit conversions sometimes work but are unreliable—and interval arithmetic has dialect-specific syntax (`INTERVAL '1 day'` in PostgreSQL vs. `INTERVAL '1' DAY` in MySQL, or `DATEADD(day, 1, date_col)` in T-SQL).

Mastery here means writing queries that are both correct and performant: using the right temporal function for indexing (avoid wrapping indexed columns in functions), casting explicitly to avoid ambiguity, and understanding how intervals interact with time zones and daylight saving time. In analytics, this often surfaces when joining fact tables on date ranges or computing cohort windows. In engineering, it's critical for data pipelines that must handle late-arriving data or backfill logic.

## Practice

**Problem:** From `job_postings_fact`, find the count of remote jobs posted in the last 30 days (relative to the latest job posting date in the table), grouped by `job_title_short`. Return job titles with more than 5 postings, sorted by count descending.

```sql
WITH latest_date AS (
  SELECT MAX(job_posted_date) AS max_date
  FROM job_postings_fact
),
recent_postings AS (
  SELECT
    job_title_short,
    COUNT(*) AS posting_count
  FROM job_postings_fact
  WHERE job_work_from_home = TRUE
    AND job_posted_date >= (SELECT max_date FROM latest_date) - INTERVAL '30 days'
  GROUP BY job_title_short
)
SELECT
  job_title_short,
  posting_count
FROM recent_postings
WHERE posting_count > 5
ORDER BY posting_count DESC;
```

**Key points:** The CTE isolates the reference date for reproducibility. The interval `- INTERVAL '30 days'` subtracts 30 days from a DATE type, keeping the result as DATE. The WHERE clause filters on the indexed `job_posted_date` column directly (no function wrapping), enabling index usage. The >= operator ensures inclusive boundaries.

## Notes

- **Dialect differences are unavoidable:** PostgreSQL uses `INTERVAL 'N days'`, MySQL uses `INTERVAL N DAY`, T-SQL uses `DATEADD(day, N, col)`. Memorize your target system or check docs during interviews.
- **Type matching matters:** Comparing `DATE` to `TIMESTAMP` can cause implicit casting that shifts results near midnight; explicitly cast both sides to the same type (`CAST(col AS DATE)`) to be safe.
- **Index-friendly filtering:** Always filter on the raw temporal column without wrapping it in a function (e.g., `date_col >= threshold`, not `YEAR(date_col) = 2024`), or the query planner may skip the index.
- **Interval vs. datediff:** Intervals are relative durations; `DATEDIFF` returns an integer count of units. Use `DATEDIFF(day, start, end)` to measure gaps, and intervals to shift a point in time.
- **Time zones and UTC:** In production, store timestamps in UTC and only convert to local time zones at the presentation layer; mixing time zones in WHERE clauses causes subtle bugs and slow queries.
