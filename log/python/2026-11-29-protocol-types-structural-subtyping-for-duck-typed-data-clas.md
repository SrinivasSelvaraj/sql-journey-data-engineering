---
date: 2026-11-29
phase: python
topic: Protocol types: structural subtyping for duck-typed data classes
---

# Protocol types: structural subtyping for duck-typed data classes

*Python for data engineering*

## Concept

Structural subtyping (also called duck typing in Python) means two data classes are compatible if their fields match, regardless of whether one explicitly inherits from the other. This matters enormously in data pipelines because you often receive data from multiple sources (APIs, databases, CSV files, message queues) that have identical schemas but different origins—a `JobPosting` from your database and a `JobRecord` from an external vendor API should work interchangeably if they have the same fields and types.

Without structural subtyping, you'd need to either write explicit conversion functions between every pair of similar classes, or force everything into a single canonical class and lose type safety. With `Protocol` types from `typing`, you define an interface that says "any object with these fields and methods works here," letting your pipeline functions accept multiple concrete implementations without tight coupling. This is critical for resilience: a function that processes job postings should work whether the data came from your Postgres table or a third-party JSON feed, as long as both provide the required fields.

The danger without it is either over-permissive code (accepting `Any` and losing IDE hints, type checking, and runtime validation) or rigid code (tightly coupled to one data source class, breaking when you add a second source).

## Practice

**Problem:** You have a `fetch_jobs_from_database()` function that returns one class structure and a `fetch_jobs_from_api()` that returns a different class. Both have identical fields (`job_id`, `job_title_short`, `salary_year_avg`, `job_work_from_home`, `job_posted_date`, `job_location`). You need a single `enrich_and_validate()` function that accepts either source without code duplication or type loss.

```python
from typing import Protocol
from datetime import date
from dataclasses import dataclass

# Define structural contract as Protocol
class JobPostingData(Protocol):
    job_id: int
    job_title_short: str
    salary_year_avg: float | None
    job_work_from_home: bool
    job_posted_date: date
    job_location: str

# Multiple concrete implementations; no inheritance needed
@dataclass
class DatabaseJobRow:
    job_id: int
    job_title_short: str
    salary_year_avg: float | None
    job_work_from_home: bool
    job_posted_date: date
    job_location: str

@dataclass
class APIJobRecord:
    job_id: int
    job_title_short: str
    salary_year_avg: float | None
    job_work_from_home: bool
    job_posted_date: date
    job_location: str

# Function accepts *any* class matching JobPostingData structure
def enrich_and_validate(posting: JobPostingData) -> dict:
    if not posting.job_location:
        raise ValueError(f"Job {posting.job_id} missing location")
    if posting.salary_year_avg and posting.salary_year_avg < 20000:
        raise ValueError(f"Job {posting.job_id} salary suspiciously low")
    return {
        "job_id": posting.job_id,
        "title": posting.job_title_short.upper(),
        "salary": posting.salary_year_avg or 0,
        "remote": posting.job_work_from_home,
        "posted": posting.job_posted_date.isoformat(),
        "location": posting.job_location
    }

# Both sources work with the same function
db_job = DatabaseJobRow(1, "data engineer", 95000.0, True, date(2024, 1, 15), "Remote")
api_job = APIJobRecord(2, "analyst", 65000.0, False, date(2024, 1, 20), "New York, NY")

print(enrich_and_validate(db_job))
print(enrich_and_validate(api_job))
```

## Notes

- **Mistake:** Forgetting that `Protocol` classes are *not* base classes—don't try to inherit from them in production code (unless using `runtime_checkable`, which is slower). Use them only as type hints to define contracts.
- **Mistake:** Defining a Protocol with methods but then calling them on objects that *structurally* match without actually implementing those methods; type checkers won't catch this until runtime if you're not careful.
- **Connection:** Structural subtyping pairs well with Pydantic `BaseModel` for validation—you can define a Pydantic model as your Protocol and validate multiple sources against it in one place.
- **Revisit:** The `@runtime_checkable` decorator lets you use `isinstance()` checks with Protocols, useful for conditional logic in pipelines, but adds runtime cost—reserve it for error-handling paths, not hot loops.
- **Connection:** This concept underlies why tools like DuckDB and Polars work seamlessly with many data types; they use structural matching rather than rigid schema registration.
