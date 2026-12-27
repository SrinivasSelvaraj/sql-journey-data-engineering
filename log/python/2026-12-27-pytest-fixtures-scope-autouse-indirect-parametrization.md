---
date: 2026-12-27
phase: python
topic: pytest fixtures: scope, autouse, indirect parametrization
---

# pytest fixtures: scope, autouse, indirect parametrization

*Python for data engineering*

## Concept

Pytest fixtures are reusable test dependencies that run once per scope (function, class, module, session) and can seed databases, mock APIs, or prepare test data without cluttering test code. **Scope** determines lifetime: `function` scope creates a fresh fixture for each test, `session` scope runs once for the entire test suite, and `module`/`class` fall in between. **Autouse=True** runs a fixture automatically without explicit parameter passing—useful for setup/teardown (e.g., truncating tables before each test). **Indirect parametrization** passes parameters through a fixture instead of directly to the test, letting you transform or validate inputs before tests run.

These matter in data pipelines because tests often need identical, isolated database states or large reference datasets. Without fixture scoping, you either recreate expensive test data N times (slow) or share mutable state across tests (flaky). Without autouse, every test becomes verbose with boilerplate. Without indirect parametrization, you can't easily inject complex objects or validate test inputs before assertions run.

## Practice

**Problem:** You need to test a pipeline that loads job postings into a fact table. Each test must start with a clean schema; some tests need 10 rows of seed data, others need 100. You want to parametrize across different job posting sets without writing setup code in every test.

```python
import pytest
import pandas as pd
from sqlalchemy import create_engine, text

@pytest.fixture(scope="session")
def engine():
    """Single DB connection for entire test session."""
    return create_engine("sqlite:///:memory:")

@pytest.fixture(autouse=True)
def clean_tables(engine):
    """Auto-run before each test: truncate fact table."""
    with engine.connect() as conn:
        conn.execute(text("DELETE FROM job_postings_fact"))
        conn.commit()

@pytest.fixture
def seed_job_postings(request, engine):
    """Indirect parametrization: receive row_count, return fixture data."""
    row_count = request.param  # From indirect=['seed_job_postings']
    data = pd.DataFrame({
        'job_id': range(1, row_count + 1),
        'job_title_short': ['Data Engineer'] * row_count,
        'salary_year_avg': [120000] * row_count,
        'job_work_from_home': [True] * row_count,
        'job_posted_date': pd.date_range('2024-01-01', periods=row_count),
        'job_location': ['Remote'] * row_count
    })
    data.to_sql('job_postings_fact', engine, if_exists='append', index=False)
    return data

@pytest.mark.parametrize('seed_job_postings', [10, 100], indirect=['seed_job_postings'])
def test_job_posting_load(seed_job_postings, engine):
    """Test runs twice: once with 10 rows, once with 100."""
    with engine.connect() as conn:
        result = conn.execute(text("SELECT COUNT(*) FROM job_postings_fact")).scalar()
        assert result == len(seed_job_postings)
```

## Notes

- **Scope mismatch trap:** Setting `scope="session"` on a fixture that mutates state will cause test interdependencies; use `function` scope unless you're confident the resource is read-only or cleanup is explicit.
- **Autouse with side effects:** Autouse fixtures run silently—if a fixture crashes, all tests in that scope fail. Always log or raise clearly so failures are traceable.
- **Indirect parametrization vs. direct:** Indirect lets you apply logic (validation, transformation) to parameters before the test sees them; direct parametrization is simpler but passes raw values.
- **Session fixtures and fixtures:** Use `session`-scoped fixtures for expensive one-time setup (schema creation, loading reference data), but be careful with mutable connections—prefer thread-safe engines or factory functions.
- **Related:** Mocking (monkeypatch, mock.patch) and conftest.py organization; also pytest plugins like pytest-postgresql for managed test DBs.
