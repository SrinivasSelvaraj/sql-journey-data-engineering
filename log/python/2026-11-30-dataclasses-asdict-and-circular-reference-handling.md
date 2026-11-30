---
date: 2026-11-30
phase: python
topic: dataclasses.asdict() and circular reference handling
---

# dataclasses.asdict() and circular reference handling

*Python for data engineering*

## Concept

`dataclasses.asdict()` converts a dataclass instance into a dictionary by recursively traversing its fields. This is essential in data pipelines when you need to serialize dataclass objects for logging, validation, database insertion, or API payloads—especially when working with nested structures. However, circular references (where object A contains object B, and B references back to A) cause `asdict()` to enter infinite recursion and crash with a `RecursionError`. Without explicit handling, a pipeline processing self-referential domain models—like an Employee dataclass that references a Manager (also an Employee)—will fail silently during transformation. The problem intensifies in ETL workflows where you can't manually inspect every object before serialization.

## Practice

**Problem:** You're building a data pipeline that loads job postings from a web scraper into a SQL warehouse. The scraper returns nested dataclass objects where `JobPosting` contains a `Company` object, and `Company` contains a list of `JobPosting` objects (representing the company's other openings). When you call `asdict(posting)` to transform it for `job_postings_fact`, it hangs indefinitely.

```python
from dataclasses import dataclass, asdict, field
from typing import Optional, List

@dataclass
class Company:
    company_id: int
    company_name: str
    postings: List['JobPosting'] = field(default_factory=list)

@dataclass
class JobPosting:
    job_id: int
    job_title_short: str
    salary_year_avg: Optional[int]
    job_work_from_home: bool
    job_posted_date: str
    job_location: str
    company: Optional[Company] = None

# Circular reference: company.postings contains self
posting = JobPosting(
    job_id=1,
    job_title_short="Data Engineer",
    salary_year_avg=120000,
    job_work_from_home=True,
    job_posted_date="2024-01-15",
    job_location="Remote",
    company=Company(company_id=42, company_name="TechCorp")
)
posting.company.postings.append(posting)  # Circular reference

# Solution: Use dict_factory with cycle detection
def safe_asdict(obj, seen=None):
    """Convert dataclass to dict, stopping at circular references."""
    if seen is None:
        seen = set()
    
    obj_id = id(obj)
    if obj_id in seen:
        return f"<circular ref: {type(obj).__name__}>"
    
    if hasattr(obj, '__dataclass_fields__'):
        seen.add(obj_id)
        result = {}
        for field_name, field_obj in obj.__dataclass_fields__.items():
            value = getattr(obj, field_name)
            if hasattr(value, '__dataclass_fields__'):
                result[field_name] = safe_asdict(value, seen)
            elif isinstance(value, list):
                result[field_name] = [safe_asdict(v, seen) if hasattr(v, '__dataclass_fields__') else v for v in value]
            else:
                result[field_name] = value
        seen.discard(obj_id)
        return result
    return obj

# Safe transformation for warehouse insert
posting_dict = safe_asdict(posting)
# Extract only columns needed for job_postings_fact
fact_row = {
    'job_id': posting_dict['job_id'],
    'job_title_short': posting_dict['job_title_short'],
    'salary_year_avg': posting_dict['salary_year_avg'],
    'job_work_from_home': posting_dict['job_work_from_home'],
    'job_posted_date': posting_dict['job_posted_date'],
    'job_location': posting_dict['job_location']
}
```

## Notes

- **Mistake:** Calling `asdict()` blindly on web-scraped or API-sourced dataclasses without understanding the object graph; always audit external data structures first.
- **Adjacent topic:** `dataclasses.replace()` and field exclusion using `field(init=False)` can prevent building circular references in the first place—prefer prevention over detection.
- **Testing strategy:** Unit tests for serialization logic should include synthetic circular references to catch these bugs before production; use `pytest.fixture` to build problematic object graphs.
- **Performance note:** Cycle detection via `id(obj)` in a `seen` set is O(n) but adds overhead; for large pipelines, consider excluding circular fields with `field(repr=False, metadata={'skip_serialize': True})`.
- **Revisit:** This connects to Pydantic's `model_dump()` (which handles cycles more elegantly) and JSON encoder custom handlers—consider whether a lightweight validation library suits your pipeline better than raw dataclasses.
