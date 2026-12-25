---
date: 2026-12-25
phase: python
topic: attrs and evolve for frozen configuration management
---

# attrs and evolve for frozen configuration management

*Python for data engineering*

## Concept

`attrs` is a Python library that generates boilerplate for classes—`__init__`, `__repr__`, `__eq__`—while `evolve()` creates modified copies of immutable instances. Together they enable frozen configuration objects that are safe to pass through pipelines: once created, they cannot be mutated, so you know exactly what parameters a transform received. This matters in data engineering because pipelines are non-deterministic nightmares without it; a shared config dict mutated halfway through a job run will silently corrupt downstream tasks.

Without frozen configs, you debug for hours wondering why a table suddenly used the wrong batch window or connection pool size, only to find some task mutated a global. With `@attrs.define(frozen=True)`, you get immutability by default, type hints baked in, and readable equality checks. `evolve()` replaces tedious copy-with-changes patterns: instead of `Config(**{**old_config.__dict__, 'timeout': 60})`, you write `attrs.evolve(old_config, timeout=60)`.

The pain point is real in production: configuration leaks across job boundaries, tests fail because they share mutable state, and rollback becomes impossible because you don't know what config ran. Frozen attrs forces you to be explicit about every configuration change and makes it auditable.

## Practice

**Problem:** You need to load job postings from a data source, but different environments (dev, staging, prod) require different batch sizes, date ranges, and retry policies. A single config object must flow through extract → validate → load stages without being mutated. Additionally, tests must be able to create lightweight config variants without boilerplate.

```python
from datetime import date, timedelta
import attrs

@attrs.define(frozen=True)
class JobPostingsConfig:
    source_db: str
    batch_size: int = 1000
    max_retries: int = 3
    lookback_days: int = 7
    min_salary_threshold: float = 0.0
    is_production: bool = False
    
    @property
    def lookback_start_date(self) -> date:
        return date.today() - timedelta(days=self.lookback_days)

# Production config
prod_config = JobPostingsConfig(
    source_db="prod_warehouse",
    batch_size=5000,
    is_production=True
)

# Test variant: evolve instead of mutating
test_config = attrs.evolve(
    prod_config,
    source_db="test_warehouse",
    batch_size=100,
    is_production=False
)

# Frozen prevents accidental mutation
# prod_config.batch_size = 999  # ❌ FrozenInstanceError
```

## Notes

- **Mistake:** Using `frozen=True` with mutable defaults (lists, dicts). Use `attrs.field(factory=...)` instead: `tags: list[str] = attrs.field(factory=list)`.
- **Mistake:** Mixing `attrs` classes with non-attrs classes in a pipeline; type checkers lose track. Keep the boundary clean—config in, config out.
- **Connection to dataclasses:** Python 3.10+ `dataclasses` also supports `frozen=True`, but `attrs` has better defaults, easier validation hooks, and cleaner serialization for configs you log or archive.
- **Worth revisiting:** Combine with Pydantic for config loading from YAML/JSON with validation; `attrs` shines for in-memory immutability, Pydantic for untrusted input boundaries.
- **Audit trail:** Frozen configs make it safe to store `(config, result)` pairs; you can prove what ran and replay it exactly.
