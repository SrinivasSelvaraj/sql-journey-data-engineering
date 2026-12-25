---
date: 2026-12-25
phase: python
topic: Protocol types for structural typing without inheritance
---

# Protocol types for structural typing without inheritance

*Python for data engineering*

## Concept

Structural typing (also called duck typing or protocol-based typing) validates that an object *has the right shape* rather than *inherits from a specific class*. In Python, `typing.Protocol` lets you define an interface without creating a base class—your data pipeline functions accept anything that implements the required methods, regardless of its actual class hierarchy. This matters enormously in data engineering because you often receive data from multiple sources (CSV, JSON APIs, databases, Parquet files) with different underlying types but identical logical structure. Without protocols, you'd either force every input through a single class (brittle) or write type-agnostic code that IDEs can't validate (unsafe). Protocols let you say "I need an object with `.read()` and `.seek()` methods"—a file, a BytesIO buffer, or a custom S3Reader all satisfy that contract without sharing inheritance.

## Practice

**Problem:** Your ingestion pipeline accepts job posting data from three sources: a CSV file object, a PostgreSQL cursor, and a JSON API response dict. Each has different methods, but all contain the same fields: `job_id`, `job_title_short`, `salary_year_avg`, `job_work_from_home`, `job_posted_date`, `job_location`. You need a type-safe function that validates and normalizes data from any of these without rewriting logic three times.

```python
from typing import Protocol, Iterator, Any
from datetime import date

class JobPostingRow(Protocol):
    """Any object providing job posting data structurally."""
    def __getitem__(self, key: str) -> Any:
        ...

def normalize_job_posting(row: JobPostingRow) -> dict:
    """
    Accept CSV dict rows, database cursor rows, or JSON API objects.
    All must provide subscript access to required fields.
    """
    return {
        "job_id": int(row["job_id"]),
        "job_title_short": str(row["job_title_short"]).strip(),
        "salary_year_avg": float(row["salary_year_avg"]) if row["salary_year_avg"] else None,
        "job_work_from_home": bool(row["job_work_from_home"]),
        "job_posted_date": date.fromisoformat(str(row["job_posted_date"])),
        "job_location": str(row["job_location"]).strip() or "Remote",
    }

# Works with all three sources without subclassing
import csv
with open("jobs.csv") as f:
    reader = csv.DictReader(f)
    for row in reader:
        normalized = normalize_job_posting(row)  # row is dict-like

cursor.execute("SELECT * FROM job_postings_fact")
for row in cursor:
    normalized = normalize_job_posting(row)  # row is cursor tuple/dict

api_response = requests.get(api_url).json()
for row in api_response["jobs"]:
    normalized = normalize_job_posting(row)  # row is nested dict
```

## Notes

- **Mistake:** Defining `Protocol` but then checking `isinstance(obj, MyProtocol)`—protocols are *structural only*, `isinstance` won't work. Use type checkers (mypy, pyright) for validation at development time, not runtime.
- **Adjacent concept:** `typing.runtime_checkable` lets you use `isinstance()` with protocols, but adds overhead; prefer compile-time checking in pipelines where performance matters.
- **Testing angle:** Protocols make mocking trivial—create a minimal stub object with just the required methods, pass it to your function, and verify behavior without touching real databases or APIs.
- **Common error:** Forgetting that protocols are *implicit*—a class doesn't declare it implements a protocol; if it has the right shape, it's compatible. This breaks type safety if you misname a field.
- **Worth revisiting:** Combine protocols with `@dataclass` for input validation; use `pydantic.BaseModel` when you need runtime schema enforcement (coercion, rejection rules, error messages) in production pipelines.
