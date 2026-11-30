---
date: 2026-11-30
phase: python
topic: Generator expressions vs list comprehensions: memory trade-offs
---

# Generator expressions vs list comprehensions: memory trade-offs

*Python for data engineering*

## Concept

Generator expressions and list comprehensions both create sequences in Python, but they differ fundamentally in memory consumption and evaluation timing. A list comprehension `[x*2 for x in range(1_000_000)]` builds the entire list in memory immediately; a generator expression `(x*2 for x in range(1_000_000))` yields values one at a time, holding only the current item in memory. In data pipelines processing gigabyte-scale datasets—reading CSV rows, transforming records, filtering events—this distinction directly impacts whether your job runs or crashes with an OOM error.

Generators become critical when chaining transformations: filtering → mapping → aggregating. Each operation consumes the previous one lazily, so you never materialize intermediate 10GB lists. However, generators are single-pass iterables; you cannot iterate twice, slice them, or call `len()`. List comprehensions are fully reusable and indexable, making them essential when you need to validate data, check cardinality, or reference the same collection multiple times. The trade-off is real: convenience and debuggability versus memory efficiency.

Without understanding this, engineers often build production pipelines that work on test data (100 rows) but fail silently or crash on production data (100M rows). Typed pipelines that accept `Iterable[T]` can seamlessly swap generator expressions into list-based code without refactoring, but only if intermediate steps don't assume indexing or length.

## Practice

**Problem:** You receive a daily feed of job postings. You need to extract high-salary remote positions (>$120k, work_from_home=true) posted in the last 7 days, transform job titles to title case, and pass them to a downstream validation function that requires reusable data (must iterate twice: once to count, once to validate uniqueness).

**Solution:**

```python
from datetime import datetime, timedelta
from typing import Iterator

def process_job_postings(raw_records: Iterator[dict]) -> list[dict]:
    """
    Generator pipeline for filtering, then materialize only final results.
    Intermediate steps use generators; only final output uses list.
    """
    # Generator: filter + map (never materialized)
    filtered = (
        {
            "job_id": rec["job_id"],
            "job_title_short": rec["job_title_short"].title(),
            "salary_year_avg": rec["salary_year_avg"],
            "job_posted_date": rec["job_posted_date"]
        }
        for rec in raw_records
        if rec["job_work_from_home"]
        and rec["salary_year_avg"] > 120_000
        and (datetime.fromisoformat(rec["job_posted_date"]).date() 
             >= datetime.now().date() - timedelta(days=7))
    )
    
    # Materialize only here, because validation requires reusability
    results = list(filtered)
    
    # Validation can now iterate twice
    _validate_unique_job_ids(results)
    _validate_count_threshold(results)
    
    return results

def _validate_unique_job_ids(records: list[dict]) -> None:
    """Requires indexing and len()—needs materialized list."""
    job_ids = {r["job_id"] for r in records}
    if len(job_ids) != len(records):
        raise ValueError(f"Duplicate job_ids detected: {len(records) - len(job_ids)} duplicates")

def _validate_count_threshold(records: list[dict]) -> None:
    """Requires checking length before processing."""
    if len(records) < 10:
        raise ValueError(f"Expected ≥10 records, got {len(records)}")
```

## Notes

- **Mistake: mixing concerns.** Avoid chaining `.sort()`, `.reverse()`, or indexing operations on generators—convert to list at the boundary where validation/ordering happens, not in the middle of a pipeline.
- **Mistake: iterating a generator twice.** If you write `for x in gen: ...` then `for x in gen: ...` again, the second loop is empty. Use `itertools.tee()` to split a generator, or materialize early.
- **Connected topics:** Understand `itertools` (chain, tee, islice) for composing generators; type hints `Iterator[T]` vs `Iterable[T]` vs `Sequence[T]` enforce intent and catch mistakes at review time.
- **Revisit:** Test with realistic data volumes. A pipeline that uses generators for 1M rows but fails with memory on 100M rows signals a hidden materialization (e.g., collecting into a dict inside the generator).
- **Production pattern:** Use generators in ETL producers and transformers; materialize at validation gates and before passing to consumers that require random access or logging/debugging.
