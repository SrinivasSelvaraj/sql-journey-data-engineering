---
date: 2026-12-27
phase: python
topic: typing.cast for type narrowing without runtime cost
---

# typing.cast for type narrowing without runtime cost

*Python for data engineering*

## Concept

`typing.cast()` is a type checker directive that tells mypy, pyright, or other static analyzers "trust me, this value is this type" *without* performing any runtime conversion or validation. It exists because sometimes the runtime type is correct, but the type checker cannot prove it—yet you need the code to pass static analysis and remain type-safe.

In data engineering pipelines, this appears frequently when unpacking heterogeneous data sources (JSON, Parquet, database cursors) where you know the schema guarantees a certain type, but the deserializer returns `Any`. Without `cast()`, you either suppress type errors (losing safety) or add redundant runtime checks (losing performance). With `cast()`, you document your assumption and let type checking pass cleanly.

The cost of *not* using `cast()` appropriately is threefold: (1) you silence type errors with `# type: ignore`, losing visibility into actual type mismatches, (2) you add defensive `isinstance()` checks that execute on every row, (3) you create cognitive friction for teammates reading `Any` throughout the pipeline. `cast()` solves this by being explicit and free.

## Practice

**Problem:** You're reading job postings from a JSON API endpoint that returns `dict[str, Any]`. You know `salary_year_avg` is always a float when present, but the type checker sees `Any`. You need to build a strongly-typed DataFrame column without runtime overhead.

```python
from typing import cast
import json
from datetime import date

raw_postings: dict[str, Any] = json.load(fp)  # API response

salary_values: list[float] = [
    cast(float, posting.get("salary_year_avg"))
    for posting in raw_postings["jobs"]
    if posting.get("salary_year_avg") is not None
]

posted_dates: list[date] = [
    cast(date, datetime.fromisoformat(posting["posted_date"]).date())
    for posting in raw_postings["jobs"]
]
```

The `cast()` calls tell mypy "this `Any` value is definitely a `float`/`date`" without wrapping in `float()` or `date()` constructors. The type checker is satisfied; the runtime simply passes the reference through unchanged.

## Notes

- **Cast is not conversion**: `cast(int, "123")` does not call `int()`. It only changes what the type checker thinks. If you need actual conversion, use `int()` or a constructor—and then `cast()` becomes unnecessary because the constructor already proves the type.

- **Pair with schema validation**: `cast()` documents your assumption but doesn't enforce it. Use Pydantic, dataclass validation, or SQL schema checks upstream so your assumption holds at runtime.

- **Adjacent pattern—TypeGuard**: For reusable type-narrowing logic, write a custom `TypeGuard` function instead of sprinkling `cast()` throughout. Example: `def is_non_null_float(x: Any) -> TypeGuard[float]: return isinstance(x, float)`.

- **Common mistake—over-casting**: Casting after `isinstance()` is redundant. If you've already checked `if isinstance(x, float)`, the type checker narrows automatically; don't then `cast(float, x)`.

- **Mypy strict mode**: Enable `--strict` to catch cases where `cast()` is hiding real type errors. Use it in CI to prevent silent type unsafety.
