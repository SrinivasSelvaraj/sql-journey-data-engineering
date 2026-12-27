---
date: 2026-12-27
phase: python
topic: unittest.mock side_effect for raising exceptions in tests
---

# unittest.mock side_effect for raising exceptions in tests

*Python for data engineering*

## Concept

`unittest.mock.side_effect` allows a mock object to raise exceptions when called, letting you test error-handling paths in your data pipeline without triggering real failures. When a mock is configured with `side_effect=SomeException()`, calling that mock raises the exception immediately—critical for validating that your ETL code gracefully handles database timeouts, API rate limits, or malformed records.

Without exception-raising mocks, you either skip error tests entirely (leaving production blind spots) or trigger actual failures in external systems. This matters acutely in data engineering: a pipeline that crashes silently on a database connection error will corrupt your fact table with partial loads, but a pipeline that catches and logs the error can retry or alert safely.

`side_effect` can also be a callable or iterable, enabling sequences of responses (first call succeeds, second fails) or dynamic logic—essential for simulating real-world instability in reproducible tests.

## Practice

**Problem:** You have a function that loads job posting records from an API, transforms them, and inserts into `job_postings_fact`. The insertion must handle database constraint violations (duplicate job_id) gracefully by logging and skipping. Test that duplicate inserts are caught and skipped without crashing the pipeline.

```python
from unittest.mock import Mock, patch
import pytest

def test_duplicate_job_posting_skipped(mock_db_connection):
    """When INSERT violates unique constraint, error is logged and pipeline continues."""
    mock_cursor = Mock()
    
    # Side effect: raise IntegrityError on first call (duplicate), succeed on second
    mock_cursor.execute.side_effect = [
        Exception("UNIQUE constraint failed: job_postings_fact.job_id"),
        None  # Second insert succeeds
    ]
    
    mock_db_connection.cursor.return_value = mock_cursor
    
    records = [
        {"job_id": 1, "job_title_short": "Data Engineer", "salary_year_avg": 120000, 
         "job_work_from_home": True, "job_posted_date": "2024-01-15", "job_location": "Remote"},
        {"job_id": 2, "job_title_short": "Analyst", "salary_year_avg": 90000, 
         "job_work_from_home": False, "job_posted_date": "2024-01-16", "job_location": "NYC"}
    ]
    
    with patch("logging.warning") as mock_log:
        load_job_postings(records, mock_db_connection)
        # Assert duplicate was logged, not re-raised
        mock_log.assert_called()
        assert "UNIQUE constraint" in str(mock_log.call_args)
```

## Notes

- **Mistake:** Forgetting to wrap exception classes—use `side_effect=ValueError("msg")` not `side_effect=ValueError`; the latter raises on mock creation, not invocation.
- **Sequence testing:** Chain exceptions with `side_effect=[Exception(), None, Exception()]` to simulate transient failures; validates retry logic without flaky sleeps.
- **Related:** `unittest.mock.patch` context managers often wrap the target function; combine `side_effect` with `patch` to inject controlled failures at specific call sites (database, API, file I/O).
- **Testability principle:** If your pipeline cannot be tested with mocked exceptions, it likely lacks structured error handling—refactor into try/except blocks with logging before shipping.
- **Revisit:** Exception hierarchy matters; mock `psycopg2.IntegrityError` specifically if your code catches by type, not generic `Exception`.
