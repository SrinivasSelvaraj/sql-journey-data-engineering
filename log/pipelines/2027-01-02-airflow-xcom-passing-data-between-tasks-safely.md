---
date: 2027-01-02
phase: pipelines
topic: Airflow XCom: passing data between tasks safely
---

# Airflow XCom: passing data between tasks safely

*Pipelines and orchestration*

## Concept

XCom (cross-communication) is Airflow's mechanism for passing data between tasks without writing to persistent storage. Each task can push data (typically JSON-serializable objects, strings, or numbers) that downstream tasks retrieve via a task_id reference. This matters because it eliminates manual file I/O boilerplate and keeps intermediate results tied to execution context—if a DAG run fails and reruns, XCom automatically isolates old data from new attempts.

The risk without XCom: tasks either duplicate work by re-querying upstream results, or they write temporary files that collide when retries occur. For example, if Task A extracts 100k rows and Task B needs to filter them, without XCom you'd either re-extract in Task B (wasteful) or write a temp file that gets overwritten on retry (data corruption). XCom solves this by storing outputs in Airflow's metadata database, keyed by DAG run_id and task_id.

XCom works best for moderate data volumes (kilobytes to tens of megabytes). For gigabyte-scale data, treat XCom as a *reference* layer—push a file path or query, not the full dataset. Always deserialize with error handling, since XCom pulls from the network and serialization can fail.

## Practice

**Problem:** Task A filters job postings to only remote roles with salary > $100k, returning a list of job_ids. Task B needs these job_ids to enrich them with additional metadata. Without XCom, Task B must re-run the filter logic or assume a hard-coded temp file exists.

```sql
-- Task A: extract_remote_high_salary
SELECT job_id 
FROM job_postings_fact 
WHERE job_work_from_home = true 
  AND salary_year_avg > 100000
-- Python: context['task_instance'].xcom_push(key='remote_job_ids', value=result)

-- Task B: enrich_remote_jobs (pseudo-code)
-- remote_ids = context['task_instance'].xcom_pull(task_ids='extract_remote_high_salary', key='remote_job_ids')
SELECT job_id, job_title_short, salary_year_avg, job_location
FROM job_postings_fact
WHERE job_id IN (remote_ids)  -- passed via XCom, not re-queried
```

## Notes

- **Serialization limits:** XCom defaults to pickling; large objects or custom classes may fail. Always test with actual data volumes. For safety, convert to JSON-compatible types (dicts, lists, primitives).
- **No cleanup by default:** XCom records persist for every run. Set `max_xcom_size` and configure cleanup policies to avoid metadata bloat in long-running DAGs.
- **Task dependencies matter:** XCom doesn't replace explicit `set_downstream()` edges. The DAG must declare that Task B depends on Task A, otherwise Airflow won't guarantee execution order even if B pulls XCom.
- **Context is run-specific:** Each DAG run has isolated XCom storage. Failed reruns don't see XCom from previous attempts—this is a feature for idempotency, not a bug.
- **Adjacent: sensor tasks & branching:** XCom pairs well with sensors (which push true/false to trigger conditionals) and `BranchPythonOperator` (which reads XCom to choose downstream path).
