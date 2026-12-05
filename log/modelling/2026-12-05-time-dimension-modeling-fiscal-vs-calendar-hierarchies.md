---
date: 2026-12-05
phase: modelling
topic: Time dimension modeling: fiscal vs calendar hierarchies
---

# Time dimension modeling: fiscal vs calendar hierarchies

*Data modelling and warehousing*

## Concept

Time dimension modeling splits into two independent hierarchies: **calendar** (Jan–Dec, Mon–Sun) and **fiscal** (Apr–Mar, Q1–Q4 of your financial year). Most analysts instinctively think calendar; most finance teams need fiscal. Without explicit separation, you get either corrupted period-over-period comparisons or a single time dimension that cannot answer both "sales by calendar month" and "revenue by fiscal quarter" cleanly.

The key difference: a date belongs to *one* calendar month but may span two fiscal periods if your fiscal year doesn't align to January 1st. A single `month` column forces you to pick a side, breaking one use case. The solution is a dedicated `dim_time` table with both hierarchies, keyed by date, allowing fact tables to join once and pivot either way.

This matters most when budgeting and actual reporting use different calendars, or when reporting must roll up across multiple fiscal year-ends (e.g., global companies with regional fiscal calendars). Without it, stakeholders ask "why doesn't Q2 FY2024 add up?" and you spend hours reconciling logic instead of data.

## Practice

**Problem:** You need to report average salary by both calendar quarter and fiscal quarter (fiscal year runs Apr–Mar). The job_postings_fact table has `job_posted_date`. Finance and product teams disagree on whether April postings belong to "Q1 FY2024" or "Q4 FY2023."

```sql
-- Create a time dimension with both hierarchies
CREATE TABLE dim_time AS
SELECT 
  CAST(calendar_date AS DATE) AS date_key,
  EXTRACT(YEAR FROM calendar_date) AS calendar_year,
  EXTRACT(QUARTER FROM calendar_date) AS calendar_quarter,
  EXTRACT(MONTH FROM calendar_date) AS calendar_month,
  CASE 
    WHEN EXTRACT(MONTH FROM calendar_date) >= 4 
    THEN EXTRACT(YEAR FROM calendar_date) + 1 
    ELSE EXTRACT(YEAR FROM calendar_date) 
  END AS fiscal_year,
  CASE 
    WHEN EXTRACT(MONTH FROM calendar_date) >= 4 
    THEN CEILING((EXTRACT(MONTH FROM calendar_date) - 3) / 3.0)
    ELSE CEILING((EXTRACT(MONTH FROM calendar_date) + 9) / 3.0)
  END AS fiscal_quarter
FROM (
  SELECT GENERATE_DATE('2023-01-01', '2025-12-31', INTERVAL 1 DAY) AS calendar_date
);

-- Query: average salary by calendar quarter
SELECT dt.calendar_year, dt.calendar_quarter, AVG(jp.salary_year_avg) AS avg_salary
FROM job_postings_fact jp
JOIN dim_time dt ON jp.job_posted_date = dt.date_key
GROUP BY dt.calendar_year, dt.calendar_quarter;

-- Query: average salary by fiscal quarter (same join, different columns)
SELECT dt.fiscal_year, dt.fiscal_quarter, AVG(jp.salary_year_avg) AS avg_salary
FROM job_postings_fact jp
JOIN dim_time dt ON jp.job_posted_date = dt.date_key
GROUP BY dt.fiscal_year, dt.fiscal_quarter;
```

## Notes

- **Mistake:** Storing fiscal period as a computed column in the fact table. This duplicates logic, breaks when fiscal calendars change, and forces you to recalculate history. Keep all time logic in `dim_time`.
- **Mistake:** Assuming `EXTRACT(QUARTER)` works for fiscal quarters. It doesn't; you must offset months manually or use a lookup table.
- **Connection:** Ties directly to slowly-changing dimensions (SCD Type 2) if fiscal calendars ever change mid-year or by region; versioning `dim_time` lets you track which definition applied to which posting date.
- **Revisit:** Consider how public holidays, fiscal week starts (e.g., 4-4-5 retail calendar), and regional variations fit; large organizations often need a *hierarchy* of time dimensions, not one.
- **Tool tip:** Pre-generate `dim_time` for 10+ years; it's small (~4 KB/year), eliminates runtime date math in queries, and makes performance stable and auditable.
