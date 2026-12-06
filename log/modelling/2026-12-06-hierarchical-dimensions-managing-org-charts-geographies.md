---
date: 2026-12-06
phase: modelling
topic: Hierarchical dimensions: managing org charts, geographies
---

# Hierarchical dimensions: managing org charts, geographies

*Data modelling and warehousing*

## Concept

Hierarchical dimensions handle data that naturally organizes into trees or levels—org structures where employees report to managers, or geographies where cities nest in regions in countries. Without explicit hierarchy modeling, you either flatten everything (losing structure), repeat all ancestor data (bloating fact tables), or force users to self-join dimension tables repeatedly to roll up or drill down.

A hierarchical dimension table stores each level as a column (employee_id, manager_id, department, division) or uses a bridge/lineage table to encode parent-child relationships. This lets analysts aggregate sales by region without knowing how many levels exist, or see which org unit a hire belongs to without recursing through joins themselves.

The cost of skipping this: dashboards break when the org restructures, queries become unmaintainably complex, and your documentation can't answer "what does this employee's chain of command look like?" in a single query.

## Practice

**Problem:** You need to report average salary by geography (city, state, country) so stakeholders can compare compensation across levels without asking you which columns to group by. Currently `job_postings_fact.job_location` is a free-text string like "San Francisco, CA" or "Remote."

**Solution:** Build a `location_dim` table that normalizes and hierarchizes geography:

```sql
CREATE TABLE location_dim AS
SELECT 
  location_id,
  job_location_raw,
  city,
  state,
  country,
  region,
  CASE 
    WHEN region IS NOT NULL THEN region
    WHEN state IS NOT NULL THEN state
    ELSE country
  END AS rollup_level
FROM (
  SELECT 
    ROW_NUMBER() OVER () AS location_id,
    job_location_raw,
    SPLIT_PART(job_location_raw, ',', 1)::TEXT AS city,
    SPLIT_PART(job_location_raw, ',', 2)::TEXT AS state,
    'USA' AS country,
    CASE WHEN state IN ('CA', 'NV', 'OR') THEN 'West'
         WHEN state IN ('NY', 'PA', 'MA') THEN 'Northeast'
         ELSE 'Other' END AS region
  FROM job_postings_fact
  GROUP BY job_location_raw
);

-- Now users can query any level without joins or logic:
SELECT 
  region,
  AVG(salary_year_avg) AS avg_salary,
  COUNT(*) AS job_count
FROM job_postings_fact
  INNER JOIN location_dim USING (location_id)
GROUP BY region
ORDER BY avg_salary DESC;
```

## Notes

- **Denormalization vs. normalization trade-off:** Store hierarchy as columns (denormalized) for simple trees; use bridge tables only if hierarchies are deep (5+ levels) or many-to-many (a person in multiple depts).
- **Slowly changing dimensions (SCD Type 2):** Org charts change. Track `effective_date` and `end_date` on hierarchy rows so historical queries stay correct and audit trails work.
- **Avoid circular logic:** Use recursive CTEs or DAGs cautiously; prefer explicit lineage tables if hierarchies shift frequently—easier to debug than finding cycles in a self-join.
- **Connect to:** Conformed dimensions (shared location_dim across fact tables), role-playing dimensions (manager_id vs. employee_id pointing to the same person_dim), and aggregate tables (pre-compute region-level summaries to speed dashboards).
- **Revisit:** Test queries that drill down and roll up; confirm performance on deep hierarchies; document which level users should actually query (e.g., "always group by region, not every unique state combo").
