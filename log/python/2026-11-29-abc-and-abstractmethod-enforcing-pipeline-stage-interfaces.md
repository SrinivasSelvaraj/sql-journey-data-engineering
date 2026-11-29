---
date: 2026-11-29
phase: python
topic: ABC and abstractmethod: enforcing pipeline stage interfaces
---

# ABC and abstractmethod: enforcing pipeline stage interfaces

*Python for data engineering*

## Concept

Abstract base classes (ABC) and `@abstractmethod` define contracts that pipeline stages must fulfill. When you inherit from ABC and decorate methods with `@abstractmethod`, Python prevents instantiation of incomplete implementations—catching design errors at definition time, not runtime. This matters because data pipelines chain stages (extract → transform → load); if one stage has a broken or missing interface, the whole pipeline fails silently or crashes mid-execution after processing thousands of records.

Without ABC enforcement, a developer can write a `Transform` class that forgets to implement `execute()`, and the error only surfaces when that stage runs in production. With ABC, the error happens immediately: `TypeError: Can't instantiate abstract class Transform with abstract method execute`. For pipelines handling sensitive data or running on schedules, catching interface violations early prevents corrupted loads and wasted compute.

The practical win: ABC forces contract compliance. Every pipeline stage inherits from a base, defines required methods (`extract`, `transform`, `load`), and declares optional hooks (`validate`, `rollback`). Type hints + abstract methods = self-documenting code that linters and type checkers can verify before a single record moves.

## Practice

**Problem:** You have a fact table `job_postings_fact` and need to build a reusable pipeline that extracts from multiple sources, filters salaries and locations, and loads. Without a stage contract, different developers write incompatible extractors—some return DataFrames, others return lists of dicts. The load stage crashes because it expects a schema attribute that the transform stage never attached.

```python
from abc import ABC, abstractmethod
from typing import Any
from dataclasses import dataclass

@dataclass
class StageOutput:
    data: Any
    schema: dict
    row_count: int

class PipelineStage(ABC):
    @abstractmethod
    def execute(self, input_data: StageOutput | None) -> StageOutput:
        """All stages must accept optional input and return typed output."""
        pass

class ExtractJobPostings(PipelineStage):
    def execute(self, input_data: None) -> StageOutput:
        df = read_sql("SELECT * FROM raw_job_postings")
        return StageOutput(
            data=df,
            schema={"job_id": "int", "salary_year_avg": "float", "job_location": "str"},
            row_count=len(df)
        )

class TransformSalaryFilter(PipelineStage):
    def execute(self, input_data: StageOutput) -> StageOutput:
        df = input_data.data
        filtered = df[df['salary_year_avg'].notna() & (df['salary_year_avg'] > 50000)]
        return StageOutput(
            data=filtered,
            schema=input_data.schema,
            row_count=len(filtered)
        )

class LoadJobFact(PipelineStage):
    def execute(self, input_data: StageOutput) -> StageOutput:
        write_to_warehouse(input_data.data, "job_postings_fact", input_data.schema)
        return StageOutput(data=None, schema=input_data.schema, row_count=input_data.row_count)

# This now fails immediately if any stage forgets execute() or returns wrong type:
stages = [ExtractJobPostings(), TransformSalaryFilter(), LoadJobFact()]
```

## Notes

- **Mistake: forgetting the `pass` statement** in abstract method bodies. Use `pass` or `...` (ellipsis); the method body is intentionally empty—the subclass provides implementation.
- **Mistake: instantiating ABC directly.** `PipelineStage()` raises `TypeError` immediately. This is the feature, not a bug; it prevents half-built pipelines.
- **Adjacent topic:** dataclasses and NamedTuple work well with ABC to standardize stage outputs; consider using `StageOutput` as a protocol if stages have different output types.
- **Revisit:** typing and runtime validation. ABC enforces *structure* (methods exist); `pydantic` or type hints enforce *data shape* (fields are correct type). Use both.
- **Common pattern:** chain stages with a simple executor loop: `output = None; [output := stage.execute(output) for stage in stages]`. The `PipelineStage` contract makes this loop robust.
