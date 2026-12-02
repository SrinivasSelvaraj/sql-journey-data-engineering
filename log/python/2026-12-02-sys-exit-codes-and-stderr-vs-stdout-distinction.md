---
date: 2026-12-02
phase: python
topic: sys.exit codes and stderr vs stdout distinction
---

# sys.exit codes and stderr vs stdout distinction

*Python for data engineering*

## Concept

Exit codes are integers (0–255) returned by a process to signal success or failure to the calling environment. Code `0` means success; any non-zero code signals an error, allowing orchestrators (cron, Airflow, shell scripts) to detect failures and trigger alerts or retries. `stderr` and `stdout` are separate streams: `stdout` carries data output (logs, results), while `stderr` carries diagnostic information and errors. Mixing them conflates signal with noise—a failed pipeline that writes results to `stdout` looks successful to automation, while errors hidden in `stdout` become invisible to log aggregation tools expecting them on `stderr`.

In data engineering, this distinction is critical: a data quality check that finds 10,000 bad records must write that warning to `stderr` and exit with code 1, so downstream jobs don't consume corrupted data. A schema validation script that prints "✓ OK" to `stdout` before exiting 0 lets orchestrators know the check passed. Without this discipline, you end up with pipelines that silently fail or propagate poison data because no one could distinguish success from failure.

## Practice

**Problem:** A fact table load job must validate that all job posting records have non-null salary and location before inserting. If validation fails, the job should exit with code 1 and log the error count to stderr. If it passes, insert the records and exit 0.

```python
import sys
import logging

logging.basicConfig(
    level=logging.INFO,
    format='%(levelname)s: %(message)s',
    handlers=[logging.StreamHandler(sys.stderr)]
)
logger = logging.getLogger(__name__)

def validate_and_load(records):
    invalid = [r for r in records if not r.get('salary_year_avg') or not r.get('job_location')]
    
    if invalid:
        logger.error(f"Validation failed: {len(invalid)} records missing salary or location")
        sys.exit(1)
    
    # Insert valid records
    print(f"Loaded {len(records)} records to job_postings_fact", file=sys.stdout)
    sys.exit(0)
```

## Notes

- **Exit code 1 on data quality issues:** Always signal failure when validation, schema checks, or row counts fall outside acceptable ranges—don't let bad data silently propagate.
- **stderr for diagnostics, stdout for data:** Redirect stderr to logs and monitoring systems; treat stdout as the data channel (or suppress it). Swapping them makes debugging impossible in production.
- **Test exit codes explicitly:** Use `subprocess.run(...).returncode` in tests to assert that error conditions trigger `sys.exit(1)`, not just exceptions.
- **Connects to:** logging configuration, structured error messages for Airflow/dbt task sensors, and idempotency patterns (exit 0 even if records already loaded, to avoid retry loops).
- **Revisit:** How orchestrators like Airflow interpret exit codes; sys.exit vs raising exceptions (exit codes only work for subprocess calls, not direct imports).
