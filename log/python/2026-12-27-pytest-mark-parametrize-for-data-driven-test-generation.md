---
date: 2026-12-27
phase: python
topic: pytest.mark.parametrize for data-driven test generation
---

# pytest.mark.parametrize for data-driven test generation

*Python for data engineering*

## Concept

`pytest.mark.parametrize` is a decorator that runs the same test function multiple times with different input sets, generating test cases from a list of parameters rather than writing repetitive test code. Each parameter set becomes a separate test execution with its own pass/fail result, making test reports granular and failures easy to trace.

This matters in data pipelines because real data has edge cases: null values, type mismatches, boundary conditions, and malformed records. A single test function testing "happy path" only catches maybe 20% of bugs. Parametrization lets you express these cases compactly—testing integer overflow, None salary, future dates, and missing location in one test function without code duplication.

Without parametrization, you either write ten nearly-identical test functions (unmaintainable), or write one test with nested conditionals (hard to debug—one failure stops the suite). Parametrization scales: add a case by adding one tuple to a list, not a new function.

## Practice

**Problem:** You need to validate the `job_postings_fact` table loader. It must reject rows with salary_year_avg < 0 or > 500000, job_posted_date in the future, and job_work_from_home as a non-boolean. Write one test that catches all these violations without code repetition.

```python
import pytest
from datetime import datetime, timedelta

@pytest.mark.parametrize(
    "job_id, job_title_short, salary_year_avg, job_work_from_home, job_posted_date, job_location, expected_error",
    [
        (101, "Data Engineer", 95000, True, "2024-01-15", "NYC", None),  # valid
        (102, "Analyst", -5000, False, "2024-01-15", "Remote", "salary_year_avg must be >= 0"),
        (103, "Engineer", 600000, True, "2024-01-15", "SF", "salary_year_avg must be <= 500000"),
        (104, "Manager", 120000, "yes", "2024-01-15", "Boston", "job_work_from_home must be boolean"),
        (105, "Lead", 150000, True, (datetime.now() + timedelta(days=1)).isoformat(), "Remote", "job_posted_date cannot be in future"),
    ]
)
def test_job_postings_validation(job_id, job_title_short, salary_year_avg, job_work_from_home, job_posted_date, job_location, expected_error):
    result = validate_job_posting_row({
        "job_id": job_id,
        "job_title_short": job_title_short,
        "salary_year_avg": salary_year_avg,
        "job_work_from_home": job_work_from_home,
        "job_posted_date": job_posted_date,
        "job_location": job_location,
    })
    if expected_error is None:
        assert result["valid"] is True
    else:
        assert result["valid"] is False
        assert expected_error in result["error_message"]
```

## Notes

- **IDs clarify failures:** Use `ids=["valid_row", "negative_salary", "salary_too_high", "non_boolean_wfh", "future_date"]` parameter to `parametrize()` so pytest output reads "test_job_postings_validation[negative_salary]" not "[102-5000-...]".
- **Parametrize pairs with fixtures:** Combine `@parametrize` on inputs with `@pytest.fixture` for shared setup (database connection, temp CSV file) to test loader functions across many datasets efficiently.
- **Watch indirect parametrization:** `indirect=True` lets you pass parameter names to fixtures instead of raw values—useful when parametrizing file paths that need to be created by fixture code first.
- **Connect to property-based testing:** `hypothesis` library auto-generates parameter sets for you; parametrize is manual but explicit; use parametrize for known edge cases, hypothesis for exploring unknown failure modes.
- **Revisit: test naming and reporting clarity**—parametrize can generate 50 test variants from one function; always use `ids` and keep test function names short or pytest output becomes noise.
