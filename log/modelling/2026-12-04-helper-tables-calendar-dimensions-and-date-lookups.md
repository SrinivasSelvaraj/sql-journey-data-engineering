---
date: 2026-12-04
phase: modelling
topic: Helper tables: calendar dimensions and date lookups
---

# Helper tables: calendar dimensions and date lookups

*Data modelling and warehousing*

## Concept

A calendar dimension (or date lookup table) is a precomputed table that breaks down dates into useful attributes: year, quarter, month, day of week, fiscal period, holiday flags, and business day indicators. Instead of calculating `EXTRACT(MONTH FROM job_posted_date)` in every query, you join to a single source of truth. This matters because it centralizes business logic—if your company redefines fiscal years or adds holiday calendars, you update one table, not fifty queries. Without it, teams either duplicate date logic inconsistently across reports or ask you to build every time-based analysis.

The calendar dimension also solves the "what does this number mean?" problem. A new analyst sees `month_num = 3` in a report and must ask whether it's January or March, whether it includes leap days, or if it respects your fiscal calendar. A proper dimension table with descriptive columns (`month_name`, `is_leap_year`, `fiscal_quarter`, `is_business_day`) makes the schema self-documenting and reduces dependency on tribal knowledge.

Performance and consistency are secondary wins: a small, indexed date table is faster to join than recalculating every time, and everyone's "Q2" means the same thing.

## Practice

**Problem:** You need to report average salary for job postings by month, but only on business days, and you want month names in the output for stakeholder readability. How do you structure this cleanly?

```sql
-- Calendar dimension (pre-built, ideally spanning 10+ years)
CREATE TABLE dim_date (
    date_id INT PRIMARY KEY,
    calendar_date DATE UNIQUE,
    year_num INT,
    month_num INT,
    month_name VARCHAR(20),
    day_of_week_num INT,
    day_of_week_name VARCHAR(10),
    is_business_day BOOLEAN,
    is_holiday BOOLEAN,
    fiscal_quarter INT
);

-- Clean query using the dimension
SELECT 
    d.year_num,
    d.month_num,
    d.month_name,
    COUNT(DISTINCT j.job_id) AS job_count,
    ROUND(AVG(j.salary_year_avg), 2) AS avg_salary
FROM job_postings_fact j
INNER JOIN dim_date d ON j.job_posted_date = d.calendar_date
WHERE d.is_business_day = TRUE
GROUP BY d.year_num, d.month_num, d.month_name
ORDER BY d.year_num, d.month_num;
```

No date arithmetic in the SELECT; the dimension handles it. Month names appear directly in results without CASE statements. A new team member reads this and understands immediately what "business day" means.

## Notes

- **Build it once, wide.** Pre-compute 10–20 years of dates with every possible attribute you might need (day name, week number, is_weekend, fiscal_period, is_holiday). The storage cost is negligible; the query clarity is huge.
- **Holiday flags are business-specific.** One table's holiday calendar differs by region or company policy. Document which holidays are included or make it configurable; don't hardcode.
- **Conforms to Kimball slowly-changing dimensions.** If fiscal calendars change year-to-year, consider SCD Type 2 (versioning by fiscal_year_effective_start_date) so historical reports remain reproducible.
- **Connects to fact table grain.** If job_postings_fact is at daily or hourly grain, your dim_date must match. If you later need minute-level precision, you may need dim_datetime instead.
- **Revisit: slowly changing dimensions (SCD types), conformed dimensions across multiple fact tables, and the role of junk dimensions** for low-cardinality attributes like is_remote BOOLEAN that could also live in a helper table.
