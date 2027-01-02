---
date: 2027-01-02
phase: pipelines
topic: Airflow SLAs: monitoring task latency and breaches
---

# Airflow SLAs: monitoring task latency and breaches

*Pipelines and orchestration*

## Concept

An SLA (Service Level Agreement) in Airflow defines the maximum acceptable time a task or DAG should take to complete. When a task exceeds its SLA, Airflow marks it as breached and can trigger alerts, callbacks, or escalations—critical for catching silent failures and cascading delays in production pipelines. SLAs matter most in data platforms serving real-time dashboards, ML pipelines with strict training windows, or reporting systems where stakeholders depend on timeliness guarantees.

Without SLAs, slow tasks go unnoticed until downstream consumers complain. A task that gradually degrades from 5 minutes to 45 minutes will fail silently; SLAs catch this the moment it breaches the threshold. They're the difference between "data is late" (which everyone discovers too late) and "data *will be* late" (which you catch and remediate proactively).

Configure SLAs via `sla` parameter on tasks or DAGs, combined with `sla_miss_callback` to define response logic. Use `sla_miss_callback` to send Slack alerts, create incident tickets, or auto-trigger remediation. Monitor breaches in Airflow UI and through structured logging to identify bottlenecks—often revealing inefficient SQL, resource constraints, or upstream dependencies.

## Practice

**Problem:** The `job_postings_fact` daily refresh task typically completes in 8 minutes but occasionally breaks 20 minutes when salary data transformations run slowly. Set an SLA of 12 minutes and log all breaches to a monitoring table for analysis.

```sql
-- In your DAG Python file:
from datetime import timedelta
from airflow.utils.state import DagState

def log_sla_breach(**context):
    task_instance = context['task_instance']
    import logging
    logger = logging.getLogger(__name__)
    logger.error(f"Task {task_instance.task_id} breached SLA in DAG {context['dag'].dag_id}")
    
    # Insert breach record into monitoring table
    # INSERT INTO pipeline_sla_breaches 
    # (dag_id, task_id, expected_duration, actual_duration, breach_timestamp)
    # VALUES (...)

# In your DAG definition:
refresh_job_postings = PythonOperator(
    task_id='refresh_job_postings_fact',
    python_callable=run_refresh_sql,
    sla=timedelta(minutes=12),
    sla_miss_callback=log_sla_breach,
    dag=dag
)
```

## Notes

- **SLA vs. timeout:** SLA alerts on lateness; `execution_timeout` hard-stops the task. Use both—SLA for "this is slower than acceptable," timeout for "this is hung."
- **Granularity matters:** Set SLAs conservatively at first (use P95 of historical durations), then tighten after establishing baseline. Too-tight SLAs trigger alert fatigue; too-loose ones miss real problems.
- **Root cause analysis:** When breaches spike, correlate with data volume (check `job_postings_fact` row counts), resource availability (CPU/memory pressure), or upstream delays. SLA breaches are symptoms; logs are diagnosis.
- **Cascading delays:** An SLA miss on `refresh_job_postings_fact` cascades to downstream dashboards and ML training jobs. Monitor end-to-end latency, not just task-level SLAs.
- **Adjacent tools:** Combine with data freshness checks, partitioning strategies (backfill only changed `job_posted_date` ranges), and query optimization to *prevent* breaches rather than just alerting on them.
