---
date: 2026-12-28
phase: python
topic: ABC abstractmethod for enforcing subclass contracts
---

# ABC abstractmethod for enforcing subclass contracts

*Python for data engineering*

## Concept

The `ABC` (Abstract Base Class) module enforces that subclasses implement required methods, preventing incomplete implementations from running. When you define a method with `@abstractmethod`, any attempt to instantiate a subclass that doesn't implement it raises `TypeError` at import or init time—not at the moment a missing method is called. This catches contract violations early.

In data pipelines, this matters because extractors, transformers, and loaders often share a common interface. Without `ABC`, a developer might forget to implement `transform()` in a new loader class, and the pipeline fails mid-run on real data. With `ABC`, the error happens before any test or production job starts.

Without enforcement, bad implementations slip through: a subclass might define `transform(self, df)` but the parent expected `transform(self, df: pd.DataFrame) -> pd.DataFrame`. Type hints help, but `@abstractmethod` makes the contract legally binding—your code won't even import if you break it.

## Practice

**Problem:** You have multiple data source connectors (Postgres, CSV, API) that must all implement `fetch()` and `validate()`. A new team member adds an S3 connector but forgets `validate()`. The pipeline runs for hours before hitting unvalidated corrupted data.

```sql
-- Not SQL, but the Python solution:
from abc import ABC, abstractmethod
import pandas as pd

class DataSource(ABC):
    @abstractmethod
    def fetch(self) -> pd.DataFrame:
        """Return raw data."""
        pass
    
    @abstractmethod
    def validate(self, df: pd.DataFrame) -> bool:
        """Return True if data passes checks."""
        pass

class PostgresSource(DataSource):
    def fetch(self) -> pd.DataFrame:
        return pd.read_sql("SELECT * FROM jobs", conn)
    
    def validate(self, df: pd.DataFrame) -> bool:
        return not df.isnull().any().any()

class S3Source(DataSource):
    def fetch(self) -> pd.DataFrame:
        return pd.read_parquet("s3://bucket/jobs.parquet")
    
    # Forgot validate() — TypeError on instantiation, caught immediately.

# This fails at import time:
# source = S3Source()  # TypeError: Can't instantiate abstract class S3Source
```

## Notes

- **Mistake:** Using `@abstractmethod` without inheriting from `ABC`—the decorator alone doesn't prevent instantiation. Always do `class MyClass(ABC):`.
- **Mistake:** Defining an abstract method but not calling it in tests—stub it in a test fixture so your test suite stays honest.
- **Adjacent topic:** Protocol (typing module) offers structural subtyping as an alternative—useful when you can't modify base classes or work across libraries.
- **Adjacent topic:** `@abstractproperty` and `@abstractstaticmethod` enforce contracts on properties and static methods; rare but useful for config keys that subclasses must define.
- **Revisit:** Combine with `typing.Protocol` and `runtime_checkable` when building plugin systems where third-party code must conform to your pipeline interface.
