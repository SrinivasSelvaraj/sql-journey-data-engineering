---
date: 2026-12-19
phase: streaming
topic: Dead letter topic: handling processing failures
---

# Dead letter topic: handling processing failures

*Streaming and distributed processing*

## Concept

A dead letter topic (DLT) is a separate queue or topic that captures messages a streaming application cannot process successfully after exhausting retry attempts. When a record arrives malformed, violates schema constraints, or triggers an unrecoverable error, it is routed to the DLT instead of being dropped silently or blocking the pipeline. This separation is critical in streaming because failures are frequent and invisible—a single poison message can stall processing of thousands of downstream records if not isolated.

Without a DLT, you face a choice: fail the entire job and lose momentum, or silently discard the bad record and lose observability. Neither scales. In production, job postings might arrive with missing salary data, invalid dates, or corrupted location strings. These edge cases happen constantly at scale, and you need both a way to keep the pipeline moving *and* a way to investigate what went wrong after the fact.

The DLT serves as your audit trail and debugging ground. It preserves the original message, timestamps, error details, and retry count, allowing engineers to replay records once fixes are deployed or to build alerting around systematic failures.

## Practice

**Problem:** Your streaming job ingests job postings in real-time. Some records have `job_posted_date` values that cannot parse to DATE, or `salary_year_avg` is not numeric. The job stalls on malformed input. Build a schema and logic to route bad records to a dead letter topic while processing valid ones.

```sql
-- Main fact table for valid records
CREATE TABLE job_postings_fact (
  job_id INT PRIMARY KEY,
  job_title_short VARCHAR(100),
  salary_year_avg INT,
  job_work_from_home BOOLEAN,
  job_posted_date DATE,
  job_location VARCHAR(255),
  inserted_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Dead letter table to capture and analyze failures
CREATE TABLE job_postings_dlq (
  dlq_id BIGINT PRIMARY KEY AUTO_INCREMENT,
  job_id INT,
  job_title_short VARCHAR(100),
  salary_year_avg VARCHAR(50),  -- Keep as raw string
  job_work_from_home VARCHAR(50),
  job_posted_date VARCHAR(50),
  job_location VARCHAR(255),
  raw_payload TEXT,              -- Full original message
  error_message VARCHAR(500),    -- Why it failed
  error_type VARCHAR(100),       -- e.g., DATE_PARSE_ERROR, INVALID_SALARY
  retry_count INT DEFAULT 0,
  first_failed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  last_failed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Processing logic (pseudocode in SQL)
-- Attempt parse and insert; on failure, route to DLQ
INSERT INTO job_postings_fact 
  (job_id, job_title_short, salary_year_avg, job_work_from_home, job_posted_date, job_location)
SELECT 
  job_id, 
  job_title_short, 
  CAST(salary_year_avg AS INT),
  CAST(job_work_from_home AS BOOLEAN),
  CAST(job_posted_date AS DATE),
  job_location
FROM incoming_stream
WHERE 
  job_id IS NOT NULL
  AND job_posted_date ~ '^\d{4}-\d{2}-\d{2}$'  -- Validate date format
  AND salary_year_avg ~ '^\d+$'                -- Validate numeric salary
  AND job_location IS NOT NULL;

-- Records that fail validation go here
INSERT INTO job_postings_dlq 
  (job_id, job_title_short, salary_year_avg, job_posted_date, job_location, 
   raw_payload, error_message, error_type)
SELECT 
  job_id, job_title_short, salary_year_avg, job_posted_date, job_location,
  TO_JSON(row_to_json(*)),
  CASE 
    WHEN job_posted_date !~ '^\d{4}-\d{2}-\d{2}$' THEN 'Invalid date format'
    WHEN salary_year_avg !~ '^\d+$' THEN 'Non-numeric salary'
    WHEN job_location IS NULL THEN 'Missing location'
    ELSE 'Unknown validation error'
  END,
  CASE 
    WHEN job_posted_date !~ '^\d{4}-\d{2}-\d{2}$' THEN 'DATE_PARSE_ERROR'
    WHEN salary_year_avg !~ '^\d+$' THEN 'SALARY_TYPE_ERROR'
    WHEN job_location IS NULL THEN 'NULL_CONSTRAINT_ERROR'
  END
FROM incoming_stream
WHERE 
  job_id IS NULL
  OR job_posted_date !~ '^\d{4}-\d{2}-\d{2}$'
  OR salary_year_avg !~ '^\d+$'
  OR job
