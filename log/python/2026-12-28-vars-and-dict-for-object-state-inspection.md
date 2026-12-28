---
date: 2026-12-28
phase: python
topic: vars() and __dict__ for object state inspection
---

# vars() and __dict__ for object state inspection

*Python for data engineering*

## Concept

`vars()` and `__dict__` let you inspect an object's instance attributes as a dictionary—essential when debugging pipeline code, validating data class state, or asserting object behavior in tests. `vars(obj)` returns `obj.__dict__`, the namespace of instance variables. For data engineering, this matters because pipelines often transform raw inputs into typed objects (dataclasses, Pydantic models); you need to verify the transformation actually happened before it reaches the warehouse. Without inspection, a malformed record silently propagates downstream, corrupting fact tables or breaking join logic. This is especially critical in ETL where bad input validation means bad data in production.

Calling `vars()` on an object with no `__dict__` (e.g., `__slots__`, built-in types) raises `TypeError`. Classvars and properties won't appear—only instance state. For data quality gates in pipelines, `vars()` is your forensic tool: serialize it to JSON for logging, compare before/after snapshots to catch mutations, or assert exact state in unit tests before persisting.

## Practice

**Problem:** A job posting ingestion pipeline receives raw JSON records. You transform each into a `JobPosting` dataclass, but some records are missing required fields. You need to validate that the transformation produced a complete object before writing to the fact table.

```sql
-- After Python transformation, validate in the pipeline:
-- Pseudocode: Before INSERT INTO job_postings_fact

CREATE TABLE job_postings_fact (
  job_id INT PRIMARY KEY,
  job_title_short VARCHAR(100) NOT NULL,
  salary_year_avg INT,
  job_work_from_home BOOLEAN NOT NULL,
  job_posted_date DATE NOT NULL,
  job_location VARCHAR(255) NOT NULL
);

-- Python test/validation layer:
from dataclasses import dataclass
from typing import Optional

@dataclass
class JobPosting:
    job_id: int
    job_title_short: str
    salary_year_avg: Optional[int]
    job_work_from_home: bool
    job_posted_date: str
    job_location: str

def validate_job_posting(posting: JobPosting) -> bool:
    state = vars(posting)
    required_fields = {
        'job_id', 'job_title_short', 'job_work_from_home', 
        'job_posted_date', 'job_location'
    }
    # Check all required fields exist and are not None
    return all(state.get(field) is not None for field in required_fields)

# In pipeline:
for raw_record in raw_postings:
    posting = JobPosting(**raw_record)
    if validate_job_posting(posting):
        # Safe to insert
        insert_into_warehouse(posting)
    else:
        logger.error(f"Invalid posting state: {vars(posting)}")
```

## Notes

- **Common mistake:** Assuming `vars()` includes inherited or computed attributes—it only shows instance `__dict__`. Use `dir()` or `inspect.getmembers()` if you need everything.
- **Debugging edge case:** dataclasses with `__post_init__` mutations—call `vars()` after initialization to confirm the mutation actually ran, catching silent failures.
- **Testing pattern:** snapshot `vars(obj)` before and after a pipeline stage; diff them to catch unexpected state changes or null overwrites.
- **Pydantic connection:** Pydantic models have `.dict()` and `.model_dump()` (v2)—different interface but same goal: serialize state for validation and logging.
- **Revisit:** Exception handling around bad input—`vars()` is inspection; pair it with schema validation (Pydantic, dataclass field validators) to prevent bad objects from forming in the first place.
