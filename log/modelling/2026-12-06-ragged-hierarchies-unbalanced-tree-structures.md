---
date: 2026-12-06
phase: modelling
topic: Ragged hierarchies: unbalanced tree structures
---

# Ragged hierarchies: unbalanced tree structures

*Data modelling and warehousing*

## Concept

A ragged hierarchy is a tree structure where branches don't descend to the same depth. In organizational data, this appears when some employees report to a VP while others report to a Director under that VP—the reporting chain has uneven levels. Without explicit handling, you either flatten prematurely (losing structure), create sparse dimension tables (wasting space), or write brittle queries that assume every path has the same length.

Ragged hierarchies matter most when you're modeling org charts, geographic regions with variable admin subdivisions, or product category trees. They break standard dimensional modeling because a fixed "level 1, level 2, level 3" dimension table assumes balance. A query like "show me sales by region" fails if some regions roll directly to country while others have intermediate province layers—you either double-count or miss data.

The practical solution is to store parent-child relationships explicitly (recursive bridge tables or closure tables) rather than denormalizing levels, then query recursively or materialize ancestor paths. This keeps your fact table clean and lets analysts traverse hierarchies at any depth without asking you how deep the tree goes.

## Practice

**Problem:** Job postings come from different location hierarchies. Some are "City, Country" (e.g., Berlin, Germany), others are "City, State, Country" (e.g., Austin, Texas, USA), and some are just "Country" (remote roles). You need a schema that lets teams query "how many postings are in each country?" without manual hierarchy reconciliation.

```sql
-- Location hierarchy bridge table (closure table)
CREATE TABLE location_hierarchy (
    ancestor_location_id INT,
    descendant_location_id INT,
    depth INT
);

-- Base location dimension
CREATE TABLE dim_location (
    location_id INT PRIMARY KEY,
    location_name VARCHAR(255),
    location_level VARCHAR(50),  -- 'Country', 'State', 'City'
    parent_location_id INT
);

-- Fact table (unchanged)
CREATE TABLE job_postings_fact (
    job_id INT,
    job_title_short VARCHAR(100),
    salary_year_avg DECIMAL(10,2),
    job_work_from_home BOOLEAN,
    job_posted_date DATE,
    location_id INT REFERENCES dim_location(location_id)
);

-- Query: postings by country, works regardless of ragged depth
SELECT 
    ancestor.location_name AS country,
    COUNT(DISTINCT jp.job_id) AS posting_count
FROM job_postings_fact jp
JOIN dim_location curr ON jp.location_id = curr.location_id
JOIN location_hierarchy lh ON curr.location_id = lh.descendant_location_id
JOIN dim_location ancestor ON lh.ancestor_location_id = ancestor.location_id
WHERE ancestor.location_level = 'Country'
GROUP BY ancestor.location_name
ORDER BY posting_count DESC;
```

## Notes

- **Mistake:** Hardcoding level numbers (level_1, level_2) in your fact or dimension table; forces ETL rewrites when hierarchies deepen.
- **Mistake:** Using STRING_AGG or JSON to store hierarchy paths; looks clever but kills query performance and makes incremental updates a nightmare.
- **Connection:** Ragged hierarchies relate closely to slowly changing dimensions (SCD Type II)—when org structures change, your closure table must track effective dates.
- **Revisit:** Consider materialized ancestor sets (Kuhn's algorithm) if your hierarchy is very deep or query volume is high; closure tables can explode in size with 10+ levels.
- **Adjacent:** This pattern overlaps with graph databases and recursive CTEs; for one-off exploration, `WITH RECURSIVE` is simpler than a closure table, but closure tables win for repeated reporting queries.
