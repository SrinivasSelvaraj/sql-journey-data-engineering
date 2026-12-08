---
date: 2026-12-08
phase: pipelines
topic: Circuit breaker pattern: failing fast on external systems
---

# Circuit breaker pattern: failing fast on external systems

*Pipelines and orchestration*

## Concept

The circuit breaker pattern stops a pipeline from repeatedly hammering a failing external system. Instead of retrying indefinitely against an API that's down or a database that's timing out, the circuit "trips" after a threshold of failures and fast-fails subsequent requests. This prevents cascading failures, wasted compute, and resource exhaustion—critical when orchestrating ETL jobs that depend on third-party endpoints.

Without circuit breakers, a single unreliable dependency can cause your entire pipeline to hang, retry thousands of times, and eventually fail after burning through credits and time. You waste resources on doomed attempts instead of failing fast and moving on to observability and remediation. In data pipelines especially, where jobs run on schedules and depend on multiple sources, a tripped circuit lets you skip a job gracefully, alert the team, and retry the next run rather than getting stuck in a retry loop.

The pattern has three states: **closed** (normal operation), **open** (stop sending requests), and **half-open** (test if the system recovered). When failure rate exceeds a threshold or response times exceed a timeout, the circuit opens. After a cooldown period, it enters half-open to probe whether the dependency is healthy again.

## Practice

**Problem:** You ingest job postings from an external API every hour. The API frequently times out or returns 503 errors. Your current pipeline retries blindly and blocks downstream transformations. You need to fail fast and prevent wasted retries when the API is clearly unavailable.

```sql
-- Circuit breaker state table
CREATE TABLE IF NOT EXISTS circuit_breaker_state (
    service_name VARCHAR(100) PRIMARY KEY,
    state VARCHAR(20),  -- CLOSED, OPEN, HALF_OPEN
    failure_count INT DEFAULT 0,
    last_failure_time TIMESTAMP,
    opened_at TIMESTAMP,
    cooldown_seconds INT DEFAULT 60
);

-- Failure log for metrics
CREATE TABLE IF NOT EXISTS external_call_log (
    call_id INT GENERATED ALWAYS AS IDENTITY,
    service_name VARCHAR(100),
    call_timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    status VARCHAR(20),  -- SUCCESS, FAILURE, TIMEOUT
    response_time_ms INT,
    PRIMARY KEY (call_id)
);

-- Check circuit state before calling API
WITH circuit_check AS (
    SELECT 
        state,
        failure_count,
        CURRENT_TIMESTAMP > opened_at + (cooldown_seconds || ' seconds')::INTERVAL AS should_half_open
    FROM circuit_breaker_state
    WHERE service_name = 'job_postings_api'
)
SELECT 
    CASE 
        WHEN (SELECT state FROM circuit_check) = 'OPEN' 
             AND NOT (SELECT should_half_open FROM circuit_check)
        THEN 'CIRCUIT_OPEN'::VARCHAR
        ELSE 'ATTEMPT_CALL'::VARCHAR
    END AS action;

-- After API call attempt, record result and update state
INSERT INTO external_call_log (service_name, status, response_time_ms)
VALUES ('job_postings_api', 'FAILURE', 5000);

UPDATE circuit_breaker_state
SET 
    failure_count = CASE 
        WHEN (CURRENT_TIMESTAMP - last_failure_time) > '5 minutes'::INTERVAL 
        THEN 1  -- reset counter if window expired
        ELSE failure_count + 1 
    END,
    last_failure_time = CURRENT_TIMESTAMP,
    state = CASE 
        WHEN failure_count + 1 >= 5 THEN 'OPEN'
        ELSE state 
    END,
    opened_at = CASE 
        WHEN failure_count + 1 >= 5 THEN CURRENT_TIMESTAMP
        ELSE opened_at 
    END
WHERE service_name = 'job_postings_api';

-- Half-open: test with single request, reset if succeeds
UPDATE circuit_breaker_state
SET 
    state = 'CLOSED',
    failure_count = 0,
    last_failure_time = NULL
WHERE service_name = 'job_postings_api'
  AND state = 'HALF_OPEN'
  AND -- (assume last call succeeded) --
  CURRENT_TIMESTAMP > opened_at + (cooldown_seconds || ' seconds')::INTERVAL;
```

## Notes

- **Don't conflate retries with circuit breaking:** retries are for transient blips; circuit breakers prevent repeated blips from becoming outages. Use both, but separately.
- **Threshold tuning matters:** too sensitive a circuit and you lose resilience to natural jitter; too tolerant and you waste resources. Start with 5 consecutive failures or 50% error rate in a 60-second window.
- **Half-open state is your probe:** use it to automatically recover without manual intervention. Send a single test request; if it succeeds, gradually ramp back to normal load.
- **Connect to observability:** log every circuit state change and failure. Tripped circuits are alarms—they should trigger Slack messages or
