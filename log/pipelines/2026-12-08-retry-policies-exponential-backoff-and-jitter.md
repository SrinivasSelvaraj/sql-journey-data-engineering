---
date: 2026-12-08
phase: pipelines
topic: Retry policies: exponential backoff and jitter
---

# Retry policies: exponential backoff and jitter

*Pipelines and orchestration*

## Concept

Retry policies with exponential backoff and jitter are defensive patterns that handle transient failures (network timeouts, rate limits, temporary service unavailability) without overwhelming the system or wasting compute cycles. **Exponential backoff** increases the delay between retries geometrically—retry after 1s, then 2s, 4s, 8s—which gives transient services time to recover. **Jitter** adds randomness to these delays, preventing the "thundering herd" problem where many failed tasks retry simultaneously and re-trigger the same cascade failure.

Without these patterns, you get either thrashing (immediate retries that hammer a struggling service) or silent data loss (no retry at all, missing records). Data pipelines especially need this because a temporary API outage, database connection pool exhaustion, or cloud service blip can orphan entire job batches. The difference between "job_postings fact table has gaps on Tuesday" and "Tuesday's jobs were retried and loaded by Wednesday evening" is exponential backoff + jitter.

Implementation requires three parameters: *max_retries* (how many attempts), *base_delay* (starting wait in seconds), and *max_delay* (ceiling to prevent absurdly long waits). Most orchestrators (Airflow, dbt Cloud, Dagster) support this natively, but custom Python tasks need explicit retry logic. The formula is typically: `delay = min(base_delay * (2 ^ attempt) + random(0, jitter_factor), max_delay)`.

## Practice

**Problem:** Your pipeline extracts job postings from an external API that rate-limits at 100 requests/minute. During peak load on job posting days, the API returns 429 (Too Many Requests) errors randomly. Your incremental load fails partway through, leaving `job_postings_fact` stale. You need to retry failed extracts without losing data or hammering the API.

```sql
-- Solution: Staging table with retry metadata
CREATE TABLE job_postings_staging (
  job_id INT,
  job_title_short VARCHAR,
  salary_year_avg INT,
  job_work_from_home BOOLEAN,
  job_posted_date DATE,
  job_location VARCHAR,
  api_fetch_attempt INT DEFAULT 1,
  api_last_error VARCHAR,
  api_next_retry_at TIMESTAMP,
  inserted_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  CONSTRAINT pk_staging PRIMARY KEY (job_id, api_fetch_attempt)
);

-- After failed API call in Airflow task:
-- retry_delay = min(2 ** attempt_num + random_jitter, 300)
-- INSERT INTO job_postings_staging with error logged and next_retry_at calculated

-- Merge into fact table only when all retries exhausted OR successful:
MERGE INTO job_postings_fact f
USING (
  SELECT 
    job_id, job_title_short, salary_year_avg, job_work_from_home, job_posted_date, job_location
  FROM job_postings_staging
  WHERE api_fetch_attempt <= 3  -- max 3 retries
    AND (api_next_retry_at <= CURRENT_TIMESTAMP OR api_last_error IS NULL)
  QUALIFY ROW_NUMBER() OVER (PARTITION BY job_id ORDER BY api_fetch_attempt DESC) = 1
) s
ON f.job_id = s.job_id
WHEN MATCHED THEN UPDATE SET job_title_short = s.job_title_short
WHEN NOT MATCHED THEN INSERT (job_id, job_title_short, salary_year_avg, job_work_from_home, job_posted_date, job_location)
  VALUES (s.job_id, s.job_title_short, s.salary_year_avg, s.job_work_from_home, s.job_posted_date, s.job_location);
```

## Notes

- **Common mistake:** Setting jitter to 0 or using fixed delays. Without jitter, correlated task failures (e.g., 50 Airflow workers all hitting the same API after a 1-minute downtime) will synchronously retry and re-fail together. Always randomize within `[0, min(base_delay * 2^attempt, max_delay)]`.

- **Thundering herd:** When many tasks fail simultaneously and retry on the same schedule, they can amplify the original problem. Jitter spreads retries across a time window, letting the downstream service recover gracefully. This is critical for shared infrastructure (data warehouses, APIs, message queues).

- **Adjacent topics:** Circuit breakers (fail fast if a service is persistently down, don't waste retries), dead-letter queues (move permanently failed records to a holding area for manual inspection), and idempotency (ensure retry doesn't create duplicate records—critical when replaying failed transactions).

- **Revisit:** Monitor retry metrics (attempt distribution, success rate after Nth retry, total wall-clock delay) to tune `base_delay` and `max_retries`. If 90% of failures succeed on retry 2, you can lower `max_ret
