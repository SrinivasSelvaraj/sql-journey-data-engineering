---
date: 2026-12-08
phase: pipelines
topic: Dead letter queues: handling poisoned messages
---

# Dead letter queues: handling poisoned messages

*Pipelines and orchestration*

## Concept

A dead letter queue (DLQ) is a dedicated storage layer—typically a table, topic, or file location—where messages that fail processing are moved for inspection rather than discarded or causing pipeline halts. Poisoned messages are records that consistently fail validation, transformation, or insertion due to malformed data, schema violations, or business rule breaches. Without a DLQ, you face a choice between losing data silently (corruption goes undetected) or blocking your entire pipeline (one bad record stops everything downstream). DLQs decouple failure handling from pipeline progression: bad records are captured with metadata (original payload, error message, timestamp, attempt count), the pipeline continues, and you can investigate and replay selectively.

## Practice

**Problem:** Your `job_postings_fact` loader crashes when encountering records with `NULL job_id`, `salary_year_avg` as negative values, or `job_posted_date` in the future. You need to load valid records immediately while capturing failures for review.

```sql
-- Main table for valid records
CREATE TABLE job_postings_fact (
    job_id INT PRIMARY KEY,
    job_title_short VARCHAR(100),
    salary_year_avg DECIMAL(10,2),
    job_work_from_home BOOLEAN,
    job_posted_date DATE,
    job_location VARCHAR(100)
);

-- Dead letter queue for poisoned messages
CREATE TABLE job_postings_dlq (
    dlq_id BIGINT PRIMARY KEY AUTO_INCREMENT,
    job_id INT,
    raw_payload JSON,
    error_message VARCHAR(500),
    error_type VARCHAR(50),
    received_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    attempt_count INT DEFAULT 1,
    resolved BOOLEAN DEFAULT FALSE
);

-- Insert with validation; failures route to DLQ
INSERT INTO job_postings_fact (job_id, job_title_short, salary_year_avg, job_work_from_home, job_posted_date, job_location)
SELECT job_id, job_title_short, salary_year_avg, job_work_from_home, job_posted_date, job_location
FROM staging_job_postings
WHERE job_id IS NOT NULL
  AND salary_year_avg > 0
  AND job_posted_date <= CURRENT_DATE;

-- Capture failures
INSERT INTO job_postings_dlq (job_id, raw_payload, error_message, error_type)
SELECT 
    job_id,
    JSON_OBJECT('title', job_title_short, 'salary', salary_year_avg, 'date', job_posted_date),
    CASE 
        WHEN job_id IS NULL THEN 'Missing job_id'
        WHEN salary_year_avg <= 0 THEN CONCAT('Invalid salary: ', salary_year_avg)
        WHEN job_posted_date > CURRENT_DATE THEN 'Future date: ' || job_posted_date
    END,
    CASE 
        WHEN job_id IS NULL THEN 'schema_violation'
        WHEN salary_year_avg <= 0 THEN 'business_rule'
        ELSE 'temporal_anomaly'
    END
FROM staging_job_postings
WHERE job_id IS NULL 
   OR salary_year_avg <= 0 
   OR job_posted_date > CURRENT_DATE;
```

## Notes

- **Don't retry blindly:** Increment `attempt_count` before replaying; set a max retry limit to avoid infinite loops on structurally broken data.
- **Capture context, not just errors:** Store the raw payload (JSON or original row) alongside the error; you'll need it to debug and reprocess.
- **Tag failure types:** Distinguish schema violations (can't proceed), business rule violations (might be correctable), and transient errors (network, timeout) so you know which to retry vs. investigate.
- **Connect to observability:** Log DLQ inserts as alerts; monitor DLQ growth as a canary for upstream data quality issues before they compound.
- **Adjacent: data quality frameworks** (dbt tests, Great Expectations), **replay mechanisms** (idempotent upserts, versioned schemas), and **schema evolution** (how to handle old records if the schema changes).
