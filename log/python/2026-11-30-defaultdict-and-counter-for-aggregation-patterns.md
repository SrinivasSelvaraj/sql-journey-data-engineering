---
date: 2026-11-30
phase: python
topic: defaultdict and Counter for aggregation patterns
---

# defaultdict and Counter for aggregation patterns

*Python for data engineering*

## Concept

`defaultdict` and `Counter` solve the class of problems where you need to aggregate, group, or tally data without defensive branching. Instead of checking `if key in dict` before appending or incrementing, you declare a default factory—a callable that supplies the initial value. `defaultdict(list)` auto-creates empty lists; `Counter` is a specialized `defaultdict(int)` that counts hashable objects. Both eliminate boilerplate and reduce off-by-one errors in ETL loops.

In data pipelines, they matter most when you're streaming records and building intermediate lookup tables or frequency maps in memory. Without them, you write repetitive conditionals that obscure intent and leak bugs when edge cases arrive (empty groups, missing keys, or keys appearing out of order). They also signal to teammates and to static type checkers (via `typing.DefaultDict[K, V]`) what your data shape is before iteration begins.

The trap: both are mutable and not thread-safe. If your pipeline is concurrent or if you serialize the dict to JSON for downstream steps, you lose the default behavior—the JSON has a plain dict, not a `defaultdict`. Type hints help catch this; a simple rule is to convert to plain `dict()` or `.to_dict()` before serialization or returning from a function.

## Practice

**Problem:** Aggregate average salary and job count by `job_title_short` from the job postings fact table, handling missing/null salaries gracefully.

```python
from collections import Counter, defaultdict
from typing import DefaultDict
import csv

# Sample ETL step: read facts, group by title, compute stats
records = [
    {"job_title_short": "Data Engineer", "salary_year_avg": 120000},
    {"job_title_short": "Data Analyst", "salary_year_avg": 85000},
    {"job_title_short": "Data Engineer", "salary_year_avg": 130000},
    {"job_title_short": "Data Analyst", "salary_year_avg": None},
]

# Without defaultdict: verbose, error-prone
# result = {}
# for rec in records:
#     title = rec["job_title_short"]
#     if title not in result:
#         result[title] = {"count": 0, "total_salary": 0}
#     if rec["salary_year_avg"] is not None:
#         result[title]["total_salary"] += rec["salary_year_avg"]
#     result[title]["count"] += 1

# With defaultdict: clean, intent is clear
salary_by_title: DefaultDict[str, dict] = defaultdict(
    lambda: {"count": 0, "total_salary": 0, "valid_salaries": 0}
)

for rec in records:
    title = rec["job_title_short"]
    salary_by_title[title]["count"] += 1
    if rec["salary_year_avg"] is not None:
        salary_by_title[title]["total_salary"] += rec["salary_year_avg"]
        salary_by_title[title]["valid_salaries"] += 1

# Compute averages and convert to plain dict for output
output = {}
for title, stats in salary_by_title.items():
    avg = (
        stats["total_salary"] / stats["valid_salaries"]
        if stats["valid_salaries"] > 0
        else None
    )
    output[title] = {
        "count": stats["count"],
        "avg_salary": avg,
    }

print(output)
# {'Data Engineer': {'count': 2, 'avg_salary': 125000.0}, 
#  'Data Analyst': {'count': 2, 'avg_salary': 85000.0}}
```

## Notes

- **Type hints are essential:** Always annotate `DefaultDict[K, V]` to make the key–value schema explicit. It catches mistakes at lint time and documents intent for the next reader.
- **Convert before serialization:** `json.dumps(defaultdict(...))` works, but the resulting JSON is a plain object. When you deserialize, you get a regular dict. If downstream code expects the default behavior, it breaks silently. Explicitly call `dict(d)` before writing to JSON, Parquet, or databases.
- **Null/None handling is your responsibility:** `defaultdict` only controls the default *container*; it does not validate or clean values. Use defensive checks (e.g., `if value is not None`) inside the loop, as shown. Pairing `defaultdict` with schema validation (Pydantic, Great Expectations) catches bad input early.
- **Counter is a shortcut for single-level tallying:** If you're just counting occurrences of a single field (e.g., most common job title), use `Counter(titles)` and then `.most_common(n)`. It's clearer than hand-rolling with `defaultdict(int)`.
- **Adjacent patterns:** Tie this to `pandas.groupby()` for larger in-memory datasets, SQL `GROUP BY` for database-side aggregation, and `functools.reduce()
