---
date: 2026-12-05
phase: modelling
topic: Schema evolution: adding columns, changing types safely
---

# Schema evolution: adding columns, changing types safely

*Data modelling and warehousing*

## Concept

Schema evolution is the controlled modification of a table structure—adding columns, changing data types, or renaming fields—without breaking existing queries or downstream dependencies. It matters because production schemas are immutable from the perspective of running analytics; you can't simply rebuild a table whenever requirements change. Without a strategy, you either break existing dashboards and reports, or you end up with duplicate columns, inconsistent naming, and technical debt.

The key tension is **backward compatibility**: new columns must have sensible defaults (usually NULL or a computed value), and type changes must be safe migrations that don't lose data or cause casting errors. A common failure mode is changing `salary_year_avg` from INTEGER to DECIMAL without a migration plan, which can silently truncate or corrupt existing queries if not handled as a new column or explicit cast.

Good schema evolution planning starts at design time: use nullable columns, reserve naming patterns for versions (`salary_year_avg_v2`), document column provenance, and use staging layers to test transformations before touching the fact table.

## Practice

**Problem:** You need to add a `salary_year_min` column to track salary ranges, change `job_work_from_home` from BOOLEAN to a three-state ENUM (on-site / hybrid / remote), and ensure all existing queries continue working without modification.

```sql
-- Step 1: Add new nullable column (backward compatible)
ALTER TABLE job_postings_fact
ADD COLUMN salary_year_min INT DEFAULT NULL;

-- Step 2: Create ENUM type for work mode (or use VARCHAR if ENUM unavailable)
CREATE TYPE work_mode AS ENUM ('on-site', 'hybrid', 'remote');

-- Step 3: Add new column with ENUM type (old BOOLEAN column stays intact)
ALTER TABLE job_postings_fact
ADD COLUMN job_work_mode work_mode DEFAULT 'on-site';

-- Step 4: Backfill with safe logic (old queries still reference job_work_from_home)
UPDATE job_postings_fact
SET job_work_mode = CASE 
  WHEN job_work_from_home = true THEN 'remote'::work_mode
  ELSE 'on-site'::work_mode
END
WHERE job_work_mode IS NULL;

-- Step 5: Keep old column for 2–3 months (deprecation window), then drop
-- ALTER TABLE job_postings_fact DROP COLUMN job_work_from_home;
```

## Notes

- **Don't rename or change types in-place:** Always add new columns and deprecate old ones over a known window. This gives consumers time to migrate queries.
- **Defaults matter:** Every new column needs a sensible default (NULL is usually safe, but document why). Missing defaults can silently fail bulk inserts.
- **Version naming explicitly:** Use suffixes like `_v2`, `_new`, or timestamps to signal schema versions; ambiguous names (`job_location_fix`) hide intent.
- **Connects to:** data cataloging (document every column's lineage), CI/CD for schema validation (test migrations in lower environments first), and dbt model contracts (enforce column contracts across teams).
- **Revisit:** Test rollback scenarios; know how to revert a migration if downstream systems fail unexpectedly.
