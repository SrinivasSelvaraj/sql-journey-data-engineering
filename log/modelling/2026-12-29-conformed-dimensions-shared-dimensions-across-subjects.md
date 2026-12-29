---
date: 2026-12-29
phase: modelling
topic: Conformed dimensions: shared dimensions across subjects
---

# Conformed dimensions: shared dimensions across subjects

*Data modelling and warehousing*

## Concept

A conformed dimension is a dimension table that is reused consistently across multiple fact tables. It has the same structure, grain, and business logic regardless of which subject it serves. For example, a `dim_date` table used by both sales and job postings ensures everyone calculates "week of year" the same way.

Without conformed dimensions, teams define the same concept differently across schemas. One analyst filters by `job_location` as free text; another uses `location_id` from a lookup. This creates duplicate logic, inconsistent results, and forces people to ask you what a column "really means." Conformed dimensions eliminate this by establishing a single source of truth for shared entities like dates, locations, products, or people.

The payoff is immediate: queries become self-documenting, joins are predictable, and business logic lives in one place. If finance and operations both need location hierarchies (city → region → country), a shared `dim_location` saves maintenance work and prevents bugs from divergent definitions.

## Practice

**Problem:** The `job_postings_fact` table stores `job_location` as free text ("New York, NY") and `job_posted_date` as a DATE column. Two teams query this data: one calculates jobs per city, the other calculates jobs per month. Both are inconsistent because locations are messy strings and date logic isn't standardized.

**Solution:** Create conformed dimensions and join them:

```sql
CREATE TABLE dim_location AS
SELECT 
  location_id,
  location_raw,
  city,
  state,
  country,
  region
FROM (
  SELECT DISTINCT job_location AS location_raw
  FROM job_postings_fact
) raw
CROSS JOIN LATERAL (
  SELECT 
    ROW_NUMBER() OVER (ORDER BY location_raw) as location_id,
    SPLIT_PART(location_raw, ', ', 1) as city,
    SPLIT_PART(location_raw, ', ', 2) as state,
    'USA' as country,
    CASE WHEN state IN ('NY', 'NJ', 'PA') THEN 'Northeast' ELSE 'Other' END as region
);

CREATE TABLE dim_date AS
SELECT 
  date_key,
  calendar_date,
  year,
  month,
  week_of_year,
  day_of_week
FROM GENERATE_SERIES('2020-01-01'::DATE, CURRENT_DATE, INTERVAL '1 day') AS t(calendar_date)
CROSS JOIN LATERAL (
  SELECT 
    TO_CHAR(calendar_date, 'YYYYMMDD')::INT as date_key,
    EXTRACT(YEAR FROM calendar_date)::INT as year,
    EXTRACT(MONTH FROM calendar_date)::INT as month,
    EXTRACT(WEEK FROM calendar_date)::INT as week_of_year,
    TO_CHAR(calendar_date, 'Day') as day_of_week
);

-- Now both teams query the same logic
SELECT d.year, d.month, l.region, COUNT(*) as job_count
FROM job_postings_fact f
JOIN dim_date d ON f.job_posted_date = d.calendar_date
JOIN dim_location l ON f.job_location = l.location_raw
GROUP BY d.year, d.month, l.region;
```

## Notes

- **Mistake:** Creating separate date or location dimensions per subject (e.g., `dim_date_sales` and `dim_date_jobs`). This defeats the purpose; name and structure them generically so they're obviously reusable.
- **Mistake:** Embedding conformed logic in views instead of dimensions. Views are queries; dimensions are tables. If multiple fact tables need the same entity, it must be a physical dimension.
- **Adjacent topic:** Slowly Changing Dimensions (SCD) often apply to conformed dimensions when they track historical changes (e.g., employee department changes). Plan for this when designing keys.
- **Adjacent topic:** Bus matrix—map which dimensions apply to which fact tables. This clarifies which dimensions are truly conformed and which are subject-specific.
- **Revisit:** Grain of the dimension must be coarser than or equal to the grain of every fact table using it. A `dim_customer` at daily grain won't work for hourly transactions; use `dim_date` instead or change the customer dimension's grain.
