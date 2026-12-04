---
date: 2026-12-04
phase: modelling
topic: Outrigger tables: handling complex hierarchies efficiently
---

# Outrigger tables: handling complex hierarchies efficiently

*Data modelling and warehousing*

## Concept

An outrigger table is a normalized dimension that branches off a conformed dimension to handle multi-level hierarchies without flattening or repeating data. Instead of storing location hierarchy (country → state → city → zip) as denormalized columns in a fact table, you create a separate location dimension and reference it; if location itself has hierarchy, you create an outrigger to hold the country and state keys without duplicating them for every city.

Outriggers matter when dimensions have natural hierarchies and you need to aggregate or filter at multiple levels without redundancy. Without them, you either denormalize (wasting storage and creating maintenance headaches when "Texas" spelling changes), or you force analysts to join five tables every time they want sales by country. They're especially critical in slowly-changing dimensions where the hierarchy itself changes—a city moving to a different state, or a sales region being reorganized.

What breaks without it: queries become verbose, storage balloons with repeated hierarchical values, and dimension maintenance becomes fragile. Analysts also lose the ability to drill from aggregate to detail without reimplicitly knowing the normalization structure.

## Practice

**Problem:** Your `job_postings_fact` table stores full location strings like "San Francisco, California, United States" in `job_location`. You need analysts to filter by country, state, or city independently, aggregate salary by state, and handle the case where location names change or are recoded without touching the fact table.

```sql
-- Create outrigger hierarchy
CREATE TABLE dim_location (
    location_key INT PRIMARY KEY,
    city VARCHAR,
    city_key INT,
    state_key INT,
    country_key INT
);

CREATE TABLE dim_city (
    city_key INT PRIMARY KEY,
    city_name VARCHAR,
    state_key INT  -- references dim_state
);

CREATE TABLE dim_state (
    state_key INT PRIMARY KEY,
    state_name VARCHAR,
    state_code CHAR(2),
    country_key INT  -- references dim_country
);

CREATE TABLE dim_country (
    country_key INT PRIMARY KEY,
    country_name VARCHAR
);

-- Refactored fact table
ALTER TABLE job_postings_fact
  DROP COLUMN job_location,
  ADD COLUMN location_key INT REFERENCES dim_location(location_key);

-- Query: average salary by state, no hierarchy logic in WHERE clause
SELECT 
    s.state_name,
    AVG(j.salary_year_avg) AS avg_salary
FROM job_postings_fact j
JOIN dim_location l ON j.location_key = l.location_key
JOIN dim_city c ON l.city_key = c.city_key
JOIN dim_state s ON c.state_key = s.state_key
GROUP BY s.state_name
ORDER BY avg_salary DESC;
```

## Notes

- **Mistake: Over-nesting outriggers.** A location → city → state → country hierarchy is fine; a location → city → district → subdistrict → neighborhood → zone outrigger chain becomes unmaintainable. Keep depth to 3–4 levels; beyond that, reconsider the domain model.

- **Slowly changing dimensions (SCD Type 2).** When a state boundary changes or a city is reclassified, outriggers let you version the hierarchy without rewriting fact history. Add `effective_date` and `end_date` to dim_state; the fact table's location_key remains stable.

- **Bridges vs. outriggers.** An outrigger is a 1-to-1 or simple 1-to-many branching dimension. A bridge table handles true many-to-many (e.g., a job can have multiple required skills). Don't confuse them; outriggers are simpler joins, bridges require GROUP BY to avoid fact inflation.

- **Conformed dimensions.** Reuse dim_country and dim_state across other fact tables (candidates, company HQ, etc.). This is where outriggers shine—one golden hierarchy, queried consistently everywhere.

- **Revisit: grain and foreign key design.** An outrigger's benefit depends on correctly identifying fact table grain. If your fact is "job posting," ensure location_key maps to exactly one (city, state, country) tuple; if grain drifts, the outrigger hierarchy becomes ambiguous.
