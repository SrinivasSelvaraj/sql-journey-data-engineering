---
date: 2026-12-07
phase: modelling
topic: Lineage columns: source system and ETL batch tracking
---

# Lineage columns: source system and ETL batch tracking

*Data modelling and warehousing*

## Concept

Lineage columns are metadata fields that document *where* data came from and *when* it entered your warehouse. The two essential types are source system (which operational system or file generated this record) and ETL batch tracking (which pipeline run, timestamp, or version loaded it). Without them, you cannot answer "which records came from the legacy system vs. the new API?" or "did this batch fail and get reloaded?" You'll lose the ability to audit data quality issues, reconcile counts with source systems, or trace bugs back to their root cause. Teams end up asking you directly instead of querying metadata themselves—defeating the purpose of self-service analytics.

## Practice

**Problem:** Your `job_postings_fact` table is loading from both LinkedIn API and a CSV upload from HR, but analysts can't tell which records came from which source. Last month a CSV was uploaded twice by mistake, and nobody knows which job_posting records are duplicates or from the bad batch.

**Solution:**

```sql
CREATE TABLE job_postings_fact (
  job_id INT PRIMARY KEY,
  job_title_short VARCHAR(100),
  salary_year_avg NUMERIC,
  job_work_from_home BOOLEAN,
  job_posted_date DATE,
  job_location VARCHAR(100),
  
  -- Lineage columns
  source_system VARCHAR(50) NOT NULL,  -- 'linkedin_api', 'hr_csv_upload'
  etl_batch_id VARCHAR(100) NOT NULL,  -- e.g. '2024-01-15_batch_001'
  etl_load_timestamp TIMESTAMP NOT NULL,  -- when record entered warehouse
  etl_source_filename VARCHAR(255)  -- for CSV: 'job_postings_2024-01-15.csv'
);

-- Query to find duplicates from the bad batch
SELECT job_id, COUNT(*) as load_count
FROM job_postings_fact
WHERE source_system = 'hr_csv_upload'
  AND etl_batch_id = '2024-01-14_batch_002'  -- the bad run
GROUP BY job_id
HAVING COUNT(*) > 1;
```

## Notes

- **Don't use ETL timestamp as your source-of-truth date.** Keep `job_posted_date` as the business date; use `etl_load_timestamp` only to track warehouse operations and replay logic.
- **Lineage columns are immutable after load.** Don't update them in SCD2 or late-arriving fact corrections—they document *this specific load event*, not data changes.
- **Connect to data quality monitoring.** When a batch fails, your lineage lets you query "which job_ids are from the failed batch?" and exclude them from reporting, or flag them in dashboards.
- **Consider batch ID format carefully.** Use timestamp + sequence (`2024-01-15_batch_001`) rather than auto-increment—it survives reloads and survives across different environments.
- **Document source systems in a reference table.** Create `dim_source_system` with descriptions, contact owners, and SLAs so analysts understand data freshness without asking you.
