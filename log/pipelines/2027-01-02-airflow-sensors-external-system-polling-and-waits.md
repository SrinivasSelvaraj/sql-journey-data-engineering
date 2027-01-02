---
date: 2027-01-02
phase: pipelines
topic: Airflow sensors: external system polling and waits
---

# Airflow sensors: external system polling and waits

*Pipelines and orchestration*

## Concept

Airflow sensors are tasks that poll external systems until a condition is met, then trigger downstream work. They're essential when your DAG depends on external events—a file landing in S3, a database table being updated, an API becoming available, or a third-party process completing. Without sensors, you either hard-code sleeps (fragile, wasteful), trigger manually (defeats automation), or fail loudly and require human intervention.

Sensors matter because they decouple your pipeline from external timings. Instead of your DAG failing when data hasn't arrived, a sensor waits intelligently, respecting retry logic and resource constraints. They're how you build pipelines that fail loudly when *real* problems occur (the file never arrives after max retries) while absorbing normal delays gracefully.

Common sensor types: `FileSensor` (waits for file in filesystem/S3), `SqlSensor` (polls a query result), `ExternalTaskSensor` (waits for another Airflow task), `HttpSensor` (polls an HTTP endpoint), `TimeSensor` (waits until a specific time). The key is choosing the right sensor and tuning `poke_interval` (how often to check) and `timeout` (how long to wait) so your pipeline responds quickly to real events but doesn't waste resources hammering a slow system.

## Practice

**Problem:** You're loading job postings from an external API that publishes a daily summary file to S3 at `s3://job-data/postings/{date}/summary.parquet`. Your downstream task should parse this file and insert into `job_postings_fact`, but the file often arrives 30–120 minutes after midnight. You need to wait for it without blocking resources or failing prematurely.

```sql
-- Airflow DAG structure (pseudo-Python showing sensor + task)
-- 1. Sensor waits for the file
wait_for_job_postings = S3KeySensor(
    task_id='wait_for_job_postings',
    bucket_name='job-data',
    key='postings/{{ ds }}/summary.parquet',
    poke_interval=60,           -- check every 60 seconds
    timeout=3600,               -- fail after 1 hour
    mode='poke'                 -- use 'reschedule' for long waits
)

-- 2. Task loads and inserts
load_job_postings = PythonOperator(
    task_id='load_job_postings',
    python_callable=load_to_fact,
    op_kwargs={'date': '{{ ds }}'}
)

-- 3. SQL executed inside load_to_fact
INSERT INTO job_postings_fact 
  (job_id, job_title_short, salary_year_avg, job_work_from_home, job_posted_date, job_location)
SELECT 
  md5(concat(job_title, job_location, posted_at))::VARCHAR AS job_id,
  job_title AS job_title_short,
  salary::DECIMAL AS salary_year_avg,
  remote::BOOLEAN AS job_work_from_home,
  posted_at::DATE AS job_posted_date,
  job_location
FROM read_parquet('s3://job-data/postings/{{ ds }}/summary.parquet')
WHERE salary IS NOT NULL
  AND job_title IS NOT NULL;
```

The sensor ensures the file exists before the loader runs; if it doesn't appear within 1 hour, the DAG fails loudly with a clear error message, not a silent NULL result.

## Notes

- **Poke vs. reschedule mode:** `poke` keeps the worker slot occupied; `reschedule` frees it between checks. For sensors with long timeouts (hours), always use `reschedule` to avoid resource starvation.
- **Timeout and retry settings matter:** A 5-minute timeout on a file that takes 2 hours to arrive will fail every time. Set `timeout` conservatively; combine it with DAG-level `retries` so transient failures don't cascade.
- **Sensor → exponential backoff:** Use `poke_interval` strategically. Early checks (every 30s) catch fast arrivals; exponential backoff libraries (like `airflow.utils.decorators.poke_mode_only`) scale politely.
- **Adjacent: ExternalTaskSensor and cross-DAG dependencies.** If you depend on *another Airflow task* rather than an external file, use `ExternalTaskSensor`; it's lighter-weight than polling a database or filesystem.
- **Anti-pattern: using sensors for orchestration logic.** Sensors detect *events*, not apply business rules. If you need conditional branching ("file arrived, but is it valid?"), use a separate task after the sensor succeeds; sensors should be simple, idempotent waits.
