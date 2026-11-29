---
date: 2026-11-29
phase: python
topic: Pydantic v2: validators, computed fields and schema generation
---

# Pydantic v2: validators, computed fields and schema generation

*Python for data engineering*

## Concept

Pydantic v2 validators and computed fields transform raw data into trustworthy, queryable objects. Validators intercept input during instantiation to enforce rules (salary must be positive, dates must parse, booleans must be sensible); computed fields derive new attributes from existing ones without storing them separately. Schema generation converts your Pydantic models to JSON Schema, making them self-documenting and enabling contract validation at API boundaries.

This matters in data pipelines because bad input is inevitable: timestamps arrive malformed, salary nulls slip through, job locations contain typos. Without validation, corrupted data propagates downstream—you spend hours debugging transformations that worked on clean test data but fail in production. Computed fields keep your models DRY; instead of repeating salary-to-hourly logic in ETL code, you define it once and reuse it everywhere.

Schema generation closes the documentation gap. When your ingestion API validates against a generated schema, stakeholders see exactly what fields are required, what types they accept, and what constraints apply. This becomes your single source of truth for contracts between teams.

## Practice

**Problem:** Job postings arrive from multiple sources with inconsistent formats. Some have `salary_year_avg` as strings, some as null, some negative (data errors). `job_posted_date` arrives as strings in multiple formats. `job_work_from_home` comes as "yes"/"no", 1/0, or True/False. You need to load only valid records and compute an `is_remote` flag and `salary_range_category` for reporting.

```python
from pydantic import BaseModel, field_validator, computed_field
from datetime import date

class JobPosting(BaseModel):
    job_id: int
    job_title_short: str
    salary_year_avg: int | None
    job_work_from_home: bool
    job_posted_date: date
    job_location: str

    @field_validator('salary_year_avg')
    @classmethod
    def validate_salary(cls, v):
        if v is not None and v < 0:
            raise ValueError('salary cannot be negative')
        return v

    @field_validator('job_work_from_home', mode='before')
    @classmethod
    def coerce_remote(cls, v):
        if isinstance(v, str):
            return v.lower() in ('yes', 'true', '1')
        return bool(v)

    @field_validator('job_posted_date', mode='before')
    @classmethod
    def parse_date(cls, v):
        if isinstance(v, str):
            for fmt in ('%Y-%m-%d', '%m/%d/%Y', '%Y%m%d'):
                try:
                    return date.fromisoformat(v) if fmt == '%Y-%m-%d' else \
                           date(*(map(int, v.split('/'))[::-1])) if fmt == '%m/%d/%Y' else \
                           date(int(v[:4]), int(v[4:6]), int(v[6:8]))
                except: continue
            raise ValueError(f'unparseable date: {v}')
        return v

    @computed_field
    @property
    def is_remote(self) -> bool:
        return self.job_work_from_home

    @computed_field
    @property
    def salary_range_category(self) -> str:
        if self.salary_year_avg is None:
            return 'unknown'
        if self.salary_year_avg < 50000:
            return 'entry'
        if self.salary_year_avg < 100000:
            return 'mid'
        return 'senior'

# Usage in pipeline
raw_rows = [
    {'job_id': 1, 'job_title_short': 'Data Engineer', 'salary_year_avg': '85000', 
     'job_work_from_home': 'yes', 'job_posted_date': '2024-01-15', 'job_location': 'NYC'},
    {'job_id': 2, 'job_title_short': 'Analyst', 'salary_year_avg': -50000,  # Invalid
     'job_work_from_home': 1, 'job_posted_date': '01/20/2024', 'job_location': 'Remote'},
]

valid_postings = []
for row in raw_rows:
    try:
        posting = JobPosting(**row)
        valid_postings.append(posting)
    except ValueError as e:
        print(f"Rejected row {row['job_id']}: {e}")

# Schema for API contract
schema = JobPosting.model_json_schema()
print(schema['properties']['salary_range_category'])  # Shows it's computed, read-only
```

## Notes

- **Mode='before' vs mode='after':** Use `before` to coerce input types (strings → booleans); use `after` to validate after Pydantic's native parsing. Chain validators
