---
date: 2026-12-28
phase: python
topic: setattr, delattr for dynamic attribute manipulation
---

# setattr, delattr for dynamic attribute manipulation

*Python for data engineering*

## Concept

`setattr()` and `delattr()` enable runtime attribute assignment and removal on Python objects, critical for data pipelines that must handle schema drift, optional fields, or dynamic configuration. Instead of hard-coding all attributes at class definition, you can build objects that adapt to incoming data—essential when ETL sources add columns unexpectedly or configuration layers inject fields conditionally.

This matters because production pipelines encounter messy reality: third-party APIs evolve, CSV schemas shift mid-project, and config files specify optional enrichments. Without dynamic attribute manipulation, you either over-declare fields (cluttering your model with None defaults) or crash on unexpected input. Typed classes with `__slots__` or dataclasses are safer than dicts, but rigid—`setattr` and `delattr` let you keep type hints and IDE support while remaining flexible.

Breaks without it: you'll hardcode all possible fields upfront (bloating models), use fragile dicts everywhere (losing type checking), or raise errors on schema changes (causing pipeline failures mid-run). This forces you into choose-your-own-pain scenarios that slow debugging and hurt testability.

## Practice

**Problem:** A data pipeline ingests job postings from multiple sources. The core fact table has 6 columns, but different sources provide optional enrichment fields (e.g., `company_size`, `industry_code`, `salary_currency`). You need a typed `JobPosting` class that accepts any enrichment field, stores it safely, and validates that required fields exist—without crashing on unknown fields or forcing every enrichment to be `Optional`.

```python
from dataclasses import dataclass, field
from typing import Any

@dataclass
class JobPosting:
    job_id: str
    job_title_short: str
    salary_year_avg: float
    job_work_from_home: bool
    job_posted_date: str
    job_location: str
    _extras: dict = field(default_factory=dict)
    
    def __post_init__(self):
        # Validate required fields exist and are typed
        if not isinstance(self.job_id, str) or not self.job_id.strip():
            raise ValueError("job_id required and must be non-empty string")
        if self.salary_year_avg < 0:
            raise ValueError("salary_year_avg cannot be negative")
    
    def add_enrichment(self, name: str, value: Any) -> None:
        """Dynamically attach enrichment fields without polluting the core schema."""
        if name.startswith('_'):
            raise ValueError("enrichment field names cannot start with underscore")
        setattr(self, name, value)
        self._extras[name] = type(value).__name__
    
    def remove_enrichment(self, name: str) -> None:
        """Safely remove optional enrichment fields."""
        if name in self._extras:
            delattr(self, name)
            del self._extras[name]
        else:
            raise KeyError(f"enrichment field '{name}' not found")

# Usage in pipeline
posting = JobPosting(
    job_id="123", 
    job_title_short="Data Engineer",
    salary_year_avg=120000.0,
    job_work_from_home=True,
    job_posted_date="2024-01-15",
    job_location="Remote"
)

# Add optional enrichments from different sources
posting.add_enrichment("company_size", "1000+")
posting.add_enrichment("industry_code", "IT")

print(posting.company_size)  # "1000+"
print(posting._extras)  # {'company_size': 'str', 'industry_code': 'str'}

posting.remove_enrichment("industry_code")
# posting.industry_code now raises AttributeError, as intended
```

## Notes

- **Don't use `setattr` on `__dict__` directly in `__slots__` classes**—you'll get AttributeError. Reserve slots for core schema; use a dict field for dynamics (shown above with `_extras`).
- **Validation after `setattr`** is essential: a pipeline receiving `{"salary_year_avg": "NaN"}` or `{"job_work_from_home": "yes"}` can silently poison your data. Add a `__setattr__` hook or validation method post-assignment.
- **Connects to:** descriptor protocols (`__get__`/`__set__`), Pydantic's `extra='allow'` mode (which does this more safely), and schema evolution patterns in dbt or Great Expectations.
- **Watch for shadowing:** if you `setattr(obj, "job_id", new_value)` after construction, you bypass `__post_init__` checks. Consider a setter method with guards instead.
- **Revisit:** property decorators for computed attributes, `__getattr__` for lazy loading missing fields, and dataclass `field(metadata=...)` for tagging enrichments without hardcoding them.
