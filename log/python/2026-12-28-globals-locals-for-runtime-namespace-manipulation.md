---
date: 2026-12-28
phase: python
topic: globals(), locals() for runtime namespace manipulation
---

# globals(), locals() for runtime namespace manipulation

*Python for data engineering*

## Concept

`globals()` and `locals()` return dictionaries of the current namespace—global and local scope respectively. In data pipelines, they're useful for runtime introspection: checking what variables exist, dynamically accessing them, or building configuration maps without hardcoding keys. However, they're a code smell in production. They make logic implicit, break static analysis, complicate testing, and obscure data flow.

The real value is *defensive* use: detecting missing environment variables before pipeline execution, validating that required columns are bound to variables, or introspecting dynamically-loaded config. Without namespace awareness, you catch errors late—after partial compute or data corruption. With it, you can fail fast and explicitly.

The danger: using `globals()` to auto-wire dependencies or conditionally execute steps creates unmaintainable, untestable code. Modern alternatives (dataclasses, pydantic, dependency injection) are almost always better. Use `globals()`/`locals()` only when you have no static alternative.

## Practice

**Problem:** A data pipeline loads job posting facts. Configuration comes from environment variables (`DB_HOST`, `TABLE_NAME`, `BATCH_SIZE`). Before running any ETL, validate that all required env vars are bound and non-empty. If any are missing, halt with a clear error message listing what's absent.

```python
import os
from typing import List

REQUIRED_ENV_VARS = ["DB_HOST", "TABLE_NAME", "BATCH_SIZE"]

def validate_config() -> None:
    missing = [var for var in REQUIRED_ENV_VARS if not os.getenv(var)]
    if missing:
        raise EnvironmentError(
            f"Missing required environment variables: {', '.join(missing)}"
        )

# Alternative: introspect locals() for a typed config object
from dataclasses import dataclass

@dataclass
class PipelineConfig:
    db_host: str
    table_name: str
    batch_size: int

def load_config_from_env() -> PipelineConfig:
    cfg = PipelineConfig(
        db_host=os.getenv("DB_HOST") or "",
        table_name=os.getenv("TABLE_NAME") or "",
        batch_size=int(os.getenv("BATCH_SIZE", "1000")),
    )
    if not cfg.db_host or not cfg.table_name:
        raise ValueError("db_host and table_name cannot be empty")
    return cfg

# Usage in pipeline
config = load_config_from_env()
```

## Notes

- **Mistake:** Using `globals()['var']` to retrieve computed column names dynamically. Use a dict or named tuple instead—it's explicit and testable.
- **Mistake:** Calling `locals()` inside a function expecting it to mutate caller scope. It doesn't. Local assignment is *always* scoped to the function; use return values or `nonlocal` instead.
- **Connection:** Namespace introspection is closely tied to `inspect` module (frame inspection, signature binding) and `importlib` (dynamic imports). For config management, prefer `pydantic` or `dataclasses`—they validate at definition time, not runtime.
- **Revisit:** Frame inspection (`inspect.currentframe()`) is riskier and slower than `globals()`/`locals()` but sometimes necessary for advanced logging or decorators. Avoid unless debugging.
- **Testing:** Any code that calls `globals()` or `locals()` becomes harder to unit test in isolation. Inject dependencies or accept explicit parameters instead.
