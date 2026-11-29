---
date: 2026-11-29
phase: python
topic: Type hints: Literal, TypeVar, Generic for reusable pipeline code
---

# Type hints: Literal, TypeVar, Generic for reusable pipeline code

*Python for data engineering*

## Concept

Type hints in Python transform pipeline code from fragile string-wrangling into self-documenting, IDE-aware logic that catches bugs before runtime. `Literal` restricts values to a fixed set (e.g., work modes: `"remote" | "hybrid" | "onsite"`), `TypeVar` enables generic functions that work across multiple types while preserving type safety, and `Generic` lets you build reusable pipeline components like extractors, validators, and transformers that operate on any structured input without losing type information.

Without these, data pipelines suffer silent failures: a function accepts `work_from_home` as both boolean and string, a transformer works on one schema but breaks on another, or a validator produces untyped dictionaries that downstream code doesn't trust. Type hints let mypy and your IDE catch these before data corruption reaches production. They're especially critical in ETL because bad input is the norm—your code must signal intent and enforce contracts.

For data engineers, this means: write one generic `RowValidator[T]` that works for any fact table schema, use `Literal["remote", "hybrid", "onsite"]` to prevent typos in work-mode filters, and annotate extract/load functions so teammates and future you understand what shape data must have.

## Practice

**Problem:** You're building a pipeline that extracts job postings, validates salary ranges and work modes, then loads them. Currently, validators are loosely typed—they accept any dict, return any dict, and fail silently when salary is a string instead of int or work mode is "REMOTE" instead of "remote". You need a reusable validator that:
- Enforces salary is numeric and within reasonable bounds
- Restricts work mode to known values
- Works for this table and similar ones
- Fails fast and clearly on bad input

```python
from typing import Literal, TypeVar, Generic, Dict, Any
from dataclasses import dataclass

# Define allowed work modes
WorkMode = Literal["remote", "hybrid", "onsite"]

# Generic type variable for any row dict
T = TypeVar("T", bound=Dict[str, Any])

@dataclass
class ValidationError(Exception):
    field: str
    value: Any
    reason: str

class RowValidator(Generic[T]):
    """Reusable validator for pipeline rows."""
    
    def validate_work_mode(self, mode: Any) -> WorkMode:
        if not isinstance(mode, str):
            raise ValidationError("job_work_from_home", mode, "must be string")
        normalized = mode.lower()
        if normalized not in ("remote", "hybrid", "onsite"):
            raise ValidationError("job_work_from_home", mode, 
                                f"must be one of remote/hybrid/onsite, got {mode}")
        return normalized  # type: ignore
    
    def validate_salary(self, salary: Any, min_val: int = 30000, max_val: int = 500000) -> int:
        if isinstance(salary, str):
            try:
                salary = int(salary)
            except ValueError:
                raise ValidationError("salary_year_avg", salary, "cannot parse as int")
        if not isinstance(salary, int):
            raise ValidationError("salary_year_avg", salary, "must be int")
        if not (min_val <= salary <= max_val):
            raise ValidationError("salary_year_avg", salary, 
                                f"out of range [{min_val}, {max_val}]")
        return salary
    
    def validate_row(self, row: T) -> T:
        """Validate and normalize a job posting row."""
        validated = row.copy()
        try:
            validated["job_work_from_home"] = self.validate_work_mode(row.get("job_work_from_home"))
            validated["salary_year_avg"] = self.validate_salary(row.get("salary_year_avg"))
        except ValidationError as e:
            print(f"Invalid {e.field}={e.value}: {e.reason}")
            raise
        return validated

# Usage in pipeline
validator = RowValidator[Dict[str, Any]]()

rows = [
    {"job_id": 1, "job_title_short": "Data Engineer", "salary_year_avg": 120000, 
     "job_work_from_home": "REMOTE", "job_posted_date": "2024-01-15", "job_location": "NYC"},
    {"job_id": 2, "job_title_short": "Analyst", "salary_year_avg": "95000", 
     "job_work_from_home": "hybrid", "job_posted_date": "2024-01-16", "job_location": "Remote"},
]

cleaned_rows = []
for row in rows:
    try:
        cleaned_rows.append(validator.validate_row(row))
    except ValidationError:
        pass  # Log and skip bad rows

for row in cleaned_rows:
    print(row)
```

## Notes

- **Common mistake:** Using `TypeVar` without `bound
