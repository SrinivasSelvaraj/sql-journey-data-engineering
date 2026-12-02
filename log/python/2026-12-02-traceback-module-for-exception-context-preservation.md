---
date: 2026-12-02
phase: python
topic: traceback module for exception context preservation
---

# traceback module for exception context preservation

*Python for data engineering*

## Concept

The `traceback` module captures and preserves the full call stack when an exception occurs, letting you inspect *where* and *why* a failure happened rather than just *that* it happened. In data pipelines, exceptions often bubble up through multiple layers—extraction → transformation → load—and without traceback context, you lose the intermediate steps that caused the final error. This matters because a `KeyError` on row 50,000 looks identical to one on row 100, but the traceback tells you which transform function failed and what data preceded it.

Without explicit traceback handling, Python's default exception output is truncated by logging frameworks, debugged in production logs gets lost, or exception objects passed between processes lose their chain context. This forces you to either re-run the entire pipeline or manually inject `print()` statements. When a CSV loader fails mid-chunk, a SQL insert rolls back silently, or a Parquet schema mismatch occurs, the traceback is your only map back to the root cause—especially critical in batch jobs running unattended.

## Practice

**Problem:** A job_postings_fact load fails with an integrity constraint violation because salary_year_avg contains a NULL that violates a NOT NULL constraint. The pipeline catches the exception but logs only the error message, not which row or transform caused it. You need to preserve the full context.

```python
import traceback
import logging
from typing import List, Dict

logger = logging.getLogger(__name__)

def load_job_postings_fact(records: List[Dict]) -> None:
    """Load validated records into fact table, preserving exception chain."""
    try:
        for idx, record in enumerate(records):
            try:
                # Validate required fields before insert
                if record.get('salary_year_avg') is None:
                    raise ValueError(
                        f"Row {idx}: salary_year_avg cannot be NULL. "
                        f"Record: {record}"
                    )
                
                # INSERT statement (pseudo)
                execute_insert(
                    table="job_postings_fact",
                    values=(
                        record['job_id'],
                        record['job_title_short'],
                        record['salary_year_avg'],
                        record['job_work_from_home'],
                        record['job_posted_date'],
                        record['job_location']
                    )
                )
            except Exception as e:
                # Re-raise with row context, preserving original traceback
                raise RuntimeError(
                    f"Failed at row {idx} during job_postings_fact insert"
                ) from e
    
    except Exception as e:
        # Capture full traceback for logging
        tb_str = traceback.format_exc()
        logger.error(f"Pipeline failed:\n{tb_str}")
        # Re-raise so orchestrator knows load failed
        raise
```

## Notes

- **Mistake:** Catching exceptions then raising a bare new one (`raise Exception(msg)`) breaks the `__cause__` chain; use `raise NewError(...) from e` to preserve the original context.
- **Mistake:** Logging `str(exception)` only—always log `traceback.format_exc()` to see the full stack, not just the final message.
- **Connection:** Pairs with custom exception classes in typed pipelines; define `class PipelineValidationError(ValueError)` and `PipelineLoadError(RuntimeError)` to signal intent and aid filtering in log aggregation systems.
- **Revisit:** The `sys.exc_info()` tuple and `traceback.extract_tb()` for programmatic stack inspection; useful for metrics like "how many rows succeeded before first error?"
- **Adjacent:** Exception handling strategy in async pipelines (gather exceptions from concurrent tasks), and how to serialize tracebacks across multiprocessing boundaries using pickle or JSON formatters.
