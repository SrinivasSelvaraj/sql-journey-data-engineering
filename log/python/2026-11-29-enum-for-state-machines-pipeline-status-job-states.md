---
date: 2026-11-29
phase: python
topic: Enum for state machines: pipeline status, job states
---

# Enum for state machines: pipeline status, job states

*Python for data engineering*

## Concept

Enums (Enumerations) define a fixed set of allowed values for a state or status field, making pipeline logic explicit and type-safe. In data pipelines, states like `PENDING`, `RUNNING`, `SUCCESS`, `FAILED` represent the lifecycle of jobs; without an enum, states become magic strings scattered across code, inviting typos (`FAIELD`), inconsistency, and silent failures. Python's `Enum` class lets you define these states once, validate them at runtime, and use them in type hints—so a function expecting `JobStatus` will reject invalid inputs before they corrupt your DAG or metadata store.

Enums matter most when multiple components (schedulers, monitors, logging, error handlers) reference the same states. A single typo in one file breaks assumptions elsewhere; an enum catches it at import time. Without them, you'll spend debugging time tracking why a job marked `COMPLTED` never triggers downstream tasks, or why retry logic doesn't fire because it's checking for `RETRYABLE` instead of `RETRY_PENDING`.

## Practice

**Problem:** You're building a pipeline metadata table to track job execution. You need to record job status transitions (submitted → running → succeeded/failed) and ensure queries and Python code never use invalid states.

```sql
-- Define status dimension with enum-safe values
CREATE TABLE job_runs (
    run_id BIGINT PRIMARY KEY,
    job_id INT,
    status VARCHAR(20) NOT NULL,
    started_at TIMESTAMP,
    completed_at TIMESTAMP,
    error_message TEXT,
    FOREIGN KEY (job_id) REFERENCES jobs(job_id),
    CHECK (status IN ('SUBMITTED', 'RUNNING', 'SUCCESS', 'FAILED', 'SKIPPED'))
);

-- Query: count jobs by final state
SELECT status, COUNT(*) as run_count
FROM job_runs
WHERE status IN ('SUCCESS', 'FAILED')
GROUP BY status
ORDER BY run_count DESC;
```

Pair this with a Python enum:

```python
from enum import Enum

class JobStatus(str, Enum):
    SUBMITTED = "SUBMITTED"
    RUNNING = "RUNNING"
    SUCCESS = "SUCCESS"
    FAILED = "FAILED"
    SKIPPED = "SKIPPED"

def log_job_run(run_id: int, status: JobStatus) -> None:
    # Type checker and runtime will reject JobStatus.COMPLTED or "COMPLTED"
    insert_query = "INSERT INTO job_runs (run_id, status) VALUES (%s, %s)"
    db.execute(insert_query, (run_id, status.value))
```

## Notes

- **Mistake**: Defining enums in multiple places (one in Airflow config, another in your Python module, another in the database schema). Use a single source of truth, often a shared constants module or generated from an enum definition.
- **Type hints + enums**: Use `status: JobStatus` in function signatures, not `status: str`. Mypy and IDEs catch invalid transitions before runtime.
- **String enums**: Inherit from both `str` and `Enum` so enum values serialize cleanly to JSON and SQL without manual conversion (`.value`).
- **Adjacent topics**: State machines (how transitions flow), database constraints (CHECK clauses), structured logging (always log the enum, never raw strings), and schema validation libraries like Pydantic.
- **Revisit**: How to extend enums in a backward-compatible way when pipeline requirements evolve (e.g., adding `QUARANTINED` state without breaking existing checks).
