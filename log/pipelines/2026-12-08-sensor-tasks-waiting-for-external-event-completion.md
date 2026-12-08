---
date: 2026-12-08
phase: pipelines
topic: Sensor tasks: waiting for external event completion
---

# Sensor tasks: waiting for external event completion

*Pipelines and orchestration*

## Concept

Sensor tasks wait for an external event to complete before proceeding—a file landing in S3, an API endpoint becoming available, a database table being populated, or a third-party service finishing a job. Without them, pipelines either block indefinitely on optimistic assumptions or skip dependencies entirely, causing silent data corruption downstream.

This matters because real-world data rarely arrives on your schedule. A partner's ETL might run late, a webhook might batch events, or a data lake might take hours to consolidate. A sensor makes the dependency explicit: the DAG doesn't move forward until proof arrives. It transforms "assume it happened" into "verify it happened."

Breaks without it: Downstream jobs read incomplete data. Email alerts don't fire. Business analysts build reports on yesterday's partial snapshot. The pipeline reports success but delivers garbage. Sensor tasks fail loudly when the event doesn't arrive, triggering retries and alerts instead of silent data loss.

## Practice

**Problem:** You're loading job postings into `job_postings_fact` from a third-party vendor's API. The vendor publishes a "daily_complete.json" flag file to `s3://jobs-vendor/exports/YYYY-MM-DD/daily_complete.json` once all postings for the day are ready. Your load job should only run after this file appears.

```sql
-- Pseudo-code for sensor task logic (Airflow/dbt Cloud pattern)
-- In DAG definition:

from airflow.sensors.s3_key_sensor import S3KeySensor

wait_for_vendor_export = S3KeySensor(
    task_id='wait_for_vendor_export',
    bucket_name='jobs-vendor',
    key='exports/{{ ds }}/daily_complete.json',
    aws_conn_id='aws_default',
    timeout=3600,  -- fail after 1 hour
    poke_interval=60,  -- check every 60 seconds
    mode='poke'  -- or 'reschedule' to free up worker slot
)

load_job_postings = BashOperator(
    task_id='load_job_postings',
    bash_command='''
    aws s3 cp s3://jobs-vendor/exports/{{ ds }}/ /tmp/vendor_data/ --recursive
    
    psql -h $DB_HOST -d $DB_NAME << EOF
    INSERT INTO job_postings_fact 
    (job_id, job_title_short, salary_year_avg, job_work_from_home, job_posted_date, job_location)
    SELECT 
        id, 
        title_short, 
        salary_avg, 
        is_remote, 
        posted_at::DATE,
        location
    FROM json_populate_recordset(
        null::job_postings_fact,
        pg_read_file('/tmp/vendor_data/postings.json')::jsonb
    )
    ON CONFLICT (job_id) DO UPDATE SET
        salary_year_avg = EXCLUDED.salary_year_avg,
        job_posted_date = EXCLUDED.job_posted_date;
    EOF
    '''
)

wait_for_vendor_export >> load_job_postings
```

## Notes

- **Timeout is mandatory.** Set `timeout` to something sane (1–2 hours max). Otherwise sensor tasks hang forever and lock up workers. Alert on timeout, don't retry silently.
- **Poke vs. reschedule modes.** Poke mode holds a worker slot checking repeatedly (wastes resources). Reschedule mode releases the slot and re-queues the task (better for long waits). Use reschedule for external events that take hours.
- **Idempotency matters.** The load task must handle re-runs: use `ON CONFLICT DO UPDATE` or partition logic so loading the same day twice doesn't double-count. Sensors are great but pipelines still fail downstream; your load must be replayable.
- **Connect to observability.** Log which file/event the sensor is waiting for, the expected arrival time, and retry count. When things go wrong at 2 AM, you need breadcrumbs pointing to whether the vendor's export failed or your sensor timeout was too short.
- **Related concepts:** retry policies, SLA alerts, dead letter queues for events that don't arrive, and backfill logic (sensors complicate historical reruns; consider a bypass flag for backfills).
