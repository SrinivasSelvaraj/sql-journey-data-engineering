---
date: 2026-12-04
phase: modelling
topic: Kimball vs Inmon: dimensional vs normalized design trade-offs
---

# Kimball vs Inmon: dimensional vs normalized design trade-offs

*Data modelling and warehousing*

## Concept

Kimball's dimensional model organizes data around business processes using **denormalized fact tables** (measurable events) and **dimension tables** (descriptive attributes). Inmon's approach uses a **normalized 3NF hub** as a single source of truth, with dimensional marts built on top for analytics. 

The trade-off is **query simplicity vs. storage efficiency and maintainability**. Kimball schemas let analysts write fast, intuitive queries immediately—one fact table, a few joins to dimensions, done. Inmon schemas eliminate redundancy, make updates cleaner, but require more joins and semantic layers to be useful. Without clarity on this choice, teams either bloat storage with redundant dimensions (Kimball done poorly) or bury simple business questions under 8-table joins (Inmon done poorly).

For modern data warehouses, Kimball dominates because cloud storage is cheap and query performance matters more than normalization. But Inmon's discipline around a canonical schema prevents the "we have 47 definitions of customer" problem.

## Practice

**Problem:** Job postings are being queried with conflicting logic. Some reports treat `job_work_from_home` as a dimension (grouping/filtering), others treat it as a fact (averaging it). The job location has 400+ variants—"New York, NY", "NYC", "New York"—making aggregation impossible without asking "which one did you mean?"

**Solution (Kimball-style denormalized fact):**

```sql
CREATE TABLE job_postings_fact (
  job_id INT PRIMARY KEY,
  job_posted_date DATE,
  salary_year_avg DECIMAL(10,2),
  job_location_sk INT,
  job_title_sk INT,
  work_arrangement_sk INT
);

CREATE TABLE dim_job_location (
  job_location_sk INT PRIMARY KEY,
  location_raw VARCHAR,
  city VARCHAR,
  state VARCHAR,
  country VARCHAR,
  is_remote BOOLEAN
);

CREATE TABLE dim_job_title (
  job_title_sk INT PRIMARY KEY,
  job_title_full VARCHAR,
  job_title_short VARCHAR,
  job_category VARCHAR
);

CREATE TABLE dim_work_arrangement (
  work_arrangement_sk INT PRIMARY KEY,
  arrangement_type VARCHAR  -- 'remote', 'hybrid', 'onsite'
);

-- Now queries are unambiguous and fast:
SELECT d_loc.city, d_arr.arrangement_type, COUNT(*), AVG(f.salary_year_avg)
FROM job_postings_fact f
JOIN dim_job_location d_loc ON f.job_location_sk = d_loc.job_location_sk
JOIN dim_work_arrangement d_arr ON f.work_arrangement_sk = d_arr.work_arrangement_sk
GROUP BY d_loc.city, d_arr.arrangement_type;
```

The surrogate keys (SKs) decouple raw data from analytics; dimension cleanup happens once, not in every query.

## Notes

- **Slowly Changing Dimensions (SCD):** Decide how to handle dimension history (Type 1: overwrite; Type 2: add new row with effective dates). Kimball forces this choice; it's often skipped, breaking historical accuracy.
- **Semantic layer mismatch:** A well-designed Kimball schema *is* self-documenting, but only if dimension names and hierarchies are business-aligned, not technical. `work_arrangement_sk` means nothing without the join; invest in naming discipline.
- **Conformed dimensions:** When multiple facts share a dimension (e.g., `dim_job_location` used by both job postings and company locations), use *the same table*, not copies. Breaks easily in rushed implementations.
- **When Inmon wins:** Heavy transactional updates (jobs being re-posted, salary corrections), regulatory compliance requiring audit trails, or multi-business-unit enterprises where canonical definitions are non-negotiable. Otherwise, Kimball's operational simplicity usually wins.
- **Modern hybrid:** Data lakehouses (Iceberg, Delta) blur this—you can have normalized bronze, Kimball silver, semantic layer gold in one stack. The choice is less binary now.
