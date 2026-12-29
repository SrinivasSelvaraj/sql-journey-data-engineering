---
date: 2026-12-29
phase: modelling
topic: Outrigger tables: deep hierarchies without nesting
---

# Outrigger tables: deep hierarchies without nesting

*Data modelling and warehousing*

## Concept

An outrigger table is a normalized dimension that hangs off a conformed dimension rather than the fact table, letting you represent hierarchical relationships without nesting or JSON. Instead of flattening all attributes into one wide dimension, you create a separate table for a level of that hierarchy and join through the parent dimension.

This matters when your dimensions have deep, stable hierarchies—locations with regions and countries, job titles with categories and families, dates with fiscal quarters and years. Flattening everything into one table wastes storage, makes updates expensive (you repeat "North America" thousands of times), and forces analysts to remember which columns belong together. Outriggers let you query a single level—just countries—without loading job location details.

Without outriggers, you either denormalize and waste space, or you nest arrays/objects in a columnar store and force every query to unnest before filtering. Both slow adoption: users either get a 500-column table they don't understand, or they ask you "how do I filter by region?"

## Practice

**Problem:** Your `job_postings_fact` table has `job_location` as a text field (e.g., "San Francisco, CA, United States"). Analysts want to filter by country and region independently, and you're tired of parsing strings or maintaining regex patterns.

**Solution:** Create an outrigger hierarchy. Store the location key in the fact table, and hang dimensions off each other.

```sql
-- Outrigger approach: fact references location, location references region, region references country
CREATE TABLE job_postings_fact (
  job_id INT PRIMARY KEY,
  job_title_short VARCHAR,
  salary_year_avg DECIMAL,
  job_work_from_home BOOLEAN,
  job_posted_date DATE,
  location_key INT,  -- foreign key
  FOREIGN KEY (location_key) REFERENCES dim_location(location_key)
);

CREATE TABLE dim_location (
  location_key INT PRIMARY KEY,
  location_name VARCHAR,
  region_key INT,
  FOREIGN KEY (region_key) REFERENCES dim_region(region_key)
);

CREATE TABLE dim_region (
  region_key INT PRIMARY KEY,
  region_name VARCHAR,
  country_key INT,
  FOREIGN KEY (country_key) REFERENCES dim_country(country_key)
);

CREATE TABLE dim_country (
  country_key INT PRIMARY KEY,
  country_name VARCHAR
);

-- Clean query: filter by country without loading all locations
SELECT f.job_id, f.job_title_short, f.salary_year_avg
FROM job_postings_fact f
JOIN dim_location l ON f.location_key = l.location_key
JOIN dim_region r ON l.region_key = r.region_key
JOIN dim_country c ON r.country_key = c.country_key
WHERE c.country_name = 'United States'
  AND r.region_name = 'California';
```

## Notes

- **Don't over-normalize early.** Create outriggers only if the hierarchy is genuinely reused across multiple fact tables or if the leaf-level dimension is very large. For a single fact table with 100 unique locations, one flat dimension is simpler.
- **Outriggers vs. junk dimensions.** Junk dimensions collapse low-cardinality flags (like `job_work_from_home`) into a single surrogate key; outriggers organize *hierarchical* relationships. They solve different problems.
- **Watch join depth.** Four tables (fact → location → region → country) requires three joins. If analysts frequently query at the country level, consider a denormalized `dim_location` with country columns *and* a separate `dim_country` for reference—hybrid approach.
- **Conformed dimensions matter here.** If multiple fact tables (job postings, company offices, university campuses) all reference location, they *must* all use the same `dim_location` and `dim_country` keys, or your outriggers fragment.
- **Revisit:** Snowflake schemas push this further; star schemas keep dimensions flat. Know when each fits your query patterns and storage engine.
