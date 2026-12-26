---
date: 2026-12-26
phase: python
topic: contextlib.ExitStack for dynamic resource cleanup ordering
---

# contextlib.ExitStack for dynamic resource cleanup ordering

*Python for data engineering*

## Concept

`ExitStack` is a context manager that dynamically accumulates cleanup callbacks in a stack, executing them in reverse order when exiting a block. This matters in data pipelines where you open multiple resources (database connections, file handles, temporary tables, locks) in sequence, and you need guaranteed cleanup regardless of *where* an exception occurs—and you don't know the number or type of resources ahead of time.

Without `ExitStack`, you either nest context managers (creating pyramid code that's hard to extend), or manually track resources and risk leaks when exceptions interrupt cleanup order. `ExitStack` solves this by letting you register cleanup functions as you go, then executing them atomically in LIFO order. For data engineers, this is critical when orchestrating ETL steps: if you acquire a write lock, then open a temp table, then start reading from a source—you *must* release the temp table before the lock, or you deadlock downstream jobs.

The key insight: cleanup order matters, and `ExitStack` guarantees it without you writing nested try-finally blocks or managing a manual stack yourself.

## Practice

**Problem:** You're building a data ingestion function that must:
1. Acquire an exclusive lock on a fact table
2. Create a temporary staging table
3. Bulk insert rows from a CSV
4. Validate row counts
5. Release the temp table
6. Release the lock (in that order)

If validation fails mid-insert, you need to clean up temp table *before* releasing the lock, or other jobs will deadlock trying to acquire it.

```python
from contextlib import ExitStack
import psycopg2

def load_job_postings(csv_path: str, conn_string: str) -> int:
    with ExitStack() as stack:
        conn = stack.enter_context(psycopg2.connect(conn_string))
        cur = conn.cursor()
        
        # Acquire lock first (cleanup last)
        cur.execute("LOCK TABLE job_postings_fact IN EXCLUSIVE MODE")
        
        # Create temp table (cleanup before releasing lock)
        temp_table = "staging_job_postings_" + str(int(time.time()))
        cur.execute(f"""
            CREATE TEMP TABLE {temp_table} AS 
            SELECT * FROM job_postings_fact WHERE FALSE
        """)
        # Register cleanup: drop temp table
        stack.callback(cur.execute, f"DROP TABLE IF EXISTS {temp_table}")
        
        # Bulk insert from CSV
        with open(csv_path) as f:
            cur.copy_expert(
                f"COPY {temp_table} FROM STDIN WITH (FORMAT csv, HEADER)",
                f
            )
        
        # Validate
        cur.execute(f"SELECT COUNT(*) FROM {temp_table}")
        rows_staged = cur.fetchone()[0]
        if rows_staged == 0:
            raise ValueError("CSV produced zero rows")
        
        # If we reach here, merge to fact table
        cur.execute(f"""
            INSERT INTO job_postings_fact 
            SELECT * FROM {temp_table}
        """)
        conn.commit()
        
        # ExitStack exits here: drops temp table, then releases lock
        return rows_staged
```

## Notes

- **Callback registration order matters:** callbacks execute in reverse order. Register cleanup in the same sequence you acquire resources, and they'll unwind correctly.
- **`enter_context()` vs. `callback()`:** use `enter_context()` for objects with `__enter__/__exit__`, use `callback()` for raw functions (like `cur.execute("DROP TABLE")`). Mix them freely.
- **Exception transparency:** if a callback raises during cleanup, `ExitStack` suppresses the original exception. Use `stack.push()` with a custom context manager if you need exception chaining.
- **Adjacent topics:** connects to transaction semantics (ACID guarantees), lock hierarchies (avoid deadlock), and test fixtures (use `ExitStack` to tear down test DBs in the right order).
- **Revisit:** compare with `contextlib.closing()` and `contextlib.suppress()` for simpler single-resource cases; understand why bare `try-finally` pyramids are fragile in multi-step ETL.
