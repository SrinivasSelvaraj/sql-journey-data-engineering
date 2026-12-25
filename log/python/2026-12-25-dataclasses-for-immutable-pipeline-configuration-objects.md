---
date: 2026-12-25
phase: python
topic: dataclasses for immutable pipeline configuration objects
---

# dataclasses for immutable pipeline configuration objects

*Python for data engineering*

## Concept

A dataclass is a Python decorator that auto-generates `__init__`, `__repr__`, and `__eq__` methods for a class, reducing boilerplate. For pipeline configuration, using `@dataclass(frozen=True)` makes objects immutable—once created, their attributes cannot change. This matters because pipeline configs are passed through multiple stages (extract, transform, load); if a downstream function accidentally mutates the config, the entire pipeline's behavior becomes unpredictable. Without immutability, bugs hide in side effects; with it, you get a contract: "this config is reliable from start to finish." Frozen dataclasses also become hashable, so they can be used as dictionary keys or cached reliably.

Immutable configs pair with type hints to catch errors early. When your ETL job requires a database URL, batch size, and retry count, declaring these as typed fields in a frozen dataclass means mypy can validate them before runtime, and bad input (a string where an int is expected) fails at the boundary, not three stages into the pipeline. This is especially critical for data work, where silent type coercion can corrupt months of downstream analysis.

## Practice

**Problem:** You have a job postings pipeline that extracts records, filters by salary threshold, and loads to a warehouse. The config needs host, database, table name, minimum salary, and a date range. If any step accidentally modifies the config (e.g., changes the salary threshold mid-run), the audit trail becomes useless.

```python
from dataclasses import dataclass
from datetime import date

@dataclass(frozen=True)
class JobPostingsPipelineConfig:
    db_host: str
    db_name: str
    table_name: str
    min_salary_usd: int
    start_date: date
    end_date: date

# Usage
config = JobPostingsPipelineConfig(
    db_host="warehouse.internal",
    db_name="analytics",
    table_name="job_postings_fact",
    min_salary_usd=80000,
    start_date=date(2024, 1, 1),
    end_date=date(2024, 12, 31)
)

# This works: read config
print(f"Extracting from {config.db_host}/{config.db_name}")

# This fails at runtime with FrozenInstanceError—catches bugs early
# config.min_salary_usd = 50000  # ← Immutable; raises exception
```

## Notes

- **Mistake:** Declaring a mutable default (e.g., `filters: list = []`) in a dataclass; use `field(default_factory=list)` instead to avoid shared state across instances.
- **Mistake:** Forgetting `frozen=True` and assuming the config won't change; someone will mutate it in a helper function, and you'll spend hours debugging.
- **Connections:** Frozen dataclasses pair with Pydantic for validation (Pydantic adds schema checks, coercion, and error messages); also pairs with `functools.lru_cache` since immutability enables reliable caching.
- **Revisit:** Test that your pipeline fails *loudly* when config is invalid (use Pydantic or custom `__post_init__` checks); also check that every stage logs the config at the start, so audit trails are complete.
- **Adjacent:** `typing.NamedTuple` is similar but lighter-weight for simple cases; `attrs` library is more flexible if you outgrow dataclasses.
