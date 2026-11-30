---
date: 2026-11-30
phase: python
topic: json.JSONEncoder subclassing for custom type serialization
---

# json.JSONEncoder subclassing for custom type serialization

*Python for data engineering*

## Concept

`json.JSONEncoder` is a class you subclass to teach Python's `json` module how to serialize custom objects—types that the standard encoder doesn't understand, like `datetime`, `Decimal`, `UUID`, or domain objects. Without it, calling `json.dumps()` on a pipeline output containing these types raises `TypeError: Object of type X is not JSON serializable`, halting your ETL mid-stream.

This matters in data pipelines because raw database rows, API responses, and intermediate results often arrive as custom types (ORM objects, `pandas.Timestamp`, business domain classes). Rather than converting everything to strings or primitives beforehand—a lossy, error-prone pattern—you define serialization once in a custom encoder. This keeps your pipeline code focused on transformation logic, not type-wrangling.

The pattern also surfaces schema assumptions: if your encoder must handle a type unexpectedly, it signals that your input validation or type hints are incomplete. A well-designed encoder is defensive and explicit about what it accepts, making bugs visible at serialization time rather than hidden in downstream systems consuming malformed JSON.

## Practice

**Problem:** You receive `job_postings_fact` rows from a database query that includes `job_posted_date` as a Python `datetime.date` object and `salary_year_avg` as `Decimal` (from the database driver). You need to serialize these rows to JSON for a message queue, but `json.dumps()` fails on both types.

```python
from json import JSONEncoder
from datetime import date
from decimal import Decimal

class JobPostingEncoder(JSONEncoder):
    def default(self, obj):
        if isinstance(obj, date):
            return obj.isoformat()
        elif isinstance(obj, Decimal):
            return float(obj) if obj % 1 else int(obj)
        return super().default(obj)

# Usage in pipeline
row = {
    'job_id': 1,
    'job_title_short': 'Data Engineer',
    'salary_year_avg': Decimal('95000.50'),
    'job_work_from_home': True,
    'job_posted_date': date(2024, 1, 15),
    'job_location': 'Remote'
}

json_str = json.dumps(row, cls=JobPostingEncoder)
# Output: {"job_id": 1, ..., "salary_year_avg": 95000.5, "job_posted_date": "2024-01-15", ...}
```

## Notes

- **Call `super().default()` at the end:** Always fall through to the parent class so unsupported types still raise `TypeError` with a clear message rather than silently producing garbage or `null`.
- **Prefer `isoformat()` for dates/datetimes:** It's reversible, timezone-aware, and widely parseable by other systems; avoid custom format strings unless your schema demands them.
- **Decimal → float is lossy; document the choice:** If precision matters (financial data), convert to `str` instead; if you must use `float`, add a note in your schema documentation and type hints.
- **Connect to: input validation & type hints:** Use `TypedDict` or Pydantic to declare expected shapes upstream, so you catch bad types early and your encoder only handles legitimate edge cases.
- **Test the encoder directly:** Write unit tests for `default()` with boundary cases (`None`, empty strings, negative decimals, leap-year dates) before wiring it into your full pipeline.
