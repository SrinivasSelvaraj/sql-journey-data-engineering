---
date: 2026-12-04
phase: modelling
topic: Layered architecture: raw, transformed, presentation zones
---

# Layered architecture: raw, transformed, presentation zones

*Data modelling and warehousing*

## Concept

A layered architecture separates data into three zones, each with a specific purpose: **raw** (untouched source data), **transformed** (cleaned, deduplicated, business logic applied), and **presentation** (aggregated, denormalized, ready to query). This prevents analysts from reverse-engineering what a column means or discovering data quality issues mid-analysis.

Without layers, teams query raw tables directly—they encounter nulls, duplicates, and inconsistent encodings. Someone queries the wrong table version. Business logic lives in dozens of ad-hoc scripts instead of one source of truth. When raw data changes, every downstream report breaks silently.

The presentation zone is your contract: column names are unambiguous, grain is documented, and the data is reliable. Raw and transformed zones are your infrastructure—auditable, lineage-traced, version-controlled.

## Practice

**Problem:** Analysts need to report on average salary by location and remote status, but they're using `job_postings_fact` directly. Some rows have `salary_year_avg = NULL`, some have `job_location = 'remote'` and `job_work_from_home = FALSE` (conflicting), and three rows have duplicate `job_id` with different posted dates.

**Solution:** Build a presentation-layer view that enforces rules.

```sql
CREATE VIEW job_postings_presentation AS
SELECT
  job_id,
  job_title_short,
  COALESCE(salary_year_avg, 0) AS salary_year_avg,
  CASE
    WHEN job_work_from_home = TRUE THEN 'Remote'
    WHEN job_location = 'remote' THEN 'Remote'
    ELSE job_location
  END AS location_normalized,
  job_posted_date
FROM job_postings_transformed
WHERE job_id NOT IN (
  SELECT job_id FROM job_postings_transformed
  GROUP BY job_id HAVING COUNT(*) > 1
)
  AND job_posted_date >= CURRENT_DATE - INTERVAL '1 year';
```

Analysts now query `job_postings_presentation`, not raw. The view documents the deduplication rule, normalizes conflicting fields, and handles nulls explicitly.

## Notes

- **Null handling must be intentional:** `COALESCE(salary_year_avg, 0)` only works if 0 is semantically correct; consider a separate `salary_missing` flag instead.
- **Grain must be documented:** Is each row a unique posting, or the latest version of a posting? State it in comments or a metadata table.
- **Transform zone is where lineage lives:** Raw → Transformed logs every cleaning decision. Presentation is the read-only artifact.
- **Presentation views are not aggregates:** Avoid building a summary table when a view over transformed data is sufficient; aggregates belong in marts or BI semantic layers.
- **Adjacent: data contracts and dbt:** Layering pairs naturally with dbt's staging/intermediate/mart structure and contracts that warn when upstream schemas break.
