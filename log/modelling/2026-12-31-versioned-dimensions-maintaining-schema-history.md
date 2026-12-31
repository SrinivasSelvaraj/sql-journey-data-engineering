---
date: 2026-12-31
phase: modelling
topic: Versioned dimensions: maintaining schema history
---

# Versioned dimensions: maintaining schema history

*Data modelling and warehousing*

## Concept

A versioned dimension maintains a complete history of attribute changes by storing multiple rows per entity, each with effective dates marking when that version became and ceased to be active. Without versioning, updates to dimension tables overwrite prior values, destroying the historical record needed to explain fact table metrics—you lose the ability to answer "what was the job title when this salary was recorded?"

Versioning matters most when dimensions change frequently and your facts reference them by surrogate key. A job posting's title, salary band, or remote policy may shift over its lifetime, but your fact table links to a job_id that existed across all those versions. Without type-2 (versioned) dimensions, you either join to the latest state (incorrect history) or duplicate facts (inefficient).

The cost of skipping versioning is subtle but severe: dashboards show inconsistent historical trends, root-cause analysis becomes impossible ("did revenue drop because we changed commission structure or because sales fell?"), and business users stop trusting the warehouse.

## Practice

**Problem:** `job_postings_fact` records applications, salary negotiations, and status changes over weeks. The `job_postings_dim` table's `job_title_short` and `salary_year_avg` get updated when a posting is refreshed, but fact records already created point to the old values. How do you preserve what the posting looked like when each fact event occurred?

```sql
-- Versioned dimension with effective dates
CREATE TABLE job_postings_dim (
  job_posting_key SERIAL PRIMARY KEY,
  job_id INT NOT NULL,
  job_title_short VARCHAR(100),
  salary_year_avg DECIMAL(10, 2),
  job_work_from_home BOOLEAN,
  job_location VARCHAR(100),
  dbt_valid_from TIMESTAMP,
  dbt_valid_to TIMESTAMP,
  is_current BOOLEAN
);

-- Fact table now links to the versioned key, not job_id
CREATE TABLE job_postings_fact (
  fact_id SERIAL PRIMARY KEY,
  job_posting_key INT REFERENCES job_postings_dim(job_posting_key),
  event_date DATE,
  event_type VARCHAR(50),  -- 'application', 'salary_negotiation', 'status_change'
  event_value DECIMAL(10, 2)
);

-- Query: get salary at time of each application
SELECT 
  f.fact_id,
  f.event_date,
  d.salary_year_avg AS salary_when_applied,
  d.job_title_short AS title_when_applied
FROM job_postings_fact f
JOIN job_postings_dim d ON f.job_posting_key = d.job_posting_key
WHERE f.event_type = 'application'
  AND f.event_date BETWEEN d.dbt_valid_from AND d.dbt_valid_to;
```

## Notes

- **Surrogate keys are essential:** use an auto-increment `job_posting_key` to reference dimensions; never rely on natural keys (`job_id`) in facts, since the same job_id will have multiple dimension rows.
- **Type-2 vs. Type-1 trade-off:** Type-1 (overwrite) is simpler but loses history; Type-2 (versioned) costs storage and query complexity but enables true historical analysis. Choose based on whether you *need* to explain the past.
- **dbt's `snapshot` macro** automates this pattern—it hashes rows and generates `dbt_valid_from` / `dbt_valid_to` automatically, so you don't hand-code insert/update logic.
- **Adjacent topics:** slowly changing dimensions (SCD), surrogate key generation, fact table grain (make sure grain includes time dimension so you can join to the correct version), and data lineage (track which version of a dimension was used for each fact).
- **Revisit:** when you first deploy versioning, backfill historical dimensions from change logs or audit tables if they exist; otherwise, treat pre-implementation facts as belonging to a "version 0" row with `dbt_valid_from = earliest_date`.
