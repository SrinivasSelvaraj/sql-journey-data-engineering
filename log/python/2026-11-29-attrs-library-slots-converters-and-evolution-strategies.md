---
date: 2026-11-29
phase: python
topic: attrs library: slots, converters and evolution strategies
---

# attrs library: slots, converters and evolution strategies

*Python for data engineering*

## Concept

The `attrs` library provides three mechanisms to make Python data classes robust and production-ready: **slots** reduce memory overhead and prevent accidental attribute injection; **converters** transform and validate input at assignment time (not validation time); and **evolution strategies** handle schema changes without breaking existing serialized data.

Slots matter in data engineering pipelines because you often instantiate millions of records—each record class without slots wastes memory on a `__dict__`. Converters matter because raw API/CSV input arrives as strings, Nones, and inconsistent types; converting `"2024-01-15"` → `date` at the boundary prevents silent bugs downstream. Evolution strategies matter because your fact tables evolve: you add fields, deprecate others, or change types, but deserialization of old cached/archived records must still work.

Without these, your pipeline becomes fragile: memory bloats, type coercion happens ad-hoc in business logic, and schema changes require manual migration code or data loss.

## Practice

**Problem:** Your job_postings_fact table schema evolved—you added `job_category` (new field, optional) and changed `salary_year_avg` from nullable integer to required integer with a sensible default (0). Old serialized records in your cache lack `job_category` and have `None` for salary. Deserialization must not crash.

```python
import attrs
from datetime import date
from typing import Optional

@attrs.define(slots=True, auto_attribs=True)
class JobPosting:
    job_id: int
    job_title_short: str
    salary_year_avg: int = attrs.field(converter=lambda x: int(x) if x else 0)
    job_work_from_home: bool = attrs.field(converter=bool)
    job_posted_date: date = attrs.field(converter=lambda x: date.fromisoformat(x) if isinstance(x, str) else x)
    job_location: str
    job_category: Optional[str] = attrs.field(default=None)  # Evolution: new field

# Old serialized record missing job_category
old_record = {
    "job_id": 101,
    "job_title_short": "Data Engineer",
    "salary_year_avg": None,  # Was nullable, now gets default
    "job_work_from_home": 1,
    "job_posted_date": "2024-01-15",
    "job_location": "Remote"
}

# Converters handle type coercion; missing job_category uses default
posting = JobPosting(**old_record)
assert posting.salary_year_avg == 0
assert posting.job_work_from_home is True
assert posting.job_category is None
```

## Notes

- **Converter timing:** converters run on `__init__` (and on `evolve()`), not on attribute access—catch bad input early, before it reaches business logic.
- **Slots trade-off:** slots prevent dynamic attribute injection (safer) but make monkey-patching and some introspection harder; worth it for record classes in hot loops.
- **Evolution via `attrs.evolve()`:** when you need to change a record and ensure converters re-run, use `evolve()` rather than manual attribute assignment.
- **Validation vs. conversion:** converters transform type/format; use `@validators` or `cattrs` for semantic validation (e.g., "salary > 0"). Keep them separate.
- **Connect to:** dataclass-json, pydantic (similar but heavier), and serialization strategies (pickle, msgpack, parquet) all benefit from converters catching schema drift early.
