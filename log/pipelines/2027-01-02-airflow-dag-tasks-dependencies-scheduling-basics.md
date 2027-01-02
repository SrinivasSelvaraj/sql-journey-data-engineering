---
date: 2027-01-02
phase: pipelines
topic: Airflow DAG: tasks, dependencies, scheduling basics
---

# Airflow DAG: tasks, dependencies, scheduling basics

*Pipelines and orchestration*

## Concept

A DAG (Directed Acyclic Graph) is Airflow's blueprint for a workflow—it defines *what* tasks run, *when* they run, and *which tasks must finish before others start*. Each task is a unit of work (SQL query, Python script, file transfer); dependencies link them into a graph where edges point from upstream to downstream. Without explicit dependencies, Airflow treats tasks as independent and runs them in parallel, risking data inconsistency (e.g., loading raw data and transforming it simultaneously). Scheduling determines *when* the entire DAG executes—via cron expressions, intervals, or triggers—and is critical for orchestrating hourly ETLs, nightly batch jobs, or event-driven pipelines.

Dependencies matter because pipelines must respect logical order: you cannot aggregate salary data before the raw job postings land in the warehouse. When dependencies are missing or misconfigured, downstream tasks fail silently (using stale data) or loudly (crashing on missing tables), making debugging painful. Scheduling poorly (e.g., running transformation before ingestion completes) causes cascading failures across dependent systems.

## Practice

**Problem:** You need to build a daily pipeline that (1) ingests job postings from an API into a staging table, (2) deduplicates and cleans the data, (3) loads it into `job_postings_fact`, and (4) computes job title salary statistics. Write the DAG structure and a sample task that shows dependency.

```python
from airflow import DAG
from airflow.operators.python import PythonOperator
from airflow.operators.bash import BashOperator
from datetime import datetime, timedelta

default_args = {
    'owner': 'data_eng',
    'retries': 2,
    'retry_delay': timedelta(minutes=5),
}

dag = DAG(
    'job_postings_etl',
    default_args=default_args,
    schedule_interval='0 2 * * *',  # daily at 2 AM UTC
    start_date=datetime(2024, 1, 1),
    catchup=False,
)

# Task 1: Ingest raw data
ingest_task = BashOperator(
    task_id='ingest_job_postings',
    bash_command='python /opt/scripts/fetch_api.py > /tmp/jobs_raw.csv',
    dag=dag,
)

# Task 2: Clean & deduplicate
clean_task = BashOperator(
    task_id='clean_deduplicate',
    bash_command='''
    psql -d warehouse -c "
    DELETE FROM job_postings_staging
    WHERE job_posted_date = CURRENT_DATE;
    
    COPY job_postings_staging FROM '/tmp/jobs_raw.csv' WITH (FORMAT csv);
    DELETE FROM job_postings_staging
    WHERE job_id IN (
        SELECT job_id FROM job_postings_fact 
        WHERE job_posted_date = CURRENT_DATE
    );
    "
    ''',
    dag=dag,
)

# Task 3: Load fact table
load_task = BashOperator(
    task_id='load_fact_table',
    bash_command='''
    psql -d warehouse -c "
    INSERT INTO job_postings_fact (job_id, job_title_short, salary_year_avg, 
                                    job_work_from_home, job_posted_date, job_location)
    SELECT DISTINCT job_id, job_title_short, salary_year_avg, 
                    job_work_from_home, job_posted_date, job_location
    FROM job_postings_staging
    WHERE job_posted_date = CURRENT_DATE
    ON CONFLICT (job_id) DO NOTHING;
    "
    ''',
    dag=dag,
)

# Task 4: Compute salary stats
stats_task = BashOperator(
    task_id='compute_salary_stats',
    bash_command='''
    psql -d warehouse -c "
    INSERT INTO job_title_salary_stats (job_title_short, avg_salary, job_count, computed_date)
    SELECT job_title_short, AVG(salary_year_avg), COUNT(*), CURRENT_DATE
    FROM job_postings_fact
    WHERE job_posted_date = CURRENT_DATE
    GROUP BY job_title_short
    ON CONFLICT (job_title_short, computed_date) DO UPDATE SET avg_salary = EXCLUDED.avg_salary;
    "
    ''',
    dag=dag,
)

# Define dependencies
ingest_task >> clean_task >> load_task >> stats_task
```

## Notes

- **Mistake: Circular dependencies.** If Task A depends on B and B depends on A, Airflow rejects the DAG at parse time. Always verify your `>>` chains form an acyclic graph.
- **Mistake: No retry logic.** Network blips cause API calls to fail; set `ret
