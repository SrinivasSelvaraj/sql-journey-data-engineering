---
date: 2026-11-30
phase: python
topic: copy.deepcopy vs pickle for object serialization
---

# copy.deepcopy vs pickle for object serialization

*Python for data engineering*

## Concept

`copy.deepcopy()` and `pickle` both create independent copies of objects, but serve different purposes in data pipelines. `deepcopy` reconstructs an object in-memory by recursively cloning all nested references—useful when you need a safe working copy without touching the original. `pickle` serializes an object to bytes (and deserializes back), enabling storage, transmission, or inter-process communication. Without proper copying, mutations to nested structures (lists, dicts, dataclass fields) propagate backward through your pipeline, corrupting state. Without serialization, you cannot persist intermediate results to disk or pass complex objects between workers—forcing you to recompute or redesign data flow.

The critical difference: `deepcopy` is **in-memory and language-bound**; pickle is **portable across time and processes** but slower and version-sensitive. In data pipelines, deepcopy prevents accidental mutations when transforming fact tables or staging intermediate results; pickle serializes those results to parquet-adjacent formats or message queues. Mixing them up causes either lost mutations (didn't deepcopy before modifying) or unserializable objects (tried to pickle a file handle or lambda).

## Practice

**Problem:** A fact table loader receives `job_postings_fact` records, transforms salary ranges, then passes them downstream. If you mutate the original record dict instead of copying, all downstream transformers see the modified version—and if one fails, you've corrupted the input state.

```python
# ❌ WRONG: Mutates original
def normalize_posting(record):
    record['salary_year_avg'] = int(record['salary_year_avg'] or 0)
    return record

# ✅ CORRECT: Deep copy first
from copy import deepcopy
import pickle

def normalize_posting(record: dict) -> dict:
    working_copy = deepcopy(record)
    working_copy['salary_year_avg'] = int(working_copy.get('salary_year_avg') or 0)
    return working_copy

# For persistence: serialize to cache between pipeline runs
def cache_postings(records: list[dict], path: str) -> None:
    with open(path, 'wb') as f:
        pickle.dump(records, f)

def load_postings_from_cache(path: str) -> list[dict]:
    with open(path, 'rb') as f:
        return pickle.load(f)
```

## Notes

- **Deepcopy is shallow by default for circular refs**: if your object graph has cycles, `deepcopy` can still handle it, but be aware it's expensive—profile before using in tight loops.
- **Pickle versioning matters**: if you pickle with Python 3.9 and unpickle with 3.11, `protocol=5` (or specifying protocol explicitly) ensures compatibility; always set `pickle.DEFAULT_PROTOCOL` or use `protocol=4` for safety.
- **Don't pickle file handles, connections, or lambdas**: use `dill` library for extended serialization, or refactor to serialize only data (IDs, paths) and re-establish connections on deserialize.
- **Dataclasses + deepcopy**: use `dataclasses.replace()` for immutable-style copies; it's clearer than deepcopy and plays better with type checking.
- **Related: `functools.lru_cache` and memoization** rely on unhashable objects being copyable; also connects to testing (fixtures should deepcopy shared state) and concurrent pipelines (each worker needs its own object graph).
