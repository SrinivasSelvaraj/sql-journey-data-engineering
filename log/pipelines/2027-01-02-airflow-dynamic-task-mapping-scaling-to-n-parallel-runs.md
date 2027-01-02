---
date: 2027-01-02
phase: pipelines
topic: Airflow dynamic task mapping: scaling to N parallel runs
---

# Airflow dynamic task mapping: scaling to N parallel runs

*Pipelines and orchestration*

## Concept

Dynamic task mapping in Airflow allows you to generate a variable number of parallel task instances from a single task definition, using the `expand()` method. Instead of hardcoding 10 tasks or writing loops, you declare *what* to map over (a list of job IDs, file paths, date ranges) and Airflow creates one task per item at runtime. This is essential when the parallelism degree is unknown until the DAG runs—common in data pipelines where ingestion scope, partition counts, or upstream cardinality vary.

Without dynamic mapping, you either hardcode fixed task counts (inflexible, wasteful) or use SubDAGs with manual looping (verbose, harder to monitor). Dynamic mapping makes your DAG definition concise and your execution graph transparent: each mapped task appears as a distinct node in the UI, retryable individually, with clear lineage. The mapped task's context (`task.map_index`, XCom pull by index) lets you route data correctly without manual bookkeeping.

It matters most when you're processing variable-sized batches, multi-tenant datasets, or discovery-driven workflows. Without it, you either over-provision static tasks or lose visibility and fault isolation.

## Practice

**Problem:** You need to load job posting data incrementally by date range. Some days have 1,000 records, others 50,000. You want to parallelize ingest by day, but your start and end dates are DAG parameters, so the number of tasks is unknown until runtime.

```sql
-- Generate the list of dates to process (done in a task, passed to map)
WITH date_range AS (
  SELECT DATE_ADD('{{ params.start_date }}', INTERVAL seq DAY) as process_date
  FROM (SELECT ROW_NUMBER() OVER () - 1 as seq 
        FROM INFORMATION_SCHEMA.COLUMNS LIMIT 1000) -- generates enough rows
  WHERE DATE_ADD('{{ params.start_date }}', INTERVAL seq DAY) <= '{{ params.end_date }}'
)
SELECT process_date FROM date_range ORDER BY process_date;

-- Then, in the mapped task, ingest one day at a time:
INSERT INTO job_postings_fact (job_id, job_title_short, salary_year_avg, job_work_from_home, job_posted_date, job_location)
SELECT DISTINCT
  job_id,
  job_title_short,
  salary_year_avg,
  job_work_from_home,
  job_posted_date,
  job_location
FROM raw_job_postings
WHERE DATE(job_posted_date) = '{{ ti.xcom_pull(task_ids="generate_dates")[ti.map_index] }}'
  AND job_id NOT IN (SELECT job_id FROM job_postings_fact WHERE DATE(job_posted_date) = '{{ ti.xcom_pull(task_ids="generate_dates")[ti.map_index] }}')
```

Python DAG structure:
```python
with DAG('dynamic_job_ingest', params={'start_date': '2024-01-01', 'end_date': '2024-01-31'}) as dag:
    dates = BranchPythonOperator(task_id='generate_dates', python_callable=generate_date_list)
    ingest = SQLExecuteQueryOperator.partial(
        task_id='ingest_day',
        sql='-- query above --',
        conn_id='warehouse'
    ).expand_kwargs(dates.output)  # or .expand(process_date=dates.output)
```

## Notes

- **Map index gotchas:** Use `ti.map_index` to reference the current iteration, not loop variables. XCom pulls must include the index to retrieve the correct input for each mapped task.
- **Failure modes:** If your upstream task (the one generating the list) fails, no mapped tasks run—design your date/partition generation to fail loudly and idempotently.
- **Adjacent topics:** Ties directly to task dependencies and sensor design; review `external_task_sensor` for cross-DAG coordination and `partial()` for task factory patterns.
- **Monitoring:** Mapped tasks clutter the DAG graph if you have hundreds of instances—use task groups and filtering in the UI; logs and retries still work per-task.
- **Revisit:** Explore `@task.branch` combined with mapping for conditional parallelism, and `pool` constraints to avoid resource exhaustion when map count is high.
