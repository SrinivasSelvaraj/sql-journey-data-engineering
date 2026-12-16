---
date: 2026-12-16
phase: streaming
topic: Side outputs: routing discarded or error events
---

# Side outputs: routing discarded or error events

*Streaming and distributed processing*

## Concept

Side outputs are secondary output streams in a streaming pipeline that capture events filtered out during main processing—typically validation failures, schema mismatches, or records that don't meet business logic criteria. Rather than discarding or logging errors passively, side outputs make error data first-class: they become queryable, monitorable streams that feed into separate sinks (dead-letter queues, error tables, alerting systems).

Without side outputs, debugging production pipelines becomes reactive guesswork. A job posting with a null salary silently disappears; you notice metrics are off hours later. With side outputs, every rejected record lands in a traceable location with the reason for rejection attached, enabling both immediate alerting and post-hoc analysis of data quality issues.

Side outputs matter most when your pipeline has strict quality gates or when downstream consumers cannot tolerate malformed data. They're essential in financial, healthcare, and recruiting domains where compliance audits require proof of what was rejected and why.

## Practice

**Problem:** A streaming job posting ingestion pipeline must reject records with missing salary data or invalid location codes, but you need to track *why* each record failed so the data team can fix upstream issues.

```sql
-- Main processing: only valid job postings
INSERT INTO job_postings_fact
SELECT 
  job_id,
  job_title_short,
  salary_year_avg,
  job_work_from_home,
  job_posted_date,
  job_location
FROM raw_job_postings
WHERE salary_year_avg IS NOT NULL
  AND job_location IN (SELECT location_code FROM valid_locations)
  AND job_posted_date = CURRENT_DATE;

-- Side output: rejected records with rejection reason
INSERT INTO job_postings_rejected
SELECT 
  job_id,
  job_title_short,
  salary_year_avg,
  job_location,
  job_posted_date,
  CASE 
    WHEN salary_year_avg IS NULL THEN 'missing_salary'
    WHEN job_location NOT IN (SELECT location_code FROM valid_locations) THEN 'invalid_location'
    WHEN job_posted_date != CURRENT_DATE THEN 'stale_posting'
  END as rejection_reason,
  CURRENT_TIMESTAMP as rejected_at
FROM raw_job_postings
WHERE salary_year_avg IS NULL
   OR job_location NOT IN (SELECT location_code FROM valid_locations)
   OR job_posted_date != CURRENT_DATE;
```

## Notes

- **Don't swallow rejection reasons**: Always tag rejected events with *why* they were rejected; a timestamp and record ID alone won't help investigators fix upstream data quality.
- **Side outputs ≠ logging**: Logs are write-once and often sampled; side outputs are structured data you can query, aggregate, and alert on. Treat them as data products.
- **Connect to data quality frameworks**: Side outputs feed naturally into data observability platforms (Great Expectations, Monte Carlo) that track rejection rates and anomalies over time.
- **Backpressure and retry logic**: Decide upfront: do rejected records go to dead-letter queues for replay, or are they final? Unbounded retries on side outputs can cascade failures.
- **Schema versioning matters**: As your main table schema evolves, side output schemas must track both the rejected payload *and* the reason code—use versioned schemas to avoid confusion.
