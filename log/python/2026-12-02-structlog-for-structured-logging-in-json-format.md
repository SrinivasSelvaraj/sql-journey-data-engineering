---
date: 2026-12-02
phase: python
topic: structlog for structured logging in JSON format
---

# structlog for structured logging in JSON format

*Python for data engineering*

## Concept

structlog is a Python library that produces structured logs as JSON objects instead of unformatted text strings. Each log entry becomes a dictionary with fields like timestamp, level, message, and arbitrary context variables—machine-readable from the start. In data pipelines, this matters because you need to correlate failures across extraction, transformation, and load stages; a text log line from a SQL error tells you *what* failed, but a structured log with pipeline_stage, row_count, and table_name tells you *where* and *why*. Without structlog, you're parsing log strings with regex or grepping through walls of text; with it, you send JSON to Datadog, CloudWatch, or Splunk and query failures by job_id or stage instantly.

Structured logging becomes critical when your pipeline runs at scale and fails partially—some rows load, others don't. A flat error message "Connection timeout" is useless; a JSON log with {stage: "load", table: "job_postings_fact", batch_id: "2024-01-15_001", rows_attempted: 50000, rows_failed: 1247} lets you replay exactly which records broke and why. It also survives bad input gracefully: you can log the malformed record, the validation rule that rejected it, and the pipeline state without crashing the entire job.

## Practice

**Problem:** Your ETL loads job postings into `job_postings_fact`. Some records have invalid salary values (negative, null, or non-numeric), and some have malformed dates. Currently, errors are printed as text, making it hard to identify how many records failed per stage or which jobs caused issues. You need structured logs that capture the bad record, the validation error, and pipeline metadata so you can audit failures and implement retry logic.

```sql
-- After structlog captures the validation failures, query your log table:
SELECT
  log_data->>'job_id' AS failed_job_id,
  log_data->>'validation_error' AS error_reason,
  log_data->>'stage' AS pipeline_stage,
  COUNT(*) AS failure_count,
  MAX(log_data->>'timestamp') AS last_occurred
FROM pipeline_logs
WHERE log_data->>'level' = 'error'
  AND log_data->>'table' = 'job_postings_fact'
  AND DATE(log_data->>'timestamp') = CURRENT_DATE
GROUP BY
  log_data->>'job_id',
  log_data->>'validation_error',
  log_data->>'stage'
ORDER BY failure_count DESC;
```

## Notes

- **Don't log in multiple formats**: commit to structlog early in your pipeline module; mixing text logs and JSON makes downstream parsing fragile and defeats the purpose.
- **Bind context once per job**: use structlog's `.bind()` to attach pipeline_run_id, dag_name, and batch_date to all logs from that execution so traces are automatically correlated.
- **Bad input requires pre-validation, not just logging**: structlog records *that* validation failed, but your schema (nullable columns, type hints, pydantic models) must define what "bad" means upfront.
- **Connect to observability**: structlog outputs are useless without a log aggregator; pair it with structured error budgets and alerting rules (e.g., alert if error rate > 2% per stage).
- **Revisit: Python typing + dataclasses**: structlog logs are most effective when your pipeline functions have strict input types; type hints make validation failures obvious before logging.
