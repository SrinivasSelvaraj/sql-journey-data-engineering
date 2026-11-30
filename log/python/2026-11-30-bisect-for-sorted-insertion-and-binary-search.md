---
date: 2026-11-30
phase: python
topic: bisect for sorted insertion and binary search
---

# bisect for sorted insertion and binary search

*Python for data engineering*

## Concept

The `bisect` module maintains sorted order while inserting elements and finds positions via binary search in O(log n) time instead of O(n) linear scans. In data pipelines, this matters when you're incrementally loading sorted fact tables, deduplicating sorted feeds, or maintaining time-ordered windows without full re-sorts. `bisect.insort()` mutates a list in-place; `bisect.bisect_left()` and `bisect.bisect_right()` return insertion points.

Without bisect, you either re-sort after every insert (wasteful) or scan linearly to find the right position (slow on large datasets). This breaks observability: you lose predictable latency, and pipeline stages that depend on sorted invariants (like change-data-capture merges or time-window aggregations) start producing out-of-order results silently.

Use bisect when: (1) you have a pre-sorted sequence and need to maintain that property during incremental updates, (2) you're searching for a range boundary in a sorted list, or (3) you're deduplicating or merging feeds that arrive mostly-sorted. Type hints and input validation matter because bisect assumes the list is already sorted—if it isn't, results are undefined.

## Practice

**Problem:** You ingest job postings in batches and maintain a sorted list of unique salaries for each job title. You need to insert new salary observations while keeping the list sorted and avoiding duplicates, then retrieve all salaries within a range.

```sql
-- Fact table: job_postings_fact
-- Task: For each job_title_short, build a sorted list of unique salary_year_avg values.
-- Insert new salary, avoid duplicates, and query a salary range efficiently.

WITH salary_per_title AS (
  SELECT 
    job_title_short,
    COLLECT_LIST(DISTINCT salary_year_avg) OVER (PARTITION BY job_title_short ORDER BY salary_year_avg) AS sorted_salaries
  FROM job_postings_fact
  WHERE salary_year_avg IS NOT NULL
),
range_query AS (
  SELECT
    job_title_short,
    sorted_salaries,
    FILTER(sorted_salaries, x -> x BETWEEN 80000 AND 150000) AS salaries_in_range
  FROM salary_per_title
)
SELECT 
  job_title_short,
  salaries_in_range,
  SIZE(salaries_in_range) AS count_in_range
FROM range_query;
```

**Python equivalent using bisect:**
```python
from bisect import insort, bisect_left, bisect_right
from typing import List

def ingest_and_track_salaries(postings: List[dict]) -> dict[str, List[int]]:
    """Maintain sorted unique salary lists per job title."""
    salary_by_title: dict[str, List[int]] = {}
    
    for posting in postings:
        title = posting.get('job_title_short')
        salary = posting.get('salary_year_avg')
        
        if title is None or salary is None:
            continue
        if not isinstance(salary, (int, float)):
            raise ValueError(f"Invalid salary: {salary}")
        
        salary = int(salary)
        if title not in salary_by_title:
            salary_by_title[title] = []
        
        # insort keeps list sorted; dedup via bisect check
        if salary not in salary_by_title[title]:
            insort(salary_by_title[title], salary)
    
    return salary_by_title

def query_salary_range(salary_by_title: dict[str, List[int]], title: str, 
                       min_sal: int, max_sal: int) -> List[int]:
    """Return salaries in range [min_sal, max_sal] using binary search."""
    if title not in salary_by_title:
        return []
    
    salaries = salary_by_title[title]
    left_idx = bisect_left(salaries, min_sal)
    right_idx = bisect_right(salaries, max_sal)
    
    return salaries[left_idx:right_idx]
```

## Notes

- **Assumes pre-sorted input:** bisect does *not* sort; it assumes the list is already sorted. If you insert unsorted data or the list gets corrupted, results are silent garbage. Always validate invariants in tests.
- **Deduplication overhead:** Checking `if x not in list` before `insort()` is O(n), negating the benefit. Use a set alongside the list (`{title: (sorted_list, seen_set)}`) for O(1) dedup checks.
- **SQL analogue:** `COLLECT_LIST(DISTINCT …) OVER (… ORDER BY …)` or window functions with `ARRAY_AGG` serve similar purposes in warehouse pipelines; bisect is for in-memory Python code.
- **Thread safety:** bisect operations are not atomic; wrap with locks if multiple workers insert concurrently
