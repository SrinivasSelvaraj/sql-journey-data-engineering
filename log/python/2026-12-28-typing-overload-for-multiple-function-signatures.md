---
date: 2026-12-28
phase: python
topic: typing.overload for multiple function signatures
---

# typing.overload for multiple function signatures

*Python for data engineering*

## Concept

`typing.overload` lets you declare multiple valid signatures for a single function, telling type checkers (mypy, pyright) which combinations of argument types are legal. Without it, a function that reasonably handles both `str` and `list[str]` inputs—or returns different types based on a flag—will either fail type checking or force you to use loose `Any` types that hide bugs downstream in your pipeline.

This matters in data engineering because ETL functions often need to accept flexible input (a single record ID or a batch of IDs, for example) while remaining type-safe. A transformation function might accept either raw JSON or a pre-parsed dict. Without overload, your type hints become a lie; with it, callers and your IDE know exactly what they'll get back.

Breaks without it: you write `def process(data: str | list[str]) -> dict | list[dict]` and lose all specificity—a caller can't trust that passing a `str` returns a `dict`, not a `list`. This becomes a source of runtime errors and makes code reviews harder. Type checkers also can't narrow return types based on input, forcing unnecessary casts and `.get()` safety checks in consuming code.

## Practice

**Problem:** Write a function that fetches job postings from your fact table. If you pass a single `job_id` (int), return one posting as a dict. If you pass a list of job IDs, return a list of dicts. Without overload, callers won't know what type to expect.

```python
from typing import overload, Literal
import json

@overload
def fetch_job_postings(job_ids: int) -> dict[str, str | int | bool]: ...

@overload
def fetch_job_postings(job_ids: list[int]) -> list[dict[str, str | int | bool]]: ...

def fetch_job_postings(job_ids: int | list[int]) -> dict | list[dict]:
    """Fetch job postings by ID(s) from fact table."""
    # Simulate DB call
    sample = {
        "job_id": 1,
        "job_title_short": "Data Engineer",
        "salary_year_avg": 125000,
        "job_work_from_home": True,
        "job_posted_date": "2024-01-15",
        "job_location": "Remote"
    }
    
    if isinstance(job_ids, int):
        return sample
    else:
        return [sample for _ in job_ids]

# Now type checkers know:
single: dict = fetch_job_postings(1)  # ✓ returns dict
batch: list[dict] = fetch_job_postings([1, 2, 3])  # ✓ returns list[dict]
# fetch_job_postings(1)["salary_year_avg"] is known to be int | str | bool
```

## Notes

- **Declaration vs. implementation:** overloads are *only* for type checkers; write them above the real function. The implementation can use `int | list[int]` and handle both cases—the decorator never runs.
- **Order matters:** type checkers try overloads top-to-bottom. Put more specific signatures (narrower types) first; general ones last.
- **Connects to:** Literal types (e.g., `fetch_postings(mode: Literal["single"] | Literal["batch"])`) are another way to signal branching behavior, though less idiomatic than overload.
- **Common mistake:** writing overload bodies with real logic instead of just `...`. The bodies are ignored; only the stub signatures are used for type checking.
- **Revisit:** Union types and `isinstance()` guards work together with overload. As your pipeline grows, consider `typing.TypeGuard` and `typing.Protocol` for more complex polymorphism (e.g., "any object that has a `.to_dict()` method").
