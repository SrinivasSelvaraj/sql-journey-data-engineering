---
date: 2026-12-26
phase: python
topic: contextlib.contextmanager for resource lifecycle as decorator
---

# contextlib.contextmanager for resource lifecycle as decorator

*Python for data engineering*

## Concept

`contextlib.contextmanager` is a decorator that converts a generator function into a context manager, letting you wrap resource setup and teardown in a single function. Without it, you'd write boilerplate `__enter__` and `__exit__` methods every time you need to manage a resource—database connections, file handles, temp directories, or API sessions. In data pipelines, this is critical: a pipeline that opens a Postgres connection but crashes mid-query leaves the connection dangling, starving the connection pool. With `@contextmanager`, you yield the resource, and Python guarantees cleanup runs even if your pipeline fails.

The decorator splits execution: code before `yield` runs on enter, code after runs on exit (whether via success or exception). This matters for data engineering because pipelines are inherently fragile—upstream schemas change, networks timeout, temp storage fills up. A context manager ensures you don't leak file descriptors or database handles when things go wrong. Without it, you either manually call cleanup (error-prone) or rely on garbage collection (too slow for resource-constrained ETL).

## Practice

**Problem:** You're loading job postings into a fact table from a CSV file. You need to open the file, validate it has required columns, yield a cleaned DataFrame for the ETL, and guarantee the file handle closes even if validation or insertion fails.

```python
from contextlib import contextmanager
import pandas as pd
from typing import Generator

@contextmanager
def load_job_postings_csv(filepath: str) -> Generator[pd.DataFrame, None, None]:
    """
    Open job_postings CSV, validate schema, yield cleaned DataFrame.
    Guarantees file closure on success or exception.
    """
    file_handle = None
    try:
        file_handle = open(filepath, 'r')
        df = pd.read_csv(file_handle)
        
        required_cols = {
            'job_id', 'job_title_short', 'salary_year_avg',
            'job_work_from_home', 'job_posted_date', 'job_location'
        }
        missing = required_cols - set(df.columns)
        if missing:
            raise ValueError(f"Missing columns: {missing}")
        
        df['job_posted_date'] = pd.to_datetime(df['job_posted_date'])
        df['job_work_from_home'] = df['job_work_from_home'].astype(bool)
        
        yield df
        
    finally:
        if file_handle:
            file_handle.close()

# Usage in pipeline
with load_job_postings_csv('postings.csv') as df:
    insert_into_fact_table(df)  # Even if this fails, file closes
```

## Notes

- **Don't swallow exceptions:** code after `yield` runs even on error; use `except` explicitly in the generator only if you want to suppress—usually you don't.
- **Generator protocol:** `@contextmanager` turns a generator into `__enter__/__exit__`; the value yielded becomes what you bind in `with ... as var`.
- **Stacking contexts:** use `ExitStack` or nested `with` statements when you have multiple resources; a single generator can yield one value only.
- **Async pipelines:** for async I/O (aiohttp, asyncpg), use `@asynccontextmanager` from contextlib; the pattern is identical but `async def` and `await`.
- **Testing angle:** context managers are testable—mock the generator, verify setup ran, verify cleanup ran on exception; much cleaner than testing class-based context managers.
