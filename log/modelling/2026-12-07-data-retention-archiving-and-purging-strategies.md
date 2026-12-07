---
date: 2026-12-07
phase: modelling
topic: Data retention: archiving and purging strategies
---

# Data retention: archiving and purging strategies

*Data modelling and warehousing*

## Concept

Data retention policies define *how long* data lives in your warehouse and *what happens* when it expires—archive to cold storage or delete permanently. Without explicit policies, warehouses bloat with obsolete records, query performance degrades, and compliance violations pile up (GDPR, CCPA). Archiving keeps historical data queryable but cheap; purging removes it entirely when no longer needed.

The key design decision: build retention logic into your schema *before* you need it. Add a `loaded_date` or `archived_flag` column so you can partition or filter efficiently. If you wait until you have 10 years of data, archiving becomes a painful full-table scan. For fact tables in particular—like job postings—old records accumulate fast and dominate storage costs.

Retention strategy also shapes your grain and partitioning. If you know job postings older than 2 years are rarely queried, partition by `job_posted_date` so you can drop partitions cleanly. If you need to keep 7 years for audit, design cold-tier storage access into your ETL so analysts know to query the warehouse for recent data and S3/data lake for historical.

## Practice

**Problem:** Your job_postings_fact table has grown to 500M rows over 5 years. Analysts only query last 18 months regularly; older data is requested <1% of the time for compliance audits. Design a schema and archiving strategy to keep the warehouse fast while preserving audit history.

```sql
-- Add retention metadata columns to schema
ALTER TABLE job_postings_fact ADD COLUMN (
  loaded_date DATE NOT NULL DEFAULT CURRENT_DATE,
  archived_flag BOOLEAN DEFAULT FALSE,
  archive_date DATE
);

-- Partition the table (Snowflake/BigQuery syntax)
CREATE TABLE job_postings_fact (
  job_id INT,
  job_title_short VARCHAR,
  salary_year_avg DECIMAL,
  job_work_from_home BOOLEAN,
  job_posted_date DATE,
  job_location VARCHAR,
  loaded_date DATE NOT NULL DEFAULT CURRENT_DATE,
  archived_flag BOOLEAN DEFAULT FALSE,
  archive_date DATE
)
PARTITION BY YEAR(job_posted_date);

-- Monthly archive job: move records >18 months old to cold tier
INSERT INTO job_postings_archive_cold (SELECT * FROM job_postings_fact 
 WHERE job_posted_date < DATE_SUB(CURRENT_DATE, INTERVAL 18 MONTH)
   AND archived_flag = FALSE);

UPDATE job_postings_fact 
SET archived_flag = TRUE, archive_date = CURRENT_DATE
WHERE job_posted_date < DATE_SUB(CURRENT_DATE, INTERVAL 18 MONTH)
  AND archived_flag = FALSE;

-- Analyst queries stay fast (implicit partition pruning)
SELECT job_title_short, AVG(salary_year_avg)
FROM job_postings_fact
WHERE archived_flag = FALSE
GROUP BY job_title_short;
```

## Notes

- **Mistake:** Adding retention columns *after* table is massive. Plan metadata (loaded_date, archived_flag) in your initial schema design; retrofitting is expensive.
- **Partition alignment:** Partition on `job_posted_date`, not `loaded_date`. Analysts query "jobs posted in Q3 2023," not "rows loaded on Tuesday."
- **Compliance vs. performance:** Archiving (keep queryable) differs from purging (delete permanently). Understand legal holds before auto-purging; audit tables may need 7-year retention.
- **Cold-tier access patterns:** Archive to Parquet on S3 or external table in separate schema. Document expected latency so analysts don't expect archive queries to run in 2 seconds.
- **Adjacent topics:** Data lineage (know what data is archived where), cost allocation (tag archived storage separately), and ETL idempotency (ensure archive jobs don't duplicate on retry).
