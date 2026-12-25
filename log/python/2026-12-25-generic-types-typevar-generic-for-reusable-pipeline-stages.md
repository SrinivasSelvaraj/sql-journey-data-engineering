---
date: 2026-12-25
phase: python
topic: Generic types: TypeVar, Generic for reusable pipeline stages
---

# Generic types: TypeVar, Generic for reusable pipeline stages

*Python for data engineering*

## Concept

Generic types in Python let you write pipeline stages that work with *any* data shape while remaining fully type-checked. `TypeVar` defines a placeholder type variable; `Generic[T]` lets a class accept and return that variable consistently. Without generics, you either write separate `PipelineStage_Int`, `PipelineStage_String`, `PipelineStage_DataFrame` classes, or you lose type safety entirely by using `Any`. In data pipelines, this matters because stages (validators, transformers, loaders) are reused across different schemas—job postings, user events, financial records—and catching a type mismatch at dev time, not in production, saves debugging hours. When you pass a `List[Dict]` into a stage expecting `DataFrame`, or chain incompatible transforms, an untyped pipeline fails silently until data corruption occurs.

## Practice

**Problem:** You have a `FilterPipeline` stage that removes null salary records. It needs to work on any tabular input (dict, DataFrame, Polars), pass through its filtered output to the next stage, and maintain type safety so the next stage knows what it received.

```python
from typing import TypeVar, Generic, List

T = TypeVar('T')  # Placeholder for any data type

class FilterPipeline(Generic[T]):
    def __init__(self, predicate):
        self.predicate = predicate
    
    def execute(self, data: T) -> T:
        if isinstance(data, list):
            return [row for row in data if self.predicate(row)]  # type: ignore
        elif hasattr(data, 'filter'):  # Polars/pandas
            return data.filter(self.predicate)  # type: ignore
        return data

# Usage with type safety
job_dicts: List[dict] = [{"job_id": 1, "salary_year_avg": 120000}, {"job_id": 2, "salary_year_avg": None}]
filter_stage: FilterPipeline[List[dict]] = FilterPipeline(lambda x: x.get("salary_year_avg") is not None)
filtered: List[dict] = filter_stage.execute(job_dicts)  # Type checker knows output is List[dict]
```

## Notes

- **Bound TypeVars** (`T = TypeVar('T', bound=DataFrame)`) restrict generics to a base class, forcing all inputs to inherit from it—useful for homogeneous pipelines but loses flexibility for mixed data types.
- **Protocol pattern** (PEP 544) is often better than Generic for duck-typing stages; define a `Filterable` protocol and any class with a `.filter()` method works, without inheritance.
- Avoid `# type: ignore` by using **overloads** (`@overload`) to define separate type signatures for each data type your stage handles; mypy will enforce them.
- **Generic + dataclass** is powerful: `@dataclass; class Stage(Generic[T]):` lets you template entire config objects, not just methods.
- Revisit: protocol-based composition, PEP 695 (`type` keyword in Python 3.12+) for cleaner generic syntax, and functional pipelines with `Callable[[T], U]` chaining.
