---
date: 2027-01-01
phase: modelling
topic: Helper tables: calendar, range, number generation
---

# Helper tables: calendar, range, number generation

*Data modelling and warehousing*

## Concept

Helper tables are static or semi-static dimension tables that enable clean, reusable joins and eliminate the need for repeated calculations in queries. The three most common types are **calendar tables** (every date in a range with attributes like day-of-week, quarter, fiscal period), **range tables** (sequences of numbers or date ranges), and **number generators** (small tables of integers 0–1000+ used to pivot or unnest). They matter because they shift logic from ad-hoc queries into the schema itself—a team member can join `job_postings_fact` to a calendar table to get "month posted" without knowing how to extract it, and they won't miscompute leap years or fiscal calendars. Without them, queries scatter date logic, fiscal logic, and sequential operations across the codebase, leading to inconsistency and duplication.

## Practice

**Problem:** You need to report the number of job postings by week, but your team must not write their own week-start logic. They should join and group—nothing more.

```sql
-- Helper: calendar table (pre-built, loaded once)
CREATE TABLE dim_calendar (
  date_id DATE PRIMARY KEY,
  date_year INT,
  date_quarter INT,
  date_month INT,
  date_week INT,
  week_start_date DATE,
  day_of_week INT,
  is_weekend BOOLEAN
);

-- Query: join and aggregate
SELECT 
  dc.week_start_date,
  COUNT(DISTINCT jpf.job_id) AS job_count
FROM job_postings_fact jpf
INNER JOIN dim_calendar dc 
  ON jpf.job_posted_date = dc.date_id
GROUP BY dc.week_start_date
ORDER BY dc.week_start_date DESC;
```

## Notes

- **Loading helpers once:** Calendar and number tables are built once (often in dbt or a SQL script) and rarely change. Version them; don't regenerate mid-project.
- **Avoid over-normalizing:** A 50-column calendar is slower to join than a 10-column one. Include only attributes your team actually queries.
- **Range tables enable unpivoting:** A small `range(id INT)` table (1–12 or 1–365) lets you cross-join to generate rows; combine with date arithmetic to fill gaps in sparse data.
- **Fiscal calendars live here:** If your business uses a fiscal year different from the calendar year, encode it in `dim_calendar`, not in queries. Same for holidays, blackout dates.
- **Related: slowly changing dimensions (SCD):** Helper tables are usually Type 0 (immutable), but calendar corrections (e.g., "this day was reclassified as a holiday") can require SCD Type 2 (versioning with effective dates).
