---
date: 2026-12-27
phase: python
topic: mock.patch, MagicMock for external system simulation
---

# mock.patch, MagicMock for external system simulation

*Python for data engineering*

## Concept

`mock.patch` and `MagicMock` let you replace external dependencies (APIs, databases, file systems) with controlled test doubles during unit tests. Instead of your pipeline actually calling a live API or database, you intercept the call and return a predefined response. This matters because real external systems are slow, flaky, and inappropriate for unit tests—they belong in integration tests. Without mocking, your tests become brittle and slow; with it, you test your *logic* in isolation, ensuring your ETL code handles both happy paths and edge cases (null values, malformed responses, timeouts).

The core pattern: `@mock.patch('module.function')` replaces a function at the call site, and you configure the mock's return value or side effects. `MagicMock` is a smart placeholder that tracks how it was called, letting you assert that your code invoked external systems correctly. This is essential in data pipelines where you fetch from APIs, write to data warehouses, or validate against lookups—you want to test your transformation logic without depending on those systems existing or being available.

## Practice

**Problem:** You have a function `fetch_job_postings(api_url)` that calls an external job board API and returns raw JSON. Your transformation function `clean_and_load(raw_data)` expects specific fields (job_id, job_title_short, salary_year_avg, job_work_from_home, job_posted_date, job_location). You need to test that:
1. `fetch_job_postings` correctly parses the API response  
2. `clean_and_load` handles missing fields (e.g., null salary_year_avg) gracefully  
3. The pipeline doesn't crash if the API returns unexpected data

**Solution:**

```python
from unittest import mock
import pytest
from myapp.pipeline import fetch_job_postings, clean_and_load

@mock.patch('myapp.pipeline.requests.get')
def test_fetch_job_postings_success(mock_get):
    # Mock the API response
    mock_get.return_value.json.return_value = [
        {
            'id': '1',
            'title': 'Data Engineer',
            'salary': 95000,
            'remote': True,
            'posted': '2024-01-15',
            'location': 'San Francisco'
        }
    ]
    
    result = fetch_job_postings('https://api.example.com/jobs')
    assert len(result) == 1
    assert result[0]['id'] == '1'
    mock_get.assert_called_once_with('https://api.example.com/jobs')

@mock.patch('myapp.pipeline.requests.get')
def test_fetch_job_postings_missing_salary(mock_get):
    # Simulate incomplete data
    mock_get.return_value.json.return_value = [
        {
            'id': '2',
            'title': 'Analytics Lead',
            'salary': None,  # Missing salary
            'remote': False,
            'posted': '2024-01-14',
            'location': 'New York'
        }
    ]
    
    result = fetch_job_postings('https://api.example.com/jobs')
    cleaned = clean_and_load(result)
    
    # Verify the pipeline handles null gracefully (e.g., defaults to 0 or skips row)
    assert cleaned[0]['salary_year_avg'] == 0
    assert cleaned[0]['job_id'] == '2'

def test_clean_and_load_malformed_input():
    # Test without mocking—pure logic, no external call
    malformed = [{'id': '3'}]  # Missing most fields
    
    with pytest.raises(ValueError, match='Missing required field'):
        clean_and_load(malformed)
```

## Notes

- **Mock at the boundary:** patch where the external call *happens* (`requests.get`, `boto3.client`), not the function you're testing. This keeps your test focused on your logic.
- **Configure return values precisely:** use `.return_value` for a single return, `.side_effect` to raise exceptions or return different values on successive calls—critical for testing retry logic.
- **Assert on mock calls:** `assert_called_once_with()`, `call_count`, `call_args_list` verify your code invoked external systems correctly; this catches bugs like wrong API endpoints or missing retry headers.
- **Avoid over-mocking:** if you mock too many internal functions, you're not testing real code paths. Mock external boundaries (APIs, DBs, file I/O), not your helper functions.
- **Adjacent topics:** fixtures (pytest) for reusable mock data; `unittest.mock.patch.dict()` for environment variables; contract testing and VCR for recording/replaying HTTP interactions; parametrize tests with multiple mock scenarios.
