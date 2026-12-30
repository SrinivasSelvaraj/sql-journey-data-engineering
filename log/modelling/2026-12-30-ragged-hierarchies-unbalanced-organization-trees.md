---
date: 2026-12-30
phase: modelling
topic: Ragged hierarchies: unbalanced organization trees
---

# Ragged hierarchies: unbalanced organization trees

*Data modelling and warehousing*

## Concept

A ragged hierarchy is an organizational tree where different branches have different depths—some paths from root to leaf are longer than others. Classic examples: reporting structures where some managers oversee individual contributors while others manage only other managers, or geographic hierarchies where countries have regions but some regions skip the district level entirely.

Ragged hierarchies matter because they break level-based schemas. If you assume every employee has a manager, and that manager has a director, and that director has a VP, you'll create NULL values or force artificial padding. This pollutes your fact table with incomplete context and makes aggregation queries messy—you can't simply GROUP BY level_3 when level_3 doesn't exist for half your rows.

Without proper modeling, you lose the ability to roll up consistently. You can't answer "how many people report directly to each manager" or "what's the average salary by reporting depth" without messy self-joins and conditional logic. The cure is a bridge table (or adjacency list with recursive CTEs) that respects parent–child relationships instead of assuming fixed levels.

## Practice

**Problem:** You need to understand job posting locations hierarchically (country → region → city), but many job postings list only country and city with no region, while others include all three. A normalized level-based dimension fails. How do you query average salary by location at any depth without knowing which level exists?

```sql
-- Bridge table respecting ragged structure
CREATE TABLE location_hierarchy (
  location_key INT,
  parent_location_key INT,  -- NULL if root
  location_name VARCHAR(100),
  location_level VARCHAR(20),  -- 'country', 'region', 'city'
  location_depth INT  -- 1 = root, 2 = child of root, etc.
);

-- Query average salary by location, any level
WITH location_tree AS (
  SELECT location_key, parent_location_key, location_name, location_depth, 1 AS levels_down
  FROM location_hierarchy
  WHERE location_key = ? -- Start at any node
  UNION ALL
  SELECT lh.location_key, lh.parent_location_key, lh.location_name, lh.location_depth, lt.levels_down + 1
  FROM location_hierarchy lh
  INNER JOIN location_tree lt ON lh.parent_location_key = lt.location_key
)
SELECT 
  lt.location_name,
  lt.location_level,
  AVG(jpf.salary_year_avg) AS avg_salary,
  COUNT(*) AS job_count
FROM location_tree lt
LEFT JOIN job_postings_fact jpf ON jpf.job_location = lt.location_name
GROUP BY lt.location_key, lt.location_name, lt.location_level
ORDER BY lt.location_depth;
```

## Notes

- **Avoid all-purpose "level" columns**: Don't create `location_level_1`, `location_level_2`, `location_level_3` columns in your fact table. Use a bridge table instead; it scales to any depth and self-documents structure.
- **Recursive CTEs are your friend**: Most warehouses (Snowflake, BigQuery, Redshift with RA3) support `WITH RECURSIVE`. Use them to traverse ragged paths without hardcoding depth assumptions.
- **Connect to slowly changing dimensions (SCD)**: Organizational hierarchies change over time. Store `effective_date` and `end_date` in your bridge table so you can replay history accurately.
- **Watch for circular references**: If you load a bridge table, add a data quality check that rejects cycles (manager reports to their own report). A recursive query with a depth limit helps catch this.
- **Alternative: materialized paths**: For reporting performance, store the full ancestor path as a string (e.g., `'USA|California|San Francisco'`) in the fact table. Trades storage for query speed; useful for dashboards queried millions of times daily.
