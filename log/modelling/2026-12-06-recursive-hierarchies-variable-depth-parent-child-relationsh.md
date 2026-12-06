---
date: 2026-12-06
phase: modelling
topic: Recursive hierarchies: variable-depth parent-child relationships
---

# Recursive hierarchies: variable-depth parent-child relationships

*Data modelling and warehousing*

## Concept

A recursive hierarchy models parent-child relationships where depth is unknown at design time—think organizational charts, product categories, or bill-of-materials structures. Without a dedicated pattern, you either flatten into multiple columns (manager_id, manager_manager_id, ...), which breaks at unknown depths, or query the same table repeatedly, which is slow and fragile.

The solution is a bridge table (also called a closure table or adjacency list with materialized paths). Store every ancestor-descendant pair, not just direct parents. This decouples hierarchy depth from schema design and makes "find all reports under this manager" or "get all parent categories of this product" a single, predictable join instead of recursive logic.

When you skip this pattern, you either hardcode hierarchy depth (inflexible), use expensive recursive CTEs in every query (error-prone), or denormalize (maintenance nightmare). Self-service analytics breaks because users can't write their own queries without asking you how deep the hierarchy goes.

## Practice

**Problem:** You inherit a job_postings_fact table. Your analytics team wants to query jobs by region hierarchy—country → state → city → office—but depth varies by geography. Some jobs are tagged to an office, others only to a city; some offices roll up differently depending on remote work policies. How do you let them query "all jobs under EMEA region" without hardcoding four join levels?

```sql
-- Bridge table: every ancestor-descendant pair, including self-reference
CREATE TABLE location_hierarchy (
  ancestor_location_id INT,
  descendant_location_id INT,
  depth INT,
  PRIMARY KEY (ancestor_location_id, descendant_location_id)
);

-- Location dimension with type to aid filtering
CREATE TABLE location_dim (
  location_id INT PRIMARY KEY,
  location_name VARCHAR,
  location_type VARCHAR -- 'country', 'state', 'city', 'office'
);

-- Fact table now references leaf (office-level) locations only
ALTER TABLE job_postings_fact ADD job_location_id INT;

-- Query: find all jobs in EMEA region (any depth)
SELECT 
  jpf.job_id,
  jpf.job_title_short,
  jpf.salary_year_avg,
  ld.location_name,
  ld.location_type
FROM job_postings_fact jpf
JOIN location_dim ld ON jpf.job_location_id = ld.location_id
JOIN location_hierarchy lh ON ld.location_id = lh.descendant_location_id
JOIN location_dim ancestor ON lh.ancestor_location_id = ancestor.location_id
WHERE ancestor.location_name = 'EMEA'
  AND ancestor.location_type = 'country'
ORDER BY jpf.job_posted_date DESC;
```

## Notes

- **Materialized vs. recursive:** Pre-compute the closure table on ingestion. Recursive CTEs are readable but slow on deep hierarchies; materialization trades storage for query speed—always the right trade in warehouses.
- **Self-reference row:** Always include (node_id, node_id, 0) so "all descendants" includes the node itself; this avoids off-by-one bugs in business logic.
- **Maintenance:** When hierarchy changes, regenerate the closure table—automate this in your DAG (dbt macro or Airflow task). Document the refresh frequency so users know staleness bounds.
- **Connects to:** Slowly Changing Dimensions (SCD Type 2) for tracking hierarchy shifts over time; star schema grain design; and confederated analytics (let users self-serve without understanding recursive logic).
- **Watch for:** Circular references breaking the DAG; using depth to simulate a tree walk instead of joining the bridge table; and forgetting to index (ancestor, depth) for fast filtering.
