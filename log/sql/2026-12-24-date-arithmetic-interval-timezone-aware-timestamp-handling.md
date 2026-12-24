---
date: 2026-12-24
phase: sql
topic: Date arithmetic: INTERVAL, timezone-aware timestamp handling
---

# Date arithmetic: INTERVAL, timezone-aware timestamp handling

*SQL for analytics and engineering*

## Concept

**INTERVAL** arithmetic allows you to add or subtract time units (days, months, years, hours, minutes) from timestamps or dates without manual calculation. In SQL, `TIMESTAMP '2024-01-15' + INTERVAL '30 days'` returns a new timestamp 30 days later. This is critical for analytics because business logic often requires relative time windows: "jobs posted in the last 90 days," "contract end dates," or "booking windows." Without INTERVAL, you either hardcode absolute dates (brittle) or write error-prone date calculations in application code.

**Timezone-aware timestamp handling** matters when data spans regions or when precise moment-in-time comparisons are needed. A TIMESTAMP WITH TIME ZONE (or TIMESTAMPTZ) stores both the moment and the offset; `2024-01-15 14:30:00+05:00` and `2024-01-15 09:00:00+00:00` are the same instant. Without explicit timezone handling, timestamps are ambiguous or silently converted, causing off-by-hours bugs in scheduling, billing, or compliance queries. Most cloud data warehouses (Redshift, BigQuery, Snowflake) default to UTC; always convert user-facing timestamps to a consistent zone before aggregating or joining.

Mistakes happen when you mix DATE and TIMESTAMP types, assume timezone conversions are automatic, or use string concatenation instead of INTERVAL. For example, `job_posted_date + 30` works in some systems (PostgreSQL) but fails in others (BigQuery requires explicit INTERVAL); `WHERE posted_at > NOW()` may silently use server time instead of a specific timezone. Precision matters in production: a 1-hour offset compounds across millions of rows.

## Practice

**Problem:** You manage a job board. Find all job postings created in the last 60 days from today, group by month of posting, and show the count. Assume `job_posted_date` is a DATE in UTC, and "today" should be treated as a specific reference point (e.g., 2024-02-15).

```sql
SELECT
  DATE_TRUNC('month', job_posted_date) AS posting_month,
  COUNT(*) AS job_count
FROM job_postings_fact
WHERE job_posted_date >= CURRENT_DATE - INTERVAL '60 days'
  AND job_posted_date < CURRENT_DATE
GROUP BY DATE_TRUNC('month', job_posted_date)
ORDER BY posting_month DESC;
```

**Alternative (if `job_posted_date` is a TIMESTAMP WITH TIME ZONE):**

```sql
SELECT
  DATE_TRUNC('month', job_posted_date AT TIME ZONE 'UTC') AS posting_month,
  COUNT(*) AS job_count
FROM job_postings_fact
WHERE job_posted_date >= NOW() - INTERVAL '60 days'
  AND job_posted_date < NOW()
GROUP BY DATE_TRUNC('month', job_posted_date AT TIME ZONE 'UTC')
ORDER BY posting_month DESC;
```

## Notes

- **INTERVAL syntax varies by dialect:** PostgreSQL/Redshift support `INTERVAL '30 days'`; BigQuery uses `DATE_SUB(CURRENT_DATE(), INTERVAL 30 DAY)` or `CURRENT_DATE() - 30`. Always check your platform's docs before writing.

- **Timezone conversions are not automatic:** `AT TIME ZONE` is explicit and reversible; without it, timestamps may be cast silently, losing information. In production, store all timestamps in UTC and convert only for display.

- **DATE vs. TIMESTAMP tradeoffs:** Use DATE for business logic ("which week?") when time-of-day doesn't matter; use TIMESTAMPTZ when precision matters or events span timezones. Mixing them in WHERE clauses can trigger unexpected type coercion.

- **Watch for open-ended intervals:** `WHERE posted_date >= DATE '2024-01-01'` includes all times on 2024-01-01; use strict `<` for the upper bound to avoid off-by-one errors in cumulative queries.

- **INTERVAL is composable:** `INTERVAL '1 month 15 days 2 hours'` works; use this for complex business windows (e.g., contract renewal 45 days after signup). Revisit date_part(), extract(), and date_trunc() functions for bucketing and filtering on subcomponents (year, quarter, week).
