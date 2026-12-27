---
date: 2026-12-27
phase: python
topic: coverage.py and branch coverage for test completeness
---

# coverage.py and branch coverage for test completeness

*Python for data engineering*

## Concept

Coverage.py measures how much of your source code is executed during test runs. **Line coverage** counts which statements ran; **branch coverage** counts which conditional paths (if/else, loops, exception handlers) were taken. In data pipelines, branch coverage matters because a function may pass line coverage while silently failing on edge cases—missing a `except` block, skipping a validation branch, or never hitting the cleanup path in a finally clause. Without it, you ship pipelines that handle the happy path but crash on malformed input, null values, or API rate limits. coverage.py integrates with pytest and reports gaps as percentages, making it easy to spot untested code before it corrupts production data.

## Practice

**Problem:** Your ETL validates job posting records but only tests the success case. You have a function that filters salary outliers, normalizes dates, and flags remote work status. If the salary is null or the date is unparseable, the function should log a warning and skip the record—but you've never tested those branches.

```python
# pipeline/transforms.py
import logging
from datetime import datetime

logger = logging.getLogger(__name__)

def process_job_posting(row: dict) -> dict | None:
    """Clean and validate a job posting record. Return None if invalid."""
    
    # Branch 1: salary validation
    if row.get('salary_year_avg') is None:
        logger.warning(f"Missing salary for job_id={row['job_id']}")
        return None
    
    # Branch 2: date parsing
    try:
        posted = datetime.strptime(row['job_posted_date'], '%Y-%m-%d').date()
    except (ValueError, TypeError):
        logger.warning(f"Invalid date {row['job_posted_date']} for job_id={row['job_id']}")
        return None
    
    # Branch 3: remote work flag
    remote = row.get('job_work_from_home', False)
    if not isinstance(remote, bool):
        logger.warning(f"Non-boolean remote flag for job_id={row['job_id']}")
        remote = False
    
    return {
        'job_id': row['job_id'],
        'job_title_short': row['job_title_short'],
        'salary_year_avg': int(row['salary_year_avg']),
        'job_work_from_home': remote,
        'job_posted_date': posted,
        'job_location': row.get('job_location', 'Unknown')
    }

# tests/test_transforms.py
import pytest
from pipeline.transforms import process_job_posting

def test_process_job_posting_valid():
    """Happy path: all fields present and valid."""
    row = {
        'job_id': 1,
        'job_title_short': 'Data Engineer',
        'salary_year_avg': 120000,
        'job_work_from_home': True,
        'job_posted_date': '2024-01-15',
        'job_location': 'Remote'
    }
    result = process_job_posting(row)
    assert result is not None
    assert result['salary_year_avg'] == 120000

def test_process_job_posting_missing_salary():
    """Branch: salary is None."""
    row = {
        'job_id': 2,
        'job_title_short': 'Data Engineer',
        'salary_year_avg': None,
        'job_work_from_home': True,
        'job_posted_date': '2024-01-15',
        'job_location': 'Remote'
    }
    assert process_job_posting(row) is None

def test_process_job_posting_invalid_date():
    """Branch: date cannot be parsed."""
    row = {
        'job_id': 3,
        'job_title_short': 'Data Engineer',
        'salary_year_avg': 120000,
        'job_work_from_home': True,
        'job_posted_date': 'not-a-date',
        'job_location': 'Remote'
    }
    assert process_job_posting(row) is None

def test_process_job_posting_invalid_remote_flag():
    """Branch: remote work is not a boolean."""
    row = {
        'job_id': 4,
        'job_title_short': 'Data Engineer',
        'salary_year_avg': 120000,
        'job_work_from_home': 'yes',  # Should coerce to False
        'job_posted_date': '2024-01-15',
        'job_location': 'Remote'
    }
    result = process_job_posting(row)
    assert result is not None
    assert result['job_work_from_home'] is False

# Run with coverage
# pytest tests/test_transforms.py --cov=pipeline --cov-branch --cov-report=term-missing
