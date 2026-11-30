---
date: 2026-11-30
phase: python
topic: collections.deque for efficient queue operations
---

# collections.deque for efficient queue operations

*Python for data engineering*

## Concept

`collections.deque` is a double-ended queue that provides O(1) append and pop operations from both ends, unlike Python lists which degrade to O(n) when popping from the front. In data pipelines, this matters when you're buffering streaming data, implementing sliding windows over events, or processing batches where you need to evict old records as new ones arrive. Without deque, a naive list-based queue in a high-throughput pipeline will spend most CPU time shifting elements rather than transforming data—turning what should be linear throughput into quadratic slowdown as buffers grow.

The specific win for data engineering: when you're windowing job postings by time (e.g., keeping the last 100 postings to compute rolling averages), or when you're implementing a bounded replay buffer for training ML features, deque lets you maintain that buffer without the hidden cost. It also plays well with `maxlen` parameter, which auto-evicts oldest items, making it safer against unbounded memory growth in long-running processes.

## Practice

**Problem:** Stream job postings and maintain a sliding window of the last 50 postings. For each new posting, emit the median salary and work-from-home ratio over that window.

```python
from collections import deque
from typing import NamedTuple
import statistics

class JobPosting(NamedTuple):
    job_id: int
    job_title_short: str
    salary_year_avg: int | None
    job_work_from_home: bool
    job_posted_date: str
    job_location: str

def sliding_window_aggregator(postings: list[JobPosting], window_size: int = 50):
    window = deque(maxlen=window_size)
    
    for posting in postings:
        window.append(posting)
        
        salaries = [p.salary_year_avg for p in window if p.salary_year_avg is not None]
        wfh_count = sum(1 for p in window if p.job_work_from_home)
        
        if salaries:
            median_salary = statistics.median(salaries)
            wfh_ratio = wfh_count / len(window)
            yield {
                'job_id': posting.job_id,
                'median_salary_window': median_salary,
                'wfh_ratio_window': wfh_ratio,
                'window_size': len(window)
            }
```

## Notes

- **Mistake:** Using `list.pop(0)` in a loop instead of deque; this is a common performance trap that silently kills throughput on medium+ data volumes—profiling often reveals it only after complaints.
- **Maxlen safety:** Always set `maxlen` on deques that buffer external data; prevents runaway memory and makes the eviction policy explicit in code review.
- **Typed iteration:** Use `NamedTuple` or `@dataclass` for structured pipeline records; deque itself is untyped, so type hints on the containing function document what flows through the buffer.
- **Connect to:** `heapq` for priority queues, `queue.Queue` for thread-safe multi-producer pipelines, and `itertools.islice` for lazy windowing alternatives.
- **Revisit:** Benchmark deque vs. ringbuffer implementations if you're doing sub-millisecond latency work; deque's flexibility has a small constant overhead.
