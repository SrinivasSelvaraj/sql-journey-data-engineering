---
date: 2026-11-30
phase: python
topic: functools.wraps and preserving function metadata
---

# functools.wraps and preserving function metadata

*Python for data engineering*

## Concept

`functools.wraps` is a decorator that copies metadata (name, docstring, annotations, signature) from a wrapped function to the wrapper function. Without it, debugging, logging, and introspection fail: your wrapper's `__name__` becomes `wrapper`, its `__doc__` vanishes, and type hints disappear. This breaks test discovery (pytest looks for function names), API documentation tools (they read docstrings), and stack traces (they become cryptic).

In data pipelines, this matters acutely. You write decorators to retry failed API calls, log data quality checks, or enforce type validation on extract/load functions. When these decorators strip metadata, monitoring tools can't identify which stage failed, test runners skip your decorated functions, and teammates can't understand what the function does from IDE tooltips.

Without `functools.wraps`, your decorated extraction function that fetches job postings won't appear in test output with its original name, and its docstring—which documents expected schema—becomes invisible to Sphinx or MkDocs.

## Practice

**Problem:** You have a data quality decorator that wraps extract functions. It logs row counts and validates schema before returning data. After decoration, the wrapped function loses its name and docstring, breaking pytest discovery and auto-generated docs.

```python
from functools import wraps

def validate_and_log(func):
    @wraps(func)  # ← Preserves func.__name__, __doc__, __annotations__
    def wrapper(*args, **kwargs):
        result = func(*args, **kwargs)
        print(f"{func.__name__} returned {len(result)} rows")
        return result
    return wrapper

@validate_and_log
def fetch_job_postings(job_id_min: int, job_id_max: int) -> list[dict]:
    """Fetch fact table rows for job_postings.
    
    Returns list of dicts with keys:
    job_id, job_title_short, salary_year_avg, 
    job_work_from_home, job_posted_date, job_location
    """
    # SELECT job_id, job_title_short, salary_year_avg, 
    #        job_work_from_home, job_posted_date, job_location
    # FROM job_postings_fact
    # WHERE job_id BETWEEN job_id_min AND job_id_max
    return [{"job_id": 1, "job_title_short": "analyst", ...}]

# With @wraps: fetch_job_postings.__name__ == "fetch_job_postings"
#              fetch_job_postings.__doc__ is preserved
# Without @wraps: __name__ == "wrapper", __doc__ == None
```

## Notes

- **Mistake:** Applying `@wraps(func)` after defining wrapper instead of before—the decorator must receive the original function signature to copy.
- **pytest integration:** Decorated functions must retain `__name__` for `-k` filtering (`pytest -k fetch_job_postings`) and test collection to work reliably.
- **Type hints & IDE support:** `@wraps` preserves `__annotations__`, so your IDE's autocomplete and type checker still see `job_id_min: int` instead of `*args, **kwargs`.
- **Logging & observability:** Data pipeline observability tools (Sentry, DataDog) use function names in stack traces; stripped metadata makes incident post-mortems harder.
- **Related:** Explore `functools.update_wrapper` (the lower-level function behind `@wraps`), partial function wrapping with `__wrapped__`, and how `inspect.signature()` retrieves preserved metadata.
