---
date: 2027-01-02
phase: pipelines
topic: Airflow operators: PythonOperator, BashOperator, task variety
---

# Airflow operators: PythonOperator, BashOperator, task variety

*Pipelines and orchestration*

## Concept

Airflow operators are the individual task units that execute work in a DAG—each operator defines *what* gets done and *how*. **PythonOperator** lets you run arbitrary Python code (data transformations, API calls, validation logic), while **BashOperator** executes shell commands (dbt runs, file operations, external scripts). Choosing the right operator for each task matters because it determines error surface area, retry behavior, and observability.

Task variety—mixing operators strategically—is how you build resilient pipelines. A pipeline that only uses Python is tightly coupled to one runtime; one that mixes Python for complex logic, Bash for dbt, and sensor operators for waiting creates loose coupling and clearer intent. Without deliberate operator selection, you end up with monolithic tasks that fail opaquely, make debugging harder, and don't rerun safely when external dependencies (databases, APIs, file systems) flake.

The key: fail loudly (let errors propagate, don't swallow exceptions), rerun safely (use idempotent tasks and clear retries), and explain themselves (log intent, use meaningful task names and docstrings, catch and log actual failure reasons).

## Practice

**Problem:** You need to load job postings from an API, validate that salary_year_avg is not null for work-from-home roles, transform the data, and load it into the fact table. If validation fails, the entire pipeline should stop and alert. If the load fails midway, you want to restart from the transform step without re-fetching.

```python
from airflow import DAG
from airflow.operators.python import PythonOperator
from airflow.operators.bash import BashOperator
from airflow.exceptions import AirflowException
from datetime import datetime
import pandas as pd

def fetch_job_postings(**context):
    # Fetch from API, save to temp location
    df = pd.read_json("https://api.example.com/jobs")
    df.to_parquet("/tmp/raw_jobs.parquet")
    context['task_instance'].xcom_push(key='row_count', value=len(df))

def validate_job_postings(**context):
    # Fail loudly on validation error
    df = pd.read_parquet("/tmp/raw_jobs.parquet")
    invalid = df[(df['job_work_from_home'] == True) & (df['salary_year_avg'].isna())]
    if len(invalid) > 0:
        raise AirflowException(
            f"Validation failed: {len(invalid)} remote roles missing salary. Pipeline halted."
        )
    context['task_instance'].xcom_push(key='validated_rows', value=len(df))

def transform_job_postings(**context):
    df = pd.read_parquet("/tmp/raw_jobs.parquet")
    df['job_posted_date'] = pd.to_datetime(df['job_posted_date'])
    df = df[['job_id', 'job_title_short', 'salary_year_avg', 'job_work_from_home', 'job_posted_date', 'job_location']]
    df.to_parquet("/tmp/transformed_jobs.parquet", index=False)

with DAG('job_postings_pipeline', start_date=datetime(2024, 1, 1), catchup=False) as dag:
    fetch = PythonOperator(task_id='fetch_job_postings', python_callable=fetch_job_postings)
    validate = PythonOperator(task_id='validate_job_postings', python_callable=validate_job_postings)
    transform = PythonOperator(task_id='transform_job_postings', python_callable=transform_job_postings)
    load = BashOperator(
        task_id='load_to_warehouse',
        bash_command='psql -d analytics -c "COPY job_postings_fact FROM /tmp/transformed_jobs.parquet;"'
    )
    
    fetch >> validate >> transform >> load
```

## Notes

- **Idempotency is non-negotiable**: each task should produce the same result if run twice with the same input. Use temp files with predictable names, not timestamps; design SQL loads as UPSERT not INSERT. This is how reruns stay safe.

- **Avoid the monolith trap**: one giant PythonOperator doing fetch + validate + transform + load means one failure point and opaque debugging. Split into single-responsibility tasks; use XCom to pass metadata between them.

- **Bash operators need defensive scripting**: always set `bash_command='set -e'` at the start to exit on first error, log explicitly, and test the shell command outside Airflow first. Bash's silent failures are a common rerun killer.

- **Task naming and docstrings matter**: future you (and your on-call rotation) will read task logs, not code. Name tasks with active verbs (`validate_job_postings`, not `step_2`). Add docstrings explaining expected inputs/outputs and why it might
