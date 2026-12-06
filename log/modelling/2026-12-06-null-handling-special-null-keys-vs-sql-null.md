---
date: 2026-12-06
phase: modelling
topic: Null handling: special null keys vs SQL NULL
---

# Null handling: special null keys vs SQL NULL

*Data modelling and warehousing*

## Concept

SQL NULL represents the *absence of a value* and behaves in a mathematically undefined way: `NULL = NULL` returns `NULL`, not `true`. When you aggregate or filter on NULL columns, rows silently disappear or produce unexpected results. However, in dimensional data warehouses, you often need to distinguish between "unknown," "not applicable," and "truly absent"—and SQL NULL alone cannot do this reliably at query time.

Special null keys solve this by replacing NULL with a designated surrogate key (commonly -1, 0, or a descriptive code like 'UNKNOWN') in dimension tables. This makes every fact row joinable to a dimension, eliminates three-valued logic from queries, and ensures that `COUNT(*)` and `SUM()` behave predictably. The alternative—leaving NULLs in place—forces every downstream query to remember the domain-specific meaning and handle NULL explicitly, fragmenting tribal knowledge.

This matters most when non-technical stakeholders query the warehouse directly. If `job_location IS NULL` could mean "fully remote," "not yet posted," or "data entry error," analysts will make different business decisions depending on which interpretation they guess. A well-designed schema makes the answer unambiguous without asking the data engineer.

## Practice

**Problem:** You have job postings with missing locations. Some are genuinely remote-only (should be treated as a valid location), others are incomplete records. When you aggregate salary by location, remote roles disappear because `job_location` is NULL. Business users cannot tell the difference in their queries.

```sql
-- Before: NULLs hide rows and confuse joins
SELECT 
  job_location,
  COUNT(*) AS posting_count,
  AVG(salary_year_avg) AS avg_salary
FROM job_postings_fact
GROUP BY job_location;
-- Remote roles and incomplete records both missing from results

-- After: Create a location_dim with a special null key
CREATE TABLE location_dim (
  location_key INT PRIMARY KEY,
  location_name VARCHAR(100)
);
INSERT INTO location_dim VALUES 
  (-1, 'Unknown/Incomplete'),
  (1, 'Remote'),
  (2, 'New York, NY'),
  (3, 'San Francisco, CA');

-- Load job postings with COALESCE to populate location_key
CREATE TABLE job_postings_fact_v2 AS
SELECT 
  job_id,
  job_title_short,
  salary_year_avg,
  job_work_from_home,
  job_posted_date,
  COALESCE(
    CASE WHEN job_location IS NULL THEN -1 END,
    location_key
  ) AS location_key
FROM job_postings_fact
LEFT JOIN location_dim ON job_postings_fact.job_location = location_dim.location_name;

-- Now queries always join cleanly and show all rows
SELECT 
  d.location_name,
  COUNT(f.job_id) AS posting_count,
  AVG(f.salary_year_avg) AS avg_salary
FROM job_postings_fact_v2 f
JOIN location_dim d ON f.location_key = d.location_key
GROUP BY d.location_name;
```

## Notes

- **NULL in aggregates:** `SUM(salary_year_avg)` skips NULL rows entirely, so incomplete records vanish from totals without warning. Special keys force explicit inclusion or exclusion.
- **Dimension vs. fact NULL:** Never put NULL in a fact table's foreign key (use a special null key instead). NULL in slowly-changing dimensions is acceptable if the row itself is marked inactive.
- **Self-documenting schema:** A `-1 → 'Unknown'` mapping in a dimension is queryable metadata. Future analysts see `WHERE location_key = -1` and immediately understand what they're filtering.
- **Conforms to Kimball:** Dimensional modeling best practice reserves -1 and 0 as conventional null-key values across the warehouse so team members develop shared intuition.
- **Adjacent topics:** Revisit slowly-changing dimensions (SCD Type 2) and how they interact with null handling; also review `COALESCE` vs. `CASE WHEN` for robust ETL logic.
