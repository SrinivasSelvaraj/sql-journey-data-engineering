---
date: 2026-12-17
phase: streaming
topic: Deserialization errors: handling malformed records
---

# Deserialization errors: handling malformed records

*Streaming and distributed processing*

## Concept

Deserialization errors occur when a streaming system receives data in a format it cannot parse into the expected schema—corrupt JSON, missing fields, truncated records, or type mismatches. In streaming contexts, malformed records arrive continuously and unpredictably; stopping the pipeline to investigate one bad record is not an option, but silently dropping them causes data loss and hidden bugs.

Handling these errors requires a strategy: either fail fast with alerting, quarantine bad records for later inspection, or apply lenient parsing with defaults. Without explicit error handling, the pipeline either crashes (losing real-time capability) or skips records silently (breaking downstream aggregations and analyses). The choice depends on data quality contracts and business tolerance for incompleteness.

Practical reality: a third-party API changes its JSON structure, a network glitch truncates a Kafka message, or a producer misconfigures its serializer. Your job is to detect, log, and decide whether to retry, skip, or halt—not to pretend the data is clean.

## Practice

**Problem:** Job postings stream into Kafka with occasional malformed records—missing `job_id`, `salary_year_avg` as a string instead of numeric, or `job_posted_date` in unexpected format. You need to ingest into `job_postings_fact` while capturing errors for a monitoring dashboard.

```sql
-- Create a main fact table and an error quarantine table
CREATE TABLE job_postings_fact (
  job_id INT PRIMARY KEY,
  job_title_short STRING,
  salary_year_avg DECIMAL(10, 2),
  job_work_from_home BOOLEAN,
  job_posted_date DATE,
  job_location STRING
);

CREATE TABLE job_postings_errors (
  error_id STRING,
  raw_payload STRING,
  error_message STRING,
  error_timestamp TIMESTAMP,
  source_topic STRING
);

-- Streaming insert with error handling (pseudo-code for Flink/Spark Streaming)
INSERT INTO job_postings_fact
SELECT 
  CAST(job_id AS INT) as job_id,
  job_title_short,
  TRY_CAST(salary_year_avg AS DECIMAL(10, 2)) as salary_year_avg,
  CAST(job_work_from_home AS BOOLEAN) as job_work_from_home,
  TRY_CAST(job_posted_date AS DATE) as job_posted_date,
  job_location
FROM kafka_stream
WHERE job_id IS NOT NULL 
  AND TRY_CAST(salary_year_avg AS DECIMAL(10, 2)) IS NOT NULL
  AND TRY_CAST(job_posted_date AS DATE) IS NOT NULL;

-- Capture failures
INSERT INTO job_postings_errors
SELECT 
  MD5(raw_payload) as error_id,
  raw_payload,
  CONCAT('Failed to deserialize: ', error_details) as error_message,
  CURRENT_TIMESTAMP as error_timestamp,
  'job_postings_stream' as source_topic
FROM kafka_stream
WHERE job_id IS NULL 
  OR TRY_CAST(salary_year_avg AS DECIMAL(10, 2)) IS NULL
  OR TRY_CAST(job_posted_date AS DATE) IS NULL;
```

## Notes

- **Silent failures are worse than loud ones:** a NULL salary or truncated record in a downstream ML model compounds damage; alert and quarantine immediately.
- **Schema evolution matters:** versioning your Kafka messages and using tools like Protobuf or Avro with default fields prevents many deserialization errors before they happen.
- **Deadletter queues (DLQ):** separating bad records into a separate topic lets you replay and reprocess them without blocking the main pipeline; pair with monitoring to track error rates and patterns.
- **Type coercion is risky:** `TRY_CAST` returns NULL on failure, which hides problems; log the original value and reason for failure so you can root-cause upstream producer bugs.
- **Backpressure and retry logic:** decide whether to retry transient failures (network blip) vs. permanent ones (schema mismatch); exponential backoff + circuit breakers prevent cascading downstream failures.
