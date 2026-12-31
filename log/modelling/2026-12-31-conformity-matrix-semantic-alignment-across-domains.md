---
date: 2026-12-31
phase: modelling
topic: Conformity matrix: semantic alignment across domains
---

# Conformity matrix: semantic alignment across domains

*Data modelling and warehousing*

## Concept

A conformity matrix documents how the same business concept is named and defined across different domains, source systems, or layers of your data warehouse. Without it, `customer_id` in Sales means something different from `cust_id` in Finance, or `hire_date` in HR differs from `start_date` in Payroll—creating silent data bugs that surface only in joins or reconciliations.

This matters most when multiple teams own schema regions or when you're integrating legacy systems. It's the bridge between business glossary (what executives call it) and actual column names (what code uses). It breaks when schemas drift: someone adds `is_remote` as a Boolean, another adds `work_location_type` as a string, and suddenly the same question yields conflicting answers depending on which table you query.

Build the matrix early in design, make it queryable (a metadata table, not a PDF), and enforce it in code review. Teams should be able to understand `job_work_from_home` without asking you—the matrix guarantees that this column means "employee can work from anywhere for ≥50% of hours" across all contexts.

## Practice

**Problem:** Your `job_postings_fact` table has `job_work_from_home BOOLEAN`, but downstream BI queries are inconsistent. Some analysts filter `WHERE job_work_from_home = TRUE`, others join to a `work_arrangement_dim` table that has values like 'remote', 'hybrid', 'onsite'. Reports don't reconcile, and no one knows which is authoritative.

**Solution:** Create a conformity matrix table and enforce it in your fact table definition:

```sql
-- Conformity matrix: single source of truth for work arrangement semantics
CREATE TABLE metadata.conformity_matrix (
  source_domain VARCHAR,
  source_column VARCHAR,
  source_value VARCHAR,
  canonical_domain VARCHAR,
  canonical_column VARCHAR,
  canonical_value VARCHAR,
  definition TEXT,
  owner_team VARCHAR,
  valid_from DATE
);

INSERT INTO metadata.conformity_matrix VALUES
  ('job_postings', 'job_work_from_home', 'TRUE', 'work_arrangement', 'work_arrangement_code', 'REMOTE', 'Employee may work from any location for ≥50% of contracted hours', 'data_eng', '2024-01-01'),
  ('job_postings', 'job_work_from_home', 'FALSE', 'work_arrangement', 'work_arrangement_code', 'ONSITE', 'Employee must work from company location ≥90% of contracted hours', 'data_eng', '2024-01-01');

-- Enforce at query time
SELECT job_id, job_title_short, salary_year_avg, 
  CASE 
    WHEN job_work_from_home THEN 'REMOTE'
    ELSE 'ONSITE'
  END AS work_arrangement_code
FROM job_postings_fact
WHERE job_posted_date >= '2024-01-01';
```

## Notes

- **Mistake:** Building the matrix after schemas exist and teams already wrote queries; it becomes a documentation afterthought rather than a design constraint.
- **Mistake:** Making it unmaintainable (a 50-page doc); keep it small, queryable, and version-controlled alongside schema DDL.
- **Connected to:** Data lineage and impact analysis—conformity breaks tell you which BI queries will break if you rename a column.
- **Worth revisiting:** How conformity relates to slowly-changing dimensions and type-2 historization; a business concept may have multiple valid values over time.
- **Practical:** Add conformity checks to your dbt tests or data contracts; fail CI/CD if a new column violates the matrix.
