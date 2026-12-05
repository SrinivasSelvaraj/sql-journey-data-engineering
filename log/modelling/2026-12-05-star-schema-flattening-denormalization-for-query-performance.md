---
date: 2026-12-05
phase: modelling
topic: Star schema flattening: denormalization for query performance
---

# Star schema flattening: denormalization for query performance

*Data modelling and warehousing*

## Concept

Star schema flattening means copying (denormalizing) descriptive attributes from dimension tables directly into fact tables or creating wide, pre-joined views. Instead of querying fact + 3–4 dimension joins every time, analysts fetch denormalized rows with all context already attached. This trades storage and update complexity for query speed and usability—especially critical when your user base includes non-engineers writing ad-hoc SQL.

The pain without it: each analytical query requires 5+ joins to get a complete picture. Joins slow down execution, multiply the chance of logic errors (wrong join conditions, unintended Cartesian products), and demand that every analyst understand your dimensional model deeply. When people need to ask "where do I find job location?" or "how is location coded?"—your schema failed its design goal.

Flattening works best for slowly-changing dimensions (location, job title) where updates are rare. It breaks down when dimensions change frequently or when you have massive fan-out (one fact row potentially matching thousands of dimension rows), because denormalized copies become stale or bloat storage. The sweet spot: flatten for usability, but only denormalize what analysts actually query together.

## Practice

**Problem:** Analysts want to run a quick report: "Show me average salary by job location and remote status, filtered to recent postings." Without denormalization, they'd need to join job_postings_fact to location_dim and work_arrangement_dim. With current schema, location is baked in but work_from_home is a Boolean—ambiguous. Is TRUE remote, or is NULL unknown?

**Solution:** Flatten by adding explicit dimension keys and denormalizing the most-queried attributes.

```sql
-- Denormalized view: all context in one place
CREATE OR REPLACE VIEW job_postings_denormalized AS
SELECT
  f.job_id,
  f.job_title_short,
  f.salary_year_avg,
  CASE WHEN f.job_work_from_home = TRUE THEN 'Remote'
       WHEN f.job_work_from_home = FALSE THEN 'On-site'
       ELSE 'Hybrid' END AS work_arrangement,
  f.job_posted_date,
  f.job_location,
  EXTRACT(YEAR FROM f.job_posted_date) AS posted_year,
  CASE WHEN f.salary_year_avg > 150000 THEN 'Senior'
       WHEN f.salary_year_avg > 80000 THEN 'Mid'
       ELSE 'Junior' END AS salary_band
FROM job_postings_fact f;

-- Now analysts write simple, join-free queries
SELECT
  work_arrangement,
  job_location,
  ROUND(AVG(salary_year_avg)) AS avg_salary,
  COUNT(*) AS job_count
FROM job_postings_denormalized
WHERE posted_year = 2024
GROUP BY work_arrangement, job_location
ORDER BY avg_salary DESC;
```

## Notes

- **Denormalization ≠ deletion:** keep the normalized fact table; flattening is typically a view or materialized table layer on top.
- **SCD strategy matters:** decide upfront—Slowly Changing Dimension Type 1 (overwrite old values) is safest for flattening; Type 2 (keep history) complicates denormalization because you can't simply copy old dimension values without tracking effective dates.
- **Watch for fan-out:** if one fact row can match multiple dimension rows, denormalizing multiplies your rows or forces aggregation before joining—defeats the purpose.
- **Document the view, not the base table:** analysts should read and query denormalized views; keep base tables as an internal contract. Use descriptive names (e.g., `job_postings_for_analytics` not `job_postings_flat`) to signal intent.
- **Revisit: materialized views, incremental refreshes, and slowly-changing dimensions**—these determine how often you rebuild flattened data and whether the cost stays acceptable.
