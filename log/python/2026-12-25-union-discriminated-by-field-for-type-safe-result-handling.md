---
date: 2026-12-25
phase: python
topic: Union discriminated by field for type-safe result handling
---

# Union discriminated by field for type-safe result handling

*Python for data engineering*

## Concept

A discriminated union uses a tag field to safely distinguish between different data shapes at runtime, enabling type-safe handling of heterogeneous results. In data pipelines, you often encounter ambiguous or multi-modal data: a salary field might be annual, hourly, or missing; a location might be a city string, coordinates, or null. Without discrimination, you either collapse these into a single unsafe type or lose the distinction entirely. With a discriminator field, your code becomes explicit about which shape it's handling, and static type checkers (mypy, pyright) can verify you've handled all cases before the pipeline touches production data.

This matters most when you're chaining transformations and need to handle failures gracefully. If your SQL query returns job postings with *either* a valid salary_year_avg *or* an error message in that column, a discriminated union lets you encode "this row succeeded" or "this row failed" as part of the type itself. Without it, you're left with nullable fields and runtime isinstance checks scattered throughout your code—a recipe for silent data loss or crashes mid-pipeline.

## Practice

**Problem:** Your ETL reads `job_postings_fact`, but salary_year_avg may be populated, zero, or genuinely unknown. You need to pass downstream only rows you're confident about, logging discards by reason. How do you encode "valid salary," "zero salary," and "unknown salary" such that every transformation knows what it received?

```sql
-- Transform to a discriminated result
SELECT
  job_id,
  job_title_short,
  job_location,
  job_posted_date,
  CASE
    WHEN salary_year_avg > 0 THEN 'valid_salary'
    WHEN salary_year_avg = 0 THEN 'zero_salary'
    WHEN salary_year_avg IS NULL THEN 'unknown_salary'
  END AS salary_status,
  salary_year_avg,
  job_work_from_home
FROM job_postings_fact
WHERE job_posted_date >= CURRENT_DATE - INTERVAL 30 DAY;
```

Then in Python:
```python
from typing import Union
from dataclasses import dataclass

@dataclass
class ValidSalary:
    status: str = "valid_salary"
    salary_year_avg: int

@dataclass
class UnknownSalary:
    status: str = "unknown_salary"
    salary_year_avg: None = None

SalaryResult = Union[ValidSalary, UnknownSalary]

def process_row(row: dict) -> SalaryResult:
    if row["salary_status"] == "valid_salary":
        return ValidSalary(salary_year_avg=row["salary_year_avg"])
    return UnknownSalary()

# Type checker ensures you handle both branches
result = process_row(row)
match result:
    case ValidSalary(s):
        print(f"Pipeline salary: {s.salary_year_avg}")
    case UnknownSalary():
        logger.warning("Skipping row: no salary data")
```

## Notes

- **Common mistake:** Using a single nullable field instead of discriminating. `salary_year_avg: int | None` doesn't tell you *why* it's None; a discriminator (`status` field) makes the semantic explicit and survives schema changes.
- **Static typing advantage:** Mypy will reject code that forgets to handle one branch of the union; this catches logic bugs before you run the pipeline.
- **Adjacent topics:** This pattern pairs well with pydantic models for validation, `typing.Literal` for stricter status enums, and Python 3.10+ `match` statements for exhaustive case handling.
- **SQL design:** Always include a reason or category column; raw nulls are ambiguous. Use CASE to construct discriminators at query time so Python receives well-formed, unambiguous data.
- **Revisit:** How discriminated unions integrate with error handling (Result types) and when to discriminate in SQL vs. Python—pushing logic to SQL is safer for large datasets but sometimes clearer in Python for complex multi-step logic.
