---
date: 2026-12-26
phase: python
topic: sqlite3 connection context managers and row factories
---

# sqlite3 connection context managers and row factories

*Python for data engineering*

## Concept

SQLite3 connection context managers (`with` statements) automatically handle connection lifecycle—opening, committing on success, rolling back on exception, and closing. Without them, you risk leaving connections open, losing uncommitted data on crashes, or committing partial writes. Row factories transform cursor results from tuples into dictionaries or named tuples, making pipeline code more readable and resilient: `row['salary_year_avg']` beats `row[2]` because it documents intent and survives schema reordering during refactors.

Together, they form the foundation of testable, typed data pipelines. A context manager ensures transactional safety; a row factory ensures your code doesn't break when you add a column or change column order upstream. Without both, debugging becomes detective work (which column was that again?) and production failures spike.

## Practice

**Problem:** Write a function that reads job postings, filters for remote positions with salary > $100k, and returns them as typed dictionaries. The function must handle database errors gracefully and never leak connections.

```python
import sqlite3
from typing import List, TypedDict

class JobPosting(TypedDict):
    job_id: int
    job_title_short: str
    salary_year_avg: int
    job_location: str

def fetch_remote_high_salary(db_path: str, min_salary: int = 100000) -> List[JobPosting]:
    """Fetch remote job postings above salary threshold."""
    with sqlite3.connect(db_path) as conn:
        conn.row_factory = sqlite3.Row
        cursor = conn.cursor()
        cursor.execute(
            """
            SELECT job_id, job_title_short, salary_year_avg, job_location
            FROM job_postings_fact
            WHERE job_work_from_home = 1
              AND salary_year_avg > ?
            ORDER BY salary_year_avg DESC
            """,
            (min_salary,)
        )
        return [dict(row) for row in cursor.fetchall()]
```

The context manager guarantees the connection closes even if the query fails; `sqlite3.Row` lets you use dictionary access, making the return type explicit and testable.

## Notes

- **Connection leaks kill pipelines**: forgetting `.close()` exhausts file descriptors in long-running ETL jobs; context managers make this impossible.
- **Row factory choice matters**: `sqlite3.Row` is built-in and dict-like; for type checking, convert to `TypedDict` explicitly (as shown) or use `dataclasses` for ORM-like behavior.
- **Parameterized queries only**: always use `?` placeholders (or `:named` with dict binding) to prevent SQL injection and ensure proper type coercion.
- **Autocommit vs. transaction mode**: default mode is transactional; `conn.isolation_level = None` enables autocommit—rarely needed, easy to misuse in pipelines.
- **Adjacent: connection pooling** becomes critical at scale; sqlite3 is single-writer, so for concurrent writes consider `sqlalchemy` with connection pooling or migrate to PostgreSQL.
