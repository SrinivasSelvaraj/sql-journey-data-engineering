---
date: 2026-12-04
phase: modelling
topic: Data lakehouse: combining data lake flexibility with warehouse structure
---

# Data lakehouse: combining data lake flexibility with warehouse structure

*Data modelling and warehousing*

## Concept

A data lakehouse merges the flexibility of data lakes (store anything, schema-on-read) with the queryability of data warehouses (structured schemas, documented columns). Without this, teams either drown in raw Parquet files with no context, or get locked into rigid warehouse schemas that slow down exploration.

The key is enforcing *just enough* structure: fact and dimension tables with clear grain, explicit data types, and naming conventions that make columns self-documenting. `job_postings_fact` tells you it's a fact table (one row per job posting), while `job_title_short` signals it's a denormalized, pre-aggregated field. Teams can query confidently without asking "what does this column actually contain?"

This breaks when schemas drift silently—when `salary_year_avg` suddenly contains nulls for contract roles, or `job_location` switches from "City, State" to "City, State, Country" mid-year. Good lakehouse design enforces constraints and version history so breaking changes are visible.

## Practice

**Problem:** You inherit a job_postings_fact table. Analysts are confused: some queries filter `WHERE job_work_from_home = true`, others use `= 'Y'`. Values like `NULL`, `'Unknown'`, and `'Remote'` appear inconsistently. No one knows if nulls mean "not specified" or "false."

**Solution:**

```sql
-- Remodel with explicit, documented constraints
CREATE TABLE job_postings_fact (
  job_id INT NOT NULL PRIMARY KEY,
  job_title_short VARCHAR(100) NOT NULL,
  salary_year_avg DECIMAL(10,2),
  job_work_from_home BOOLEAN NOT NULL DEFAULT FALSE,  -- enforce consistency
  job_posted_date DATE NOT NULL,
  job_location VARCHAR(255) NOT NULL,
  _inserted_at TIMESTAMP NOT NULL,
  _updated_at TIMESTAMP NOT NULL,
  CONSTRAINT check_salary_positive CHECK (salary_year_avg > 0 OR salary_year_avg IS NULL)
);

-- Add a metadata table for self-service documentation
CREATE TABLE schema_metadata (
  table_name VARCHAR(255),
  column_name VARCHAR(255),
  data_type VARCHAR(50),
  description TEXT,
  valid_values TEXT,  -- e.g., "true/false only. NULL means not disclosed."
  PRIMARY KEY (table_name, column_name)
);

INSERT INTO schema_metadata VALUES
  ('job_postings_fact', 'job_work_from_home', 'BOOLEAN', 'Whether role allows remote work', 'true/false only. false = on-site or hybrid.');
```

## Notes

- **NULL ambiguity kills lakehouses**: distinguish "not applicable" from "not yet collected" with explicit columns (`is_salary_disclosed BOOLEAN`) or enum values, not silent nulls.
- **Naming conventions are non-negotiable**: fact vs. dimension prefix, source system suffix, timestamp suffix (`_inserted_at`). Self-documenting beats comment-dependent.
- **Version your schemas**: track DDL changes in Git or a schema registry (e.g., Great Expectations, dbt contract tests). Silent schema drift is the #1 reason lakehouse projects fail.
- **Bridges to adjacent topics**: data contracts (declare expectations upfront), dbt (codify transformations so schema logic isn't hidden), and data quality (constraints + tests prevent garbage in).
- **Revisit:** dimensional modeling (Kimball star schema) is the proven backbone; lakehouses add Apache Iceberg/Delta Lake for ACID + time travel on top of that structure.
