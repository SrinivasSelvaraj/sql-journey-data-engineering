---
date: 2026-12-25
phase: python
topic: pydantic V2: migration, validators, field_serializer decorator
---

# pydantic V2: migration, validators, field_serializer decorator

*Python for data engineering*

## Concept

Pydantic V2 enforces stricter validation and serialization than V1, requiring explicit migration of custom validators using `@field_validator` (not `@validator`) and introduction of `@field_serializer` for output control. This matters in data pipelines because raw inputs—CSV rows, API responses, database records—arrive malformed: null salary strings, inconsistent date formats, whitespace-padded booleans. Without proper validators, these corrupt your fact tables; with them, you catch and transform bad data at the boundary, before it touches your database or downstream jobs.

The migration breaks because V1's `@validator` decorator is removed, `pre=True` becomes `mode='before'`, and field access changes from `v` to `self.field_name` in class validators. More critically, Pydantic V2 fails fast by default on type mismatch—a string `"True"` no longer coerces to boolean without explicit logic. This forces you to decide: reject bad data loudly (fail the pipeline, alert ops) or silently transform it (parse "2024-01-15" from ten formats). Serializers let you control what gets written back (e.g., date as ISO string, salary as integer without commas).

## Practice

**Problem:** Job postings arrive with salary as a string like `"$150,000"`, work-from-home as `"yes"` or `1`, dates as `"01/15/2024"` or `"2024-01-15"`, and location sometimes null. You need to validate and normalize these before inserting into `job_postings_fact`.

```python
from pydantic import BaseModel, field_validator, field_serializer
from datetime import date
from typing import Optional

class JobPosting(BaseModel):
    job_id: int
    job_title_short: str
    salary_year_avg: Optional[int] = None
    job_work_from_home: bool
    job_posted_date: date
    job_location: Optional[str] = None

    @field_validator('salary_year_avg', mode='before')
    @classmethod
    def parse_salary(cls, v):
        if v is None or v == '':
            return None
        if isinstance(v, str):
            # Remove $, commas, whitespace
            return int(v.replace('$', '').replace(',', '').strip())
        return int(v)

    @field_validator('job_work_from_home', mode='before')
    @classmethod
    def parse_remote(cls, v):
        if isinstance(v, bool):
            return v
        if isinstance(v, str):
            return v.lower().strip() in ('yes', 'true', '1', 'y')
        return bool(int(v))

    @field_validator('job_posted_date', mode='before')
    @classmethod
    def parse_date(cls, v):
        if isinstance(v, date):
            return v
        # Try ISO format first, then US format
        for fmt in ('%Y-%m-%d', '%m/%d/%Y'):
            try:
                return date.fromisoformat(v) if fmt == '%Y-%m-%d' else \
                       date.strptime(v, fmt).date()
            except (ValueError, AttributeError):
                continue
        raise ValueError(f"Could not parse date: {v}")

    @field_validator('job_location', mode='before')
    @classmethod
    def clean_location(cls, v):
        if v is None:
            return None
        return v.strip() if isinstance(v, str) else str(v)

    @field_serializer('job_posted_date')
    def serialize_date(self, value: date):
        return value.isoformat()  # Output as "2024-01-15"

# Usage in pipeline
raw_row = {
    'job_id': 1,
    'job_title_short': 'Data Engineer',
    'salary_year_avg': '$150,000',
    'job_work_from_home': 'yes',
    'job_posted_date': '01/15/2024',
    'job_location': '  New York, NY  '
}

try:
    posting = JobPosting(**raw_row)
    # Insert: posting.model_dump(mode='json') gives clean dict
    insert_to_db(posting.model_dump(mode='json'))
except ValueError as e:
    logger.error(f"Validation failed: {e}, skipping row")
```

## Notes

- **V1 to V2 migration trap:** Renaming `@validator` → `@field_validator` and changing `pre=True` to `mode='before'` is mechanical, but forgetting to use `@classmethod` or switching `v` to `self.field_name` breaks silently with confusing errors.
- **Serializer vs. validator:** Validators transform *input* (inbound API/CSV data), serializers transform *output* (what you write to DB
