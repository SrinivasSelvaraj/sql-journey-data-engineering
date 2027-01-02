---
date: 2027-01-02
phase: pipelines
topic: Airflow SubDAG vs TaskGroup for composition
---

# Airflow SubDAG vs TaskGroup for composition

*Pipelines and orchestration*

## Concept

SubDAGs and TaskGroups are both composition patterns in Airflow, but they handle hierarchy and execution differently. A **SubDAG** is a DAG nested inside another DAG—it creates a separate DAG object and executes its tasks through a SubDagOperator, which means the scheduler treats the entire subdag as a single task unit. A **TaskGroup** is a visual and logical grouping of tasks within a single DAG; it renders as a collapsible block in the UI but all tasks execute independently in the same DAG's context.

The practical difference matters for monitoring and failure recovery. SubDAGs can mask internal task failures—if one task inside a SubDAG fails, you often must rerun the entire SubDAG. TaskGroups expose individual task state, so you can retry a single failed task without rerunning siblings. Additionally, SubDAGs carry runtime overhead because the scheduler spawns a separate DAG run; TaskGroups are lightweight and scale better to large pipelines with 100+ tasks.

Use TaskGroups for most composition work. Reserve SubDAGs only when you genuinely need a separate DAG object (rare in modern Airflow). Breaking this distinction leads to invisible failures, unnecessary reruns, and UI confusion—your pipeline appears to fail as one black box instead of exposing which extract or transform step actually broke.

## Practice

**Problem:** You have a data pipeline that extracts job postings, validates them, deduplicates, and loads them into `job_postings_fact`. You want to group the validation and deduplication steps without losing granularity on which step failed.

```python
from airflow import DAG
from airflow.operators.python import PythonOperator
from airflow.utils.task_group import TaskGroup
from datetime import datetime

with DAG('job_postings_pipeline', start_date=datetime(2024, 1, 1)) as dag:
    
    def extract():
        # SELECT from raw job_postings table
        pass
    
    def validate_salary():
        # Flag rows where salary_year_avg is NULL or < 0
        pass
    
    def validate_location():
        # Flag rows where job_location is empty
        pass
    
    def deduplicate():
        # Remove duplicates on (job_id, job_posted_date)
        pass
    
    def load_fact():
        # INSERT INTO job_postings_fact (deduplicated, validated rows)
        pass
    
    extract_task = PythonOperator(task_id='extract', python_callable=extract)
    
    with TaskGroup('validate') as validate_group:
        validate_salary_task = PythonOperator(task_id='salary', python_callable=validate_salary)
        validate_location_task = PythonOperator(task_id='location', python_callable=validate_location)
    
    dedupe_task = PythonOperator(task_id='deduplicate', python_callable=deduplicate)
    load_task = PythonOperator(task_id='load_fact', python_callable=load_fact)
    
    extract_task >> validate_group >> dedupe_task >> load_task
```

The TaskGroup `validate` appears as one collapsible block in the UI, but if `validate.salary` fails, you can retry only that task—the rest of the DAG's state is preserved and visible.

## Notes

- **SubDAG backfill gotcha:** Backfilling a DAG with SubDAGs causes an explosion of subdag runs—each parent DAG run spawns new subdags. TaskGroups avoid this entirely because they're just task groupings, not separate DAG runs.
- **Monitoring & alerting:** TaskGroup tasks report individual status to Airflow's log; SubDAGs hide internal logs behind a wrapper task. Use TaskGroups if you need to alert on specific transformation failures (e.g., "validate.salary failed").
- **Dynamic composition:** TaskGroups support dynamic task expansion with `expand()` for map-reduce patterns; SubDAGs do not. For scaling to hundreds of similar tasks, TaskGroup + dynamic mapping is the modern approach.
- **Naming collision:** TaskGroup paths use dot notation (e.g., `validate.salary`); ensure your task_ids within a group don't collide with siblings to avoid subtle routing bugs.
- **Adjacent topics:** Explore Airflow's `@task_group` decorator (cleaner syntax), sensor waits inside groups, and XCom passing between grouped tasks to fully exploit TaskGroup composability.
