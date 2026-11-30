---
date: 2026-11-30
phase: python
topic: heapq for priority queues in scheduling
---

# heapq for priority queues in scheduling

*Python for data engineering*

## Concept

A priority queue is a data structure where elements are retrieved in order of priority, not insertion order. Python's `heapq` module implements a min-heap, making it ideal for scheduling tasks by urgency, deadline, or cost. In data pipelines, you use priority queues when you need to process jobs in a specific order (e.g., highest-salary roles first, or jobs expiring soonest), rather than the order they arrived.

Without `heapq`, you'd either sort the entire dataset before processing (wasteful for large streams) or pop the max/min from a list repeatedly (O(n) per operation). This becomes critical in production when you're scheduling ETL tasks, ranking job applicants, or managing resource-constrained workers that must prioritize high-impact work.

The heap structure guarantees O(log n) insertion and removal, making it safe for pipelines that can't afford O(n²) behavior. Careless implementation—like using `.sort()` in a loop or manual heap operations—breaks scalability and introduces subtle ordering bugs when priorities are equal or change mid-pipeline.

## Practice

**Problem:** Given `job_postings_fact`, build a Python function that yields jobs in priority order: first by salary (highest first), then by recency (newest first). The function should handle missing salaries gracefully, skip work-from-home roles, and be testable.

```python
import heapq
from datetime import datetime
from typing import Generator, NamedTuple
from dataclasses import dataclass

@dataclass
class JobPriority:
    job_id: int
    job_title_short: str
    salary_year_avg: int
    job_posted_date: datetime
    
    def __lt__(self, other: 'JobPriority') -> bool:
        # Min-heap: negate salary for max-heap, negate date for recency
        return (
            (-self.salary_year_avg, -self.job_posted_date.timestamp()),
            <
            (-other.salary_year_avg, -other.job_posted_date.timestamp())
        )

def priority_job_scheduler(
    rows: list[dict],
    min_salary: int = 0
) -> Generator[JobPriority, None, None]:
    """Yield jobs by priority: salary DESC, then posted_date DESC."""
    heap: list[JobPriority] = []
    
    for row in rows:
        # Validate and filter
        if row.get('job_work_from_home'):
            continue
        
        salary = row.get('salary_year_avg') or 0
        if salary < min_salary:
            continue
        
        try:
            posted_date = datetime.fromisoformat(row['job_posted_date'])
        except (ValueError, KeyError):
            continue
        
        job = JobPriority(
            job_id=row['job_id'],
            job_title_short=row['job_title_short'],
            salary_year_avg=salary,
            job_posted_date=posted_date
        )
        heapq.heappush(heap, job)
    
    while heap:
        yield heapq.heappop(heap)
```

## Notes

- **Negate for max-heap:** Python's `heapq` is a min-heap by default; negate numeric priorities or use a custom `__lt__` to invert ordering without wrapping.
- **Stability matters:** When two jobs have identical priority, the heap's secondary comparison falls back to object identity (unreliable). Use tuples with tiebreaker fields (e.g., job_id) in `__lt__`.
- **Lazy vs. eager:** Pushing all rows into the heap uses O(n) space; for true streaming, consider generators with limited heap size or external sorting if data exceeds memory.
- **Connected topics:** Understand the difference between heap operations (`heappush`, `heappushpop`) and sorting; learn about `heapq.nlargest()` and `heapq.nsmallest()` for top-k problems; relate this to database query optimization (`ORDER BY LIMIT`).
- **Testing edge cases:** Test with None salaries, duplicate priorities, empty input, and single-element input; verify that invalid dates are skipped without raising exceptions.
