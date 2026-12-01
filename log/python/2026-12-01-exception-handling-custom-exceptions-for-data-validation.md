---
date: 2026-12-01
phase: python
topic: Exception handling: custom exceptions for data validation
---

# Exception handling: custom exceptions for data validation

*Python for data engineering*

## Concept

Custom exceptions let you catch and handle data validation failures at their source rather than relying on generic errors that obscure the real problem. In data pipelines, bad input is inevitable—missing values, out-of-range numbers, malformed dates, constraint violations—and standard exceptions like `ValueError` or `KeyError` don't tell downstream code *what kind* of validation failed or *why it matters*. By defining exceptions like `SalaryOutOfRangeError` or `InvalidJobLocationError`, you make your pipeline code self-documenting and enable intelligent recovery: log the specific failure, quarantine the row, alert the right team, and move on without crashing the entire job.

This matters most when building ETL pipelines that ingest thousands of records and must distinguish between "skip this one record" (validation error) and "stop everything" (system error). Without custom exceptions, a typo in a date string and a database connection loss both raise `ValueError` or `Exception`, forcing you to guess the root cause in production logs. Typed custom exceptions also integrate seamlessly with modern Python tooling: type checkers catch unhandled cases, IDE autocomplete surfaces all your domain-specific errors, and unit tests can assert exactly which exception is raised for which bad input.

## Practice

**Problem:** A CSV of job postings arrives daily with 50k rows. Some records have missing `salary_year_avg` (NULL), negative salaries, `job_posted_date` values in the future, or invalid `job_location` formats. You need to validate each row, log which validation rule failed, and write valid rows to `job_postings_fact` while recording bad rows separately—without stopping the entire pipeline on the first error.

```python
class DataValidationError(Exception):
    """Base exception for data validation failures."""
    pass

class SalaryValidationError(DataValidationError):
    """Raised when salary_year_avg fails validation."""
    pass

class DateValidationError(DataValidationError):
    """Raised when job_posted_date is invalid or in future."""
    pass

class LocationValidationError(DataValidationError):
    """Raised when job_location is missing or malformed."""
    pass

def validate_job_posting(row: dict) -> dict:
    """Validate and return a row; raise custom exception on failure."""
    
    # Salary validation: must exist, be numeric, and positive
    salary = row.get('salary_year_avg')
    if salary is None or salary == '':
        raise SalaryValidationError(f"job_id={row['job_id']}: salary_year_avg is NULL")
    try:
        salary_float = float(salary)
        if salary_float < 0:
            raise SalaryValidationError(f"job_id={row['job_id']}: salary_year_avg={salary_float} is negative")
        if salary_float > 500000:
            raise SalaryValidationError(f"job_id={row['job_id']}: salary_year_avg={salary_float} exceeds max threshold")
    except ValueError:
        raise SalaryValidationError(f"job_id={row['job_id']}: salary_year_avg={salary} is not numeric")
    
    # Date validation: must exist and not be in future
    posted_date = row.get('job_posted_date')
    if not posted_date or posted_date == '':
        raise DateValidationError(f"job_id={row['job_id']}: job_posted_date is NULL")
    try:
        date_obj = datetime.strptime(posted_date, '%Y-%m-%d').date()
        if date_obj > date.today():
            raise DateValidationError(f"job_id={row['job_id']}: job_posted_date={posted_date} is in future")
    except ValueError:
        raise DateValidationError(f"job_id={row['job_id']}: job_posted_date={posted_date} does not match YYYY-MM-DD format")
    
    # Location validation: must exist and contain at least city, state
    location = row.get('job_location', '').strip()
    if not location or location.count(',') < 1:
        raise LocationValidationError(f"job_id={row['job_id']}: job_location='{location}' missing city/state format")
    
    return row

# Usage in pipeline
valid_rows, invalid_rows = [], []
for row in csv_rows:
    try:
        valid_rows.append(validate_job_posting(row))
    except SalaryValidationError as e:
        logger.warning(f"Salary error: {e}")
        invalid_rows.append(('salary_error', row, str(e)))
    except DateValidationError as e:
        logger.warning(f"Date error: {e}")
        invalid_rows.append(('date_error', row, str(e)))
    except LocationValidationError as e:
        logger.warning(f"Location error: {e}")
        invalid_rows.append(('location_
