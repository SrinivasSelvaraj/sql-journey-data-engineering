---
date: 2026-12-02
phase: python
topic: importlib for dynamic module loading and plugins
---

# importlib for dynamic module loading and plugins

*Python for data engineering*

## Concept

`importlib` enables dynamic module loading at runtime—loading Python modules by name string rather than static imports. In data pipelines, this matters because you often need to swap data sources, transformation logic, or output handlers without redeploying code. For example, a pipeline might load a custom validator module based on a config file, or instantiate different SQL dialects depending on the target warehouse. Without dynamic imports, you'd hardcode every possible module or resort to fragile `eval()`/`exec()` calls. `importlib` is the safe, standard way to defer and conditionalise module resolution, which is critical when building plugin systems or multi-tenant data platforms where behavior varies per environment or customer.

## Practice

**Problem:** You're building a data quality framework for the job postings fact table. Different clients require different validation rules (e.g., one client enforces non-null salary, another doesn't; one requires location, another allows remote-only). Rules are defined in separate modules under `validators/` and selected via a config file. You need to dynamically load the correct validator without hardcoding imports.

```python
# validators/client_a.py
def validate(row: dict) -> list[str]:
    errors = []
    if row['salary_year_avg'] is None:
        errors.append('salary_year_avg cannot be null')
    if not row['job_posted_date']:
        errors.append('job_posted_date required')
    return errors

# validators/client_b.py
def validate(row: dict) -> list[str]:
    errors = []
    if row['job_work_from_home'] is None:
        errors.append('work_from_home flag required')
    return errors

# pipeline.py
import importlib
from typing import Callable

def load_validator(client_name: str) -> Callable:
    """Dynamically load validator module by client name."""
    try:
        module = importlib.import_module(f'validators.{client_name}')
        return module.validate
    except ModuleNotFoundError:
        raise ValueError(f'No validator found for client: {client_name}')

def process_job_postings(rows: list[dict], client: str) -> list[dict]:
    """Load correct validator and filter invalid rows."""
    validator = load_validator(client)
    valid_rows = []
    for row in rows:
        errors = validator(row)
        if not errors:
            valid_rows.append(row)
        else:
            print(f'Row {row["job_id"]} rejected: {errors}')
    return valid_rows

# Usage
rows = [
    {'job_id': 1, 'job_title_short': 'Data Eng', 'salary_year_avg': 120000, 
     'job_work_from_home': True, 'job_posted_date': '2024-01-15', 'job_location': 'NYC'},
    {'job_id': 2, 'job_title_short': 'Analyst', 'salary_year_avg': None, 
     'job_work_from_home': False, 'job_posted_date': '2024-01-16', 'job_location': 'Remote'},
]

valid = process_job_postings(rows, client='client_a')
```

## Notes

- **Avoid `importlib.import_module()` on untrusted input** — always whitelist allowed module names or validate the string to prevent injection attacks.
- **Cache loaded modules** — use `sys.modules` or a `functools.lru_cache` wrapper around `import_module()` to avoid re-importing the same module repeatedly in tight loops.
- **Connect to: `importlib.resources`** for loading config files or data files packaged with your module; use it alongside dynamic imports for truly portable plugins.
- **Test plugin discovery early** — write a test that attempts to load all expected validator/transformer modules at startup; fail fast rather than discovering missing plugins mid-pipeline.
- **Consider `importlib.metadata`** for plugins that live in separate packages; it lets you discover and load entry points defined in `setup.py` or `pyproject.toml`, ideal for multi-team data platforms.
