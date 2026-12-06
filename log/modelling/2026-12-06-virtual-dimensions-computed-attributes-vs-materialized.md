---
date: 2026-12-06
phase: modelling
topic: Virtual dimensions: computed attributes vs materialized
---

# Virtual dimensions: computed attributes vs materialized

*Data modelling and warehousing*

## Concept

A virtual dimension is a column that doesn't exist in raw data but represents a meaningful business attribute—like salary band, experience level, or hiring urgency. You can either compute it on-the-fly (computed) or pre-calculate and store it (materialized).

**Computed attributes** are SQL expressions evaluated at query time: `CASE WHEN salary_year_avg > 150000 THEN 'senior' ELSE 'junior' END`. They're flexible, always fresh, and save storage, but add computational load and require consumers to know the logic.

**Materialized attributes** are pre-calculated columns or separate dimension tables, stored physically. They're fast for end-users and self-documenting, but risk staleness if refresh logic breaks and multiply storage footprint. This matters most when the same calculation repeats across dozens of dashboards or when query latency is tight.

## Practice

**Problem:** Analysts keep computing salary bands manually in their own queries, leading to inconsistent thresholds and slow reports.

```sql
-- Materialized: add column to job_postings_fact during ETL
ALTER TABLE job_postings_fact ADD COLUMN salary_band VARCHAR(20);

UPDATE job_postings_fact SET salary_band = CASE
  WHEN salary_year_avg IS NULL THEN 'unknown'
  WHEN salary_year_avg < 60000 THEN 'entry'
  WHEN salary_year_avg < 120000 THEN 'mid'
  WHEN salary_year_avg < 180000 THEN 'senior'
  ELSE 'executive'
END;

-- Or: create a dimension table (more flexible for future changes)
CREATE TABLE salary_band_dim AS
SELECT
  job_id,
  CASE
    WHEN salary_year_avg < 60000 THEN 'entry'
    WHEN salary_year_avg < 120000 THEN 'mid'
    WHEN salary_year_avg < 180000 THEN 'senior'
    ELSE 'executive'
  END AS salary_band
FROM job_postings_fact;

-- Now analysts query with confidence:
SELECT salary_band, COUNT(*) as postings
FROM job_postings_fact
GROUP BY salary_band;
```

## Notes

- **Materialization is a denormalization tradeoff:** You gain query speed and semantic clarity but accept refresh latency and storage cost. Choose materialized for high-cardinality slices (salary bands, date buckets) queried repeatedly; computed for ad-hoc or low-impact attributes.
- **Document the logic in a metadata layer:** Store the CASE statement definition, thresholds, and effective date in a data dictionary or dbt .yml file so future changes are auditable.
- **Dimension tables scale better than wide fact tables:** If you have 10+ virtual dimensions, consider a normalized snowflake design rather than adding columns to facts; it reduces bloat and makes incremental updates cleaner.
- **Watch for stale materialized attributes:** Set up alerting on refresh jobs and version your dimensions with effective dates—a salary band computed last quarter may no longer reflect market reality.
- **Computed attributes are testable:** Use dbt or SQL tests to validate CASE logic before materialization; this prevents silent schema debt.
