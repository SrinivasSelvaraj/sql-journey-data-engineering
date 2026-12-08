---
date: 2026-12-08
phase: pipelines
topic: Dynamic DAG generation: data-driven pipeline creation
---

# Dynamic DAG generation: data-driven pipeline creation

*Pipelines and orchestration*

## Concept

Dynamic DAG generation means writing code that *constructs* your directed acyclic graph (DAG) at runtime based on external data—config files, metadata tables, API responses—rather than hardcoding every task and dependency. Instead of manually defining 50 similar copy tasks, you query a source system catalog, loop through it, and programmatically instantiate task objects with the right parameters.

This matters when your workload is data-driven: you have hundreds of tables to ingest, dozens of similar transformations, or schemas that evolve frequently. Without dynamic DAGs, you either (1) hardcode everything and spend weeks updating when sources change, or (2) ignore new data and lose coverage. Static DAGs break the promise that your orchestrator is *self-service*—new stakeholders can't add sources without touching airflow code.

The core risk is *opacity*: if your DAG generates 200 tasks from a loop, debuggers see a wall of `task_001`, `task_002`, etc. with no clear lineage. You also risk runaway task creation (querying a buggy source spins up 10,000 tasks) and circular logic (task naming or dependencies depend on other tasks' outputs, violating DAG acyclicity).

## Practice

**Problem:** You need to load job posting data for each work-from-home status separately into staging tables, then merge them into the fact table. Rather than write three nearly-identical ingestion tasks, generate them dynamically based on the boolean values present in the source.

```sql
-- Metadata table: which work-from-home statuses exist and need their own pipeline?
CREATE TABLE etl_config.job_posting_load_specs AS
SELECT DISTINCT 
  job_work_from_home,
  CONCAT('stg_job_postings_', CASE WHEN job_work_from_home THEN 'remote' ELSE 'onsite' END) AS staging_table_name,
  CASE WHEN job_work_from_home THEN 'remote' ELSE 'onsite' END AS load_key
FROM job_postings_fact
WHERE job_posted_date >= CURRENT_DATE - INTERVAL 7 DAY;

-- Python code (Airflow) that queries this and generates tasks:
from airflow.models import DAG
from airflow.operators.postgres_operator import PostgresOperator
import pandas as pd

with DAG('dynamic_job_postings_load', ...) as dag:
  
  # Query metadata at DAG parse time
  metadata = pd.read_sql(
    "SELECT load_key, staging_table_name FROM etl_config.job_posting_load_specs",
    conn
  )
  
  tasks = {}
  for _, row in metadata.iterrows():
    load_key = row['load_key']
    staging_table = row['staging_table_name']
    
    # Dynamically create extraction task
    tasks[f'extract_{load_key}'] = PostgresOperator(
      task_id=f'extract_{load_key}',
      sql=f"""
        INSERT INTO {staging_table}
        SELECT job_id, job_title_short, salary_year_avg, job_work_from_home, 
               job_posted_date, job_location
        FROM job_postings_fact
        WHERE job_work_from_home = {'true' if load_key == 'remote' else 'false'}
          AND job_posted_date >= CURRENT_DATE - INTERVAL 7 DAY
      """,
      postgres_conn_id='source_db'
    )
  
  # Merge task (depends on all extraction tasks)
  merge = PostgresOperator(
    task_id='merge_postings',
    sql="""
      TRUNCATE job_postings_fact;
      INSERT INTO job_postings_fact
      SELECT * FROM stg_job_postings_remote
      UNION ALL
      SELECT * FROM stg_job_postings_onsite;
    """
  )
  
  for task in tasks.values():
    task >> merge
```

## Notes

- **Naming clarity is non-negotiable.** Use meaningful suffixes (`extract_remote`, not `extract_1`) tied to the metadata row; log the config row alongside task creation so reviewers trace where tasks came from.
- **Parse-time vs. runtime pitfall:** DAG generation happens at parse time (every scheduler heartbeat). If your metadata query is slow or returns millions of rows, you'll choke the scheduler. Query only essentials; cache if needed.
- **This connects to:** task groups (organize dynamic tasks into visual folders in UI), branching (use `BranchOperator` to conditionally execute subsets), and macro/template expansion (Jinja-based alternatives for simpler cases).
- **Failure modes to test:** what happens if metadata table is empty? If a stage table doesn't exist? If a load_key contains special characters? Build guards: validate row count, pre-create tables, sanitize identifiers.
- **Revisit:** lineage tracking and observability—external tools (data catalogs, metadata stores) should know these tasks exist even if
