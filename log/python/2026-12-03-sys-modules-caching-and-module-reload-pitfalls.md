---
date: 2026-12-03
phase: python
topic: sys.modules caching and module reload pitfalls
---

# sys.modules caching and module reload pitfalls

*Python for data engineering*

## Concept

Python caches imported modules in `sys.modules` as a dictionary. Once a module is imported, subsequent `import` statements retrieve the cached object rather than re-executing the module code. This is essential for performance and preventing circular import issues, but it creates a critical problem during development and testing: if you modify a module's code and re-import it, the old cached version persists unless explicitly reloaded.

In data pipelines, this manifests when you iterate on transformation logic, validators, or configuration parsers. Your test harness imports a module, runs tests, you fix a bug in that module, but your test still fails because it's executing the stale cached version. The module object in memory hasn't changed—only the `.py` file on disk has. This is especially dangerous in long-running processes like Airflow DAGs or Spark drivers where modules load once at startup.

The standard library provides `importlib.reload()` to force re-execution of a module's code and update `sys.modules`. However, reload is fragile: it doesn't reload transitive dependencies, doesn't unbind class instances created before the reload, and can cause subtle state inconsistencies. Best practice is to avoid reload in production and structure code to be testable without it—use dependency injection, avoid module-level stateful code, and prefer restarting the Python process when logic changes.

## Practice

**Problem:** You have a schema validation module that checks job posting records. During development, you catch a bug: the validator incorrectly accepts `salary_year_avg = NULL` when it should reject it. You fix the validator code and re-run your test, but the test still passes with invalid data because the old validator logic is cached.

```sql
-- Schema definition (for reference)
CREATE TABLE job_postings_fact (
    job_id INT,
    job_title_short VARCHAR,
    salary_year_avg DECIMAL,
    job_work_from_home BOOLEAN,
    job_posted_date DATE,
    job_location VARCHAR
);

-- The problem: test loads stale validator
-- validator.py (buggy version, then fixed):
-- def validate_salary(record):
--     return record['salary_year_avg'] is not None  # <- FIX: was missing this check

-- Solution: restart process or use importlib.reload() strategically
-- test_validator.py
import importlib
import sys
from validators import salary_validator

def test_salary_validation():
    # Force reload to pick up latest code changes
    if 'validators' in sys.modules:
        importlib.reload(sys.modules['validators'])
    
    # Now test against fixed logic
    invalid_record = {
        'job_id': 1,
        'salary_year_avg': None,
        'job_work_from_home': False
    }
    assert not salary_validator.validate_salary(invalid_record), \
        "Should reject NULL salary"
```

**Better approach:** structure validators as classes instantiated per-test, avoid reload:

```python
# validators.py
class SalaryValidator:
    def validate(self, record):
        return record['salary_year_avg'] is not None

# test_validator.py (no reload needed)
def test_salary_validation():
    validator = SalaryValidator()  # Fresh instance, no cache issues
    assert not validator.validate({'salary_year_avg': None})
```

## Notes

- **Module-level code runs once:** initialization logic, database connections, or config parsing at module scope execute only on first import. Reload re-runs this code, potentially causing duplicate side effects or resource leaks.
- **Circular imports + reload = danger:** reloading module A may reimport module B which still holds a reference to old module A; state becomes inconsistent across the dependency graph.
- **Connect to:** dependency injection patterns, test fixtures with `pytest.fixture`, and factory functions that defer instantiation until test time—all sidestep reload entirely.
- **In production pipelines:** prefer idempotent, function-based logic over module-state; use configuration objects passed as arguments rather than read from module-level constants during import.
- **Debugging signal:** if a test passes locally but fails in CI, or passes after a restart but fails on second run, suspect `sys.modules` caching; use `pytest -p no:cacheprovider` or simply restart the test runner.
