---
date: 2026-12-26
phase: python
topic: weakref for circular reference avoidance in pipelines
---

# weakref for circular reference avoidance in pipelines

*Python for data engineering*

## Concept

A circular reference occurs when two or more objects hold strong references to each other, preventing garbage collection even after they're no longer needed. In data pipelines, this commonly happens when a data source node references a sink node, and the sink references back to the source for lineage tracking or error reporting. Python's `weakref` module lets you create references that don't prevent garbage collection, breaking the cycle while preserving the relationship.

Without `weakref`, circular pipelines leak memory—especially problematic in long-running ETL jobs that instantiate thousands of pipeline stages. Each unreleased stage holds buffers, database connections, or file handles. With `weakref.ref()` or `weakref.proxy()`, you can maintain bidirectional links (e.g., node → parent for error context) without blocking cleanup when the pipeline is torn down.

The tradeoff is simple: weakref targets can be garbage-collected out from under you, so you must always check if they still exist before using them. Use `weakref.ref(obj)()` to retrieve the object (returns `None` if collected) or catch `ReferenceError` when using a proxy.

## Practice

**Problem:** A job posting ingestion pipeline has a `SourceNode` (reads CSV) and a `SinkNode` (writes to warehouse). The sink needs to report errors back to the source for retry logic. Without weakref, the source holds the sink, the sink holds the source, and both linger in memory after the pipeline completes.

```python
import weakref
from typing import Optional

class SourceNode:
    def __init__(self, name: str):
        self.name = name
        self._sink_ref: Optional[weakref.ref] = None
        self.retry_count = 0
    
    def attach_sink(self, sink: "SinkNode") -> None:
        self._sink_ref = weakref.ref(sink)
    
    def handle_sink_error(self, error: str) -> None:
        sink = self._sink_ref() if self._sink_ref else None
        if sink is None:
            print(f"{self.name}: sink was garbage collected")
            return
        self.retry_count += 1
        print(f"{self.name}: retrying due to {error}")

class SinkNode:
    def __init__(self, name: str, source: SourceNode):
        self.name = name
        self.source = source  # strong ref; sink owns source lifetime
        source.attach_sink(self)  # weak ref back; prevents cycle
    
    def process_job_posting(self, job_id: int, title: str, salary: int) -> None:
        try:
            # Simulated warehouse write
            if salary < 0:
                raise ValueError("Invalid salary")
            print(f"{self.name}: wrote job {job_id}")
        except ValueError as e:
            self.source.handle_sink_error(str(e))

# Usage: source is owned by application, sink is owned by source.
# When pipeline is destroyed, both are freed.
source = SourceNode("job_csv_reader")
sink = SinkNode("warehouse_writer", source)
sink.process_job_posting(1, "Data Engineer", 120000)
```

## Notes

- **Check before use:** Always call `weakref.ref(obj)()` or wrap in try-except for `ReferenceError`; don't assume the target still exists.
- **Weak references and containers:** `weakref.WeakKeyDictionary` and `WeakValueDictionary` are useful for caching pipeline metadata without blocking cleanup of stage objects.
- **Ownership hierarchy:** Establish clear ownership—usually a parent pipeline owns all stages strongly, stages own downstream stages, and reference back to parents (or siblings) weakly.
- **Related patterns:** Connects to dependency injection (wire references explicitly), context managers (cleanup via `__exit__`), and the observer pattern (listeners as weakref to avoid keeping observers alive).
- **Testing footprint:** Weakref makes testing easier—mocked objects can be garbage-collected between test runs without lingering state, reducing test isolation bugs.
