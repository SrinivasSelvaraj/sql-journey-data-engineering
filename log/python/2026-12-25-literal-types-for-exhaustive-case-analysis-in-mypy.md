---
date: 2026-12-25
phase: python
topic: Literal types for exhaustive case analysis in mypy
---

# Literal types for exhaustive case analysis in mypy

*Python for data engineering*

## Concept

Literal types in Python allow you to declare that a variable can only hold specific, fixed values—not just any string or int. When combined with mypy's type checking, this enables *exhaustive case analysis*: the type checker forces you to handle every possible value in a union of Literals, catching missing branches at development time rather than in production.

This matters in data pipelines because workflows often branch on categorical columns or configuration flags. Without Literals, you can silently miss a job status or employment type. With Literals, mypy verifies that your transformations, filters, and routing logic cover all cases. For example, if `job_work_from_home` is `Literal[True, False]` and you only handle `True`, mypy will error.

The cost of missing a case in a pipeline is high: bad data flows downstream, models train on incomplete distributions, and debuggingoccurs at the warehouse level instead of the code editor. Literal types shift that catch left, into the editor.

## Practice

**Problem:** You have a fact table with job postings. You need to route records into three buckets for downstream processing: remote jobs (fully work-from-home), hybrid roles, and office-only. The source data has a boolean `job_work_from_home` column, but you also receive a nullable `work_arrangement` text field that may contain `"remote"`, `"hybrid"`, `"onsite"`, or `None`. Write a type-safe router that exhaustively handles both inputs and fails to compile if a case is unhandled.

```python
from typing import Literal
from dataclasses import dataclass

WorkArrangement = Literal["remote", "hybrid", "onsite"]
RouteDestination = Literal["remote_bucket", "hybrid_bucket", "office_bucket"]

@dataclass
class JobPosting:
    job_id: int
    job_work_from_home: bool
    work_arrangement: WorkArrangement | None

def route_posting(posting: JobPosting) -> RouteDestination:
    if posting.work_arrangement is None:
        if posting.job_work_from_home:
            return "remote_bucket"
        else:
            return "office_bucket"
    
    arrangement: WorkArrangement = posting.work_arrangement
    match arrangement:
        case "remote":
            return "remote_bucket"
        case "hybrid":
            return "hybrid_bucket"
        case "onsite":
            return "office_bucket"
        # mypy: error if any Literal case is missing
```

mypy validates that the `match` block covers all three `WorkArrangement` values and that all code paths return a valid `RouteDestination`. Add a new arrangement value later and mypy will immediately flag unhandled branches.

## Notes

- **Never use bare strings for categorical data in pipelines.** Define `WorkStatus = Literal["active", "inactive", "paused"]` once, reuse it everywhere. Typos become compile errors, not silent data loss.
- **Exhaustiveness checking requires structural coverage.** A `match` or series of `if isinstance` checks with Literal types is clearest; nested if-else without full coverage still allows mypy to pass. Use `match` statements when possible.
- **Combine Literals with TypedDict for row schemas.** A `JobRow = TypedDict(...)` with Literal-typed fields integrates exhaustive checking into your entire ETL pipeline, from ingestion through transformation.
- **Revisit union narrowing.** After `if posting.work_arrangement is not None`, mypy narrows the type from `WorkArrangement | None` to `WorkArrangement`. This narrowing is what powers exhaustiveness.
- **Watch for string enums vs. Literals.** `StrEnum` and `Enum` are more verbose but worthwhile for larger categorical sets; Literals shine for small, immutable sets of options (≤5–10 values).
