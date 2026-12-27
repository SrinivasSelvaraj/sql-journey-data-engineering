---
date: 2026-12-27
phase: python
topic: typing.ParamSpec for preserving callable signatures
---

# typing.ParamSpec for preserving callable signatures

*Python for data engineering*

## Concept

`ParamSpec` preserves the full signature (parameters *and* return type) of a callable when wrapping it with decorators or higher-order functions. Without it, type checkers lose information about what arguments the wrapped function accepts, forcing you to either use loose `Any` typing or write repetitive overload signatures for every decorated function.

In data pipelines, this matters when you decorate extraction, transformation, or validation functions with retry logic, logging, or metric collection. A decorator using `ParamSpec` lets the type checker confirm that calling `extract_jobs(table_name, limit=100)` still works exactly as the original function signature promised—no guessing, no runtime surprises.

Without `ParamSpec`, decorators typically collapse all signatures to `(*args, **kwargs) -> Any`, making it impossible to catch mistakes like passing the wrong number of arguments or forgetting a required keyword parameter. This breaks the testability goal: your IDE can't autocomplete, mypy won't warn you, and bugs slip into production.

## Practice

**Problem:** You have a SQL query function that extracts job postings, and you want to wrap it with a timing decorator. Without proper typing, callers won't know what parameters the wrapped function accepts.

```python
from typing import ParamSpec, TypeVar, Callable
from functools import wraps
import time

P = ParamSpec("P")
R = TypeVar("R")

def timed(func: Callable[P, R]) -> Callable[P, R]:
    @wraps(func)
    def wrapper(*args: P.args, **kwargs: P.kwargs) -> R:
        start = time.time()
        result = func(*args, **kwargs)
        elapsed = time.time() - start
        print(f"{func.__name__} took {elapsed:.3f}s")
        return result
    return wrapper

@timed
def fetch_job_postings(table: str, min_salary: int = 0) -> list[dict]:
    """Fetch from job_postings_fact where salary >= min_salary."""
    query = f"SELECT * FROM {table} WHERE job_salary_year_avg >= {min_salary}"
    return execute_query(query)

# Type checker now knows this signature; no guessing
jobs = fetch_job_postings("job_postings_fact", min_salary=80000)
```

## Notes

- **Mistake:** Using `Callable[..., R]` or `Callable[[Any], R]` instead of `ParamSpec`—you lose all parameter information and get no type safety on inputs.
- **Adjacent:** Relates to `TypeVar`, `Generic`, and `Protocol` for expressing flexible but type-safe generic patterns; also connects to `functools.wraps` for preserving `__name__` and `__doc__`.
- **Gotcha:** `ParamSpec` is Python 3.10+; for 3.9, use `typing_extensions` backport or stick with explicit overloads if the function has only a few signatures.
- **Pipeline context:** Use `ParamSpec` in decorators for retry logic (e.g., `@retry_on_db_timeout`), validation hooks, and metric collection—keeps your wrapper transparent to call sites.
- **Revisit:** Test that mypy/pyright actually catches signature mismatches after applying the decorator; run `mypy --strict` to catch edge cases.
