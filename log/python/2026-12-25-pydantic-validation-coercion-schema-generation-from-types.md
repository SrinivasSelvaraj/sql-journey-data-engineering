---
date: 2026-12-25
phase: python
topic: pydantic: validation, coercion, schema generation from types
---

# pydantic: validation, coercion, schema generation from types

*Python for data engineering*

## Concept

Pydantic is a Python library that validates data at runtime by declaring typed schemas. When you define a Pydantic model, you specify field types (int, str, bool, datetime, etc.), and Pydantic automatically coerces incoming data to those types or raises validation errors. This matters in data pipelines because raw input—from APIs, CSVs, databases, or message queues—is almost always untyped strings or mixed types. Without validation, bad data silently corrupts your pipeline: a salary field containing "N/A" crashes downstream aggregations, a date string in the wrong format breaks time-series logic, or a boolean stored as 0/1/yes/no creates subtle bugs. Pydantic catches these problems at the entry point, raising clear errors before data enters your transformations.

Pydantic also generates JSON schema from your type hints, which makes documentation automatic and enables contract-based testing between pipeline stages. When you inherit from `BaseModel` and use standard Python types (or Pydantic validators), you get coercion, serialization, and schema export for free—transforming hand-written validation code into declarative, reusable schemas.

## Practice

**Problem:** You receive job posting data as JSON from an API. The `salary_year_avg` sometimes arrives as a string ("150000" or "$150,000"), `job_work_from_home` as 0/1 or "true"/"false", and `job_posted_date` as an ISO string. You need to validate, coerce, and reject invalid records before loading into your data warehouse.

```python
from pydantic import BaseModel, field_validator
from datetime import date
from typing import Optional

class JobPostingFact(BaseModel):
    job_id: int
    job_title_short: str
    salary_year_avg: Optional[int] = None
    job_work_from_home: bool
    job_posted_date: date
    job_location: str

    @field_validator('salary_year_avg', mode='before')
    @classmethod
    def parse_salary(cls, v):
        if v is None or v == '':
            return None
        if isinstance(v, str):
            v = v.replace('$', '').replace(',', '')
        return int(v)

    @field_validator('job_work_from_home', mode='before')
    @classmethod
    def parse_remote(cls, v):
        if isinstance(v, bool):
            return v
        if isinstance(v, str):
            return v.lower() in ('true', '1', 'yes')
        return bool(v)

# Usage in pipeline
raw_records = [
    {"job_id": 1, "job_title_short": "Data Eng", "salary_year_avg": "$150,000", "job_work_from_home": 1, "job_posted_date": "2024-01-15", "job_location": "NYC"},
    {"job_id": 2, "job_title_short": "Analyst", "salary_year_avg": "90000", "job_work_from_home": "false", "job_posted_date": "2024-01-16", "job_location": "Remote"},
]

validated = []
for record in raw_records:
    try:
        validated.append(JobPostingFact(**record))
    except ValueError as e:
        print(f"Validation error: {e}")

# Export schema for documentation/contract
print(JobPostingFact.model_json_schema())
```

## Notes

- **Coercion before validation:** Use `mode='before'` in validators to transform raw input (strip "$", convert "true" strings) before type checking; `mode='after'` runs after coercion for logical validation (e.g., salary > 0).
- **Optional fields and defaults:** Use `Optional[int] = None` for nullable columns; Pydantic will reject missing required fields unless you provide defaults, catching schema mismatches early.
- **Adjacent topics:** Pydantic pairs with SQLAlchemy ORM models (they can share schemas), FastAPI (uses Pydantic for request/response validation), and pytest fixtures (validate test data with the same schemas as production).
- **Common mistake:** Forgetting that `bool(v)` on strings is always True; use explicit string checks like `v.lower() in ('true', '1')` instead.
- **Schema versioning:** Export `model_json_schema()` and version it in your pipeline metadata; breaking schema changes should be caught in CI before production, not discovered by downstream jobs.
