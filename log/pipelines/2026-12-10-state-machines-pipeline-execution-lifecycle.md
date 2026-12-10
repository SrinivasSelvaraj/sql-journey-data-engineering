---
date: 2026-12-10
phase: pipelines
topic: State machines: pipeline execution lifecycle
---

# State machines: pipeline execution lifecycle

*Pipelines and orchestration*

## Concept

A state machine for pipeline execution models each step of a data workflow as a discrete state with explicit transitions, entry/exit conditions, and allowed paths forward. Rather than a linear sequence of tasks, this approach treats failures, retries, and skips as first-class state transitions. Each state captures: *what is happening now*, *what triggered arrival here*, and *what can happen next*. This matters because production pipelines encounter transient failures, partial loads, schema mismatches, and manual interventions—and without explicit state tracking, you can't reliably answer "what actually happened?" or "is it safe to retry?". Without state machines, pipelines silently corrupt state, retry at the wrong granularity, or leave intermediate artifacts orphaned.

State machines also enforce *idempotency by design*. If a task re-enters its own state (e.g., after a retry), the state machine can recognize it and either skip redundant work or validate that the output hasn't changed. This separates *logical retry* (try the task again) from *resume* (pick up where we left off with what we already have). In orchestration tools like Airflow, dbt, or custom frameworks, explicit states also emit observability signals—you know *why* a step ran, not just *that* it ran.

## Practice

**Problem:** You load daily job postings into `job_postings_fact`, but the upstream API occasionally drops records mid-request. Your pipeline must distinguish between "task crashed before writing anything" (safe to retry), "task wrote partial data and crashed" (needs rollback + retry), and "task succeeded but validation failed" (investigate before retry). Design a state machine that handles these three failure modes and auto-recovers appropriately.

```sql
-- State tracking table for the job_postings pipeline
CREATE TABLE pipeline_state_log (
  run_id STRING,
  state STRING,          -- e.g., 'EXTRACT_START', 'EXTRACT_COMPLETE', 'LOAD_START', 'LOAD_COMPLETE', 'VALIDATE_PASS', 'VALIDATE_FAIL', 'ROLLBACK'
  checkpoint_time TIMESTAMP,
  record_count INT,
  error_msg STRING,
  idempotency_key STRING  -- hash of run params to detect duplicates
);

-- Example: safe retry logic using state machine
-- State: EXTRACT_START → EXTRACT_COMPLETE (or EXTRACT_FAIL)
INSERT INTO pipeline_state_log 
SELECT 
  'daily_jobs_2025_01_15' as run_id,
  'EXTRACT_START' as state,
  CURRENT_TIMESTAMP() as checkpoint_time,
  NULL as record_count,
  NULL as error_msg,
  MD5('daily_jobs_2025_01_15') as idempotency_key
WHERE NOT EXISTS (
  SELECT 1 FROM pipeline_state_log 
  WHERE run_id = 'daily_jobs_2025_01_15' 
    AND state IN ('EXTRACT_COMPLETE', 'LOAD_COMPLETE')
);

-- After extraction succeeds:
INSERT INTO pipeline_state_log 
SELECT 'daily_jobs_2025_01_15', 'EXTRACT_COMPLETE', CURRENT_TIMESTAMP(), COUNT(*), NULL, MD5('daily_jobs_2025_01_15')
FROM (SELECT job_id FROM staging_job_postings WHERE load_date = '2025-01-15');

-- Load only if extraction succeeded and load hasn't been attempted:
INSERT INTO job_postings_fact
SELECT * FROM staging_job_postings
WHERE load_date = '2025-01-15'
  AND EXISTS (
    SELECT 1 FROM pipeline_state_log 
    WHERE run_id = 'daily_jobs_2025_01_15' 
      AND state = 'EXTRACT_COMPLETE'
      AND checkpoint_time > CURRENT_TIMESTAMP() - INTERVAL 1 HOUR
  )
  AND NOT EXISTS (
    SELECT 1 FROM pipeline_state_log 
    WHERE run_id = 'daily_jobs_2025_01_15' 
      AND state IN ('LOAD_START', 'LOAD_COMPLETE')
  );
```

## Notes

- **Idempotency keys prevent replay bugs:** Generate a deterministic hash of input parameters (date, source, version) so reruns with identical inputs don't duplicate writes. Store it in state logs for audit trails.
- **State transitions are documentation:** A state machine's allowed transitions (e.g., LOAD_START → LOAD_COMPLETE *or* LOAD_FAIL, never back to EXTRACT_START) encode business rules and become your contract for safe reruns.
- **Connect to: backpressure and circuit breakers.** When a downstream system fails validation, the state machine halts and prevents the next job from starting—a simple but powerful form of feedback control.
- **Common mistake: treating retries as free.** Without state memory, retry loops can multiply load on external APIs or leave duplicate rows. State machines enforce exponential backoff, max attempts, and rollback.
- **Revisit: deadletter queues and compensation.** Not all
