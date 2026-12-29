---
date: 2026-12-29
phase: python
topic: resource limits: ulimit equivalent setrlimit calls
---

# resource limits: ulimit equivalent setrlimit calls

*Python for data engineering*

## Concept

Resource limits in Python correspond to Unix `ulimit` constraints and are controlled via the `resource` module's `setrlimit()` calls. These define hard and soft caps on CPU time, memory (RSS), file descriptors, stack depth, and other OS resources per process. In data pipelines, uncontrolled memory consumption or runaway processes can crash workers, exhaust cluster resources, or trigger OOM kills—especially in multi-threaded or distributed contexts. Setting limits early (before loading large datasets or spawning subprocesses) prevents a single bad input or query from cascading failure across your pipeline.

Without explicit limits, a malformed CSV with 10M rows, a recursive function bug, or a memory leak in a third-party library can consume all available RAM and crash the entire job. By setting `setrlimit(resource.RLIMIT_AS, (soft_bytes, hard_bytes))` or `RLIMIT_CPU`, you force Python to raise `MemoryError` or `signal.SIGXCPU` at a known boundary, making failures predictable and testable.

## Practice

**Problem:** A data pipeline reads job postings from an external API into memory before filtering. When the API returns corrupted data or an unexpectedly large response, the process consumes all RAM. Write a pipeline entry point that sets memory limits so a runaway ingestion fails fast.

```python
import resource
import signal
from typing import Generator
import pandas as pd

def set_pipeline_limits(max_memory_mb: int = 512, max_cpu_sec: int = 300) -> None:
    """Set resource limits before data ingestion begins."""
    # Soft limit: warning point; hard limit: enforce kill
    soft_bytes = max_memory_mb * 1024 * 1024
    hard_bytes = int(soft_bytes * 1.1)
    resource.setrlimit(resource.RLIMIT_AS, (soft_bytes, hard_bytes))
    resource.setrlimit(resource.RLIMIT_CPU, (max_cpu_sec, max_cpu_sec + 10))

def ingest_job_postings(api_response_text: str, chunk_size: int = 10000) -> Generator[pd.DataFrame, None, None]:
    """Yield chunks of job_postings_fact to avoid loading all into memory at once."""
    set_pipeline_limits(max_memory_mb=256)
    
    try:
        df = pd.read_csv(
            io.StringIO(api_response_text),
            dtype={
                'job_id': 'int32',
                'job_title_short': 'category',
                'salary_year_avg': 'float32',
                'job_work_from_home': 'bool',
                'job_posted_date': 'datetime64[ns]',
                'job_location': 'category'
            }
        )
        for i in range(0, len(df), chunk_size):
            yield df.iloc[i:i+chunk_size]
    except MemoryError:
        raise ValueError("Input data exceeds memory limit; check API response size")
```

## Notes

- **Soft vs. hard limits:** soft is a warning; hard stops the process. Set soft slightly below your actual budget to catch bloat early; set hard as a true circuit breaker.
- **Interaction with multiprocessing:** child processes inherit parent limits, so call `setrlimit()` in the main process or fork before spawning workers to ensure consistent enforcement.
- **Signals matter:** `RLIMIT_CPU` sends `SIGXCPU` (not an exception), so you must register a signal handler if you want to log or clean up gracefully; otherwise the process exits silently.
- **Testing:** generate intentionally bad inputs (huge strings, recursive structures, corrupted files) and verify that limits fire within expected bounds rather than hanging or running out of disk.
- **Adjacent skills:** pairs with timeout decorators (`signal.alarm`, `threading.Timer`), process isolation (containers with cgroup limits), and memory profiling (`tracemalloc`, `memory_profiler`) to identify where bloat lives.
