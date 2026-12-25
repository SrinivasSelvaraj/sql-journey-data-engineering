---
date: 2026-12-25
phase: python
topic: Enums for state machines: pipeline status, job states
---

# Enums for state machines: pipeline status, job states

*Python for data engineering*

## Concept

Enums model a closed, known set of values—like pipeline states (`PENDING`, `RUNNING`, `FAILED`, `SUCCESS`) or job states (`QUEUED`, `PROCESSING`, `COMPLETED`)—as a first-class type rather than raw strings. This prevents typos and invalid transitions; a pipeline can only be in one of your defined states, not accidentally `"sucess"` or `"stalled"`. In Python's `enum.Enum`, each state becomes a named constant with identity and type safety.

This matters because data pipelines are fragile: a misspelled state string silently breaks monitoring logic, retry handlers, and alerting. Without enums, you rely on string matching across multiple modules—hard to refactor, easy to miss. With enums, your IDE catches mistakes at write-time, type checkers (`mypy`) catch them before tests run, and your code is self-documenting.

Breaks without it: state comparisons become fragile (`if status == "running"` vs `if status == "RUNNING"`), you can assign nonsense values, and refactoring state names requires grep-and-pray across the codebase.

## Practice

**Problem:** A job ETL pipeline processes records through stages. You need to track each job's state (submitted, validating, loading, completed, failed) and log state transitions. Currently, states are strings scattered across the code, causing silent bugs when typos slip in.

```python
from enum import Enum
from dataclasses import dataclass
from datetime import datetime
from typing import Optional

class JobState(Enum):
    SUBMITTED = "submitted"
    VALIDATING = "validating"
    LOADING = "loading"
    COMPLETED = "completed"
    FAILED = "failed"

@dataclass
class JobRecord:
    job_id: str
    state: JobState
    timestamp: datetime
    error_msg: Optional[str] = None

# Valid transitions only
VALID_TRANSITIONS = {
    JobState.SUBMITTED: {JobState.VALIDATING, JobState.FAILED},
    JobState.VALIDATING: {JobState.LOADING, JobState.FAILED},
    JobState.LOADING: {JobState.COMPLETED, JobState.FAILED},
    JobState.COMPLETED: set(),
    JobState.FAILED: set(),
}

def transition_job(job: JobRecord, new_state: JobState) -> JobRecord:
    """Enforce valid state transitions; raise if invalid."""
    if new_state not in VALID_TRANSITIONS.get(job.state, set()):
        raise ValueError(
            f"Invalid transition: {job.state.value} → {new_state.value}"
        )
    return JobRecord(
        job_id=job.job_id,
        state=new_state,
        timestamp=datetime.now(),
        error_msg=job.error_msg,
    )

# Usage
job = JobRecord("job_001", JobState.SUBMITTED, datetime.now())
job = transition_job(job, JobState.VALIDATING)  # ✓ Valid
# job = transition_job(job, JobState.COMPLETED)  # ✗ Raises ValueError
# job.state = "complete"  # ✗ Type checker catches this
```

## Notes

- **Enum identity over equality:** Use `.value` for serialization (JSON, logging), but compare enum members directly (`state == JobState.RUNNING`, not `state.value == "running"`).
- **Mistake: Bare strings in conditionals.** Avoid `if status in ["running", "queued"]`; instead use `if status in {JobState.RUNNING, JobState.QUEUED}` or define an `is_active()` method.
- **State machines and transitions:** Enums pair naturally with state machine libraries (`transitions`, `statemachine`); they define nodes; a dict or class method defines edges. Use them together to prevent impossible transitions upstream.
- **Logging & observability:** Enum `.name` and `.value` let you emit both human-readable and canonical forms; always log the enum member, not the string, so refactoring is traceable.
- **Related patterns:** Pydantic's `Field(enum=[...])` for API validation, TypedDict + Literal for union typing, dataclass `field(metadata=...)` for schema documentation.
