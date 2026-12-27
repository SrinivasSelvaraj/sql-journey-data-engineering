---
date: 2026-12-27
phase: python
topic: typing.TypeGuard for custom type predicates
---

# typing.TypeGuard for custom type predicates

*Python for data engineering*

## Concept

`TypeGuard` is a type hint that lets you write custom type predicates—functions that narrow types for the type checker. When you return `TypeGuard[SomeType]` instead of plain `bool`, mypy and pyright understand that if your function returns `True`, the input is guaranteed to be `SomeType`. This is essential in data pipelines where you filter, validate, or transform records; without it, the type checker can't track that you've already proven a value is safe to use as a specific type.

The problem arises when you write validation functions that return `bool`. The type checker sees: "this function might return True or False, but I don't know what that tells me about the input." So downstream code that depends on the validation still needs defensive checks or casts. Without `TypeGuard`, you lose the ability to prove to your static analyzer that bad input has been filtered out—leading to either dead `isinstance` checks in every consumer or silent type-safety gaps that tests must catch.

Using `TypeGuard` correctly means the type checker itself becomes a tool for enforcing data quality: validated records carry proof through the pipeline, and you can't accidentally use unvalidated data where validated data is required.

## Practice

**Problem:** You ingest job postings and need to filter for rows where `salary_year_avg` is not null and not negative, then pass only those valid records downstream for analysis. Without type narrowing, the analyzer downstream still treats `salary_year_avg` as `Optional[float]`.

```python
from typing import TypeGuard

def is_valid_salary_record(
    record: dict[str, any]
) -> TypeGuard[dict[str, int | str | bool | str]]:
    """Narrow dict to one where salary_year_avg is a positive float."""
    return (
        "salary_year_avg" in record
        and isinstance(record["salary_year_avg"], (int, float))
        and record["salary_year_avg"] > 0
    )

# In pipeline:
all_postings: list[dict] = load_postings()
valid_postings = [p for p in all_postings if is_valid_salary_record(p)]

# Type checker now knows valid_postings contains only records with valid salary
for posting in valid_postings:
    salary = posting["salary_year_avg"]  # No Optional warning
    compute_percentile(salary)
```

## Notes

- **Common mistake:** returning `bool` when you mean `TypeGuard[T]`—looks identical at runtime, fails silently for type checking. Use `-> TypeGuard[...]` explicitly.
- **Chaining guards:** compose multiple predicates (`is_valid_salary` AND `has_location`) by calling them sequentially; each narrows the type further.
- **Works with protocols:** define a `TypeGuard` for a custom `Protocol` (e.g., `RemoteJobRecord`) to validate structural contracts, not just field presence.
- **Runtime cost:** `TypeGuard` is a type hint only; validation logic still runs. It's not a performance tool—it's a communication tool between your validator and the type checker.
- **Relates to:** `isinstance()` checks (the runtime equivalent), `Literal` types (narrow even further post-validation), and `assert` statements (another way to narrow, but weaker for static analysis).
