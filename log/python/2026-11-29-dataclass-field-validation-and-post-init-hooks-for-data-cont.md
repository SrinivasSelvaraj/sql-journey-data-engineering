---
date: 2026-11-29
phase: python
topic: Dataclass field validation and post-init hooks for data contracts
---

# Dataclass field validation and post-init hooks for data contracts

*Python for data engineering*

## Concept

Dataclass field validation and `__post_init__` hooks let you enforce data contracts at object construction time, catching bad input before it propagates through your pipeline. Without them, invalid data silently enters your system—a salary of -5000 or a future job_posted_date gets accepted, processed, and surfaces as a corrupt fact table weeks later. With validation, you fail fast and loudly, making debugging deterministic.

`__post_init__` runs after `__init__` completes, giving you access to all fields simultaneously. This is where you check invariants: salary ranges, date ordering, enum membership, and cross-field constraints (e.g., remote=True but location is specified). Combining `field(metadata=...)` with custom validation logic lets you document and enforce contracts declaratively, making your schema self-documenting and testable.

This matters most in ETL where data arrives from untrusted sources—APIs, CSVs, databases with lax schemas. A single validated dataclass instance becomes a checkpoint: if it instantiated, it passed your contract. This turns your pipeline into a typed, auditable system rather than a bag of dictionaries.

## Practice

**Problem:** You're ingesting job_postings data from an external API. salary_year_avg sometimes comes as negative or null, job_posted_date is occasionally in the future, and job_work_from_home is inconsistently formatted (True, "true", 1). You need to reject invalid records with clear error messages and log them for review.

```python
from dataclasses import dataclass, field
from datetime import date
from typing import Optional
import logging

logger = logging.getLogger(__name__)

@dataclass
class JobPostingFact:
    job_id: int
    job_title_short: str
    salary_year_avg: Optional[int]
    job_work_from_home: bool
    job_posted_date: date
    job_location: str
    
    def __post_init__(self):
        # Validate salary: must be positive if provided
        if self.salary_year_avg is not None and self.salary_year_avg < 0:
            raise ValueError(f"salary_year_avg must be non-negative, got {self.salary_year_avg}")
        
        # Validate date: must not be in future
        if self.job_posted_date > date.today():
            raise ValueError(f"job_posted_date cannot be in future, got {self.job_posted_date}")
        
        # Validate location: non-empty string
        if not self.job_location or not self.job_location.strip():
            raise ValueError("job_location cannot be empty")
        
        # Validate title: non-empty
        if not self.job_title_short or not self.job_title_short.strip():
            raise ValueError("job_title_short cannot be empty")

# Usage in pipeline:
def parse_job_posting(raw_dict: dict) -> JobPostingFact | None:
    try:
        return JobPostingFact(
            job_id=raw_dict["job_id"],
            job_title_short=raw_dict["job_title"],
            salary_year_avg=raw_dict.get("salary"),  # May be None
            job_work_from_home=raw_dict.get("remote", False),
            job_posted_date=date.fromisoformat(raw_dict["posted_date"]),
            job_location=raw_dict["location"]
        )
    except (ValueError, KeyError, TypeError) as e:
        logger.error(f"Invalid job posting {raw_dict.get('job_id')}: {e}")
        return None
```

## Notes

- **Validation ≠ coercion:** `__post_init__` checks constraints; type hints handle schema. Don't silently cast `job_work_from_home="true"` to bool—raise an error and handle parsing upstream.
- **Cross-field logic belongs here:** Use `__post_init__` for invariants that span multiple fields (e.g., if remote=True, then location should be flexible). Single-field checks can live in `field(metadata=...)` with custom validators for reusability.
- **Log and checkpoint:** Pair validation with structured logging; rejected records should include the raw input and the reason. Build a dead-letter table so you can audit and replay later.
- **Connects to:** Pydantic (validation library), unit testing (validate every boundary condition), schema versioning (breaking changes in contracts), and ETL observability (monitor rejection rates).
- **Revisit:** `frozen=True` to make instances immutable post-construction, `asdict()` for serialization back to JSON/parquet, and factory methods to handle common transformations (e.g., `@classmethod from_api_dict`).
