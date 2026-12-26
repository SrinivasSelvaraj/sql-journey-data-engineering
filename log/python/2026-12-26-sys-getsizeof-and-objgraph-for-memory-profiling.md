---
date: 2026-12-26
phase: python
topic: sys.getsizeof and objgraph for memory profiling
---

# sys.getsizeof and objgraph for memory profiling

*Python for data engineering*

## Concept

`sys.getsizeof()` returns the memory footprint of a single Python object in bytes, but only measures the object's direct memory—not nested structures, references, or the data warehouse of objects it points to. For a list of 1M dictionaries, `sys.getsizeof()` tells you the list container size, not the total heap burden. `objgraph` goes deeper: it traverses object graphs, tracks reference chains, and identifies circular references or unexpected object retention that bloats pipelines. In data engineering, a poorly-written ETL that loads raw JSON into memory without freeing intermediate structures can silently consume 50 GB while `getsizeof()` shows only 2 GB. These tools catch memory leaks in transformation loops, validate that batch processors actually release memory between chunks, and prove that your schema change didn't accidentally duplicate every row in RAM.

Memory profiling matters most when pipelines process streaming data, handle large CSV ingests, or run repeated transformations on cached datasets. Without it, you deploy a "working" pipeline that crashes after 12 hours when memory exhaustion hits. Tools like `objgraph.show_most_common_types()` and `objgraph.show_refs()` reveal why 10,000 small objects are still in memory—usually forgotten middleware state, unclosed file handles, or accidental global caches.

## Practice

**Problem:** A data pipeline loads job postings from a CSV into a list of dictionaries, transforms each row, and writes to a data warehouse. After processing 500K rows, memory usage jumps from 200 MB to 4 GB. You suspect the transformation function is not releasing intermediate objects.

```python
import sys
import objgraph
from typing import List, Dict

def load_and_transform(csv_path: str, batch_size: int = 10_000) -> None:
    """Load job postings, transform, and release memory per batch."""
    rows_processed = 0
    
    with open(csv_path) as f:
        batch: List[Dict] = []
        
        for line in f:
            record = parse_job_posting(line)
            # Transform only; do not accumulate in memory
            transformed = enrich_record(record)
            batch.append(transformed)
            
            if len(batch) == batch_size:
                # Write batch and explicitly clear
                write_to_warehouse(batch)
                rows_processed += len(batch)
                
                # Measure before and after
                before = sys.getsizeof(batch)
                batch.clear()
                del batch
                batch = []
                after = sys.getsizeof(batch)
                
                print(f"Processed {rows_processed} rows. "
                      f"Batch freed: {before - after} bytes")
                
                # Detect lingering references
                if rows_processed % 100_000 == 0:
                    objgraph.show_most_common_types(limit=5)
        
        # Final batch
        if batch:
            write_to_warehouse(batch)

def enrich_record(record: Dict) -> Dict:
    """Transform a single job posting."""
    # Avoid creating large intermediate strings or nested structures
    return {
        'job_id': record['id'],
        'job_title_short': record['title'][:50],
        'salary_year_avg': int(record.get('salary', 0)),
        'job_work_from_home': record.get('remote', False),
        'job_posted_date': record['date'][:10],
        'job_location': record['location']
    }
```

## Notes

- **`sys.getsizeof()` is misleading for containers:** It reports the container's overhead, not the sum of its contents. Always pair it with `objgraph` or `tracemalloc` for the full picture.
- **Circular references and `__del__` traps:** Objects that reference each other (parent → child → parent) won't be freed until garbage collection runs. Use `objgraph.show_refs([obj])` to visualize and `del` explicitly to force cleanup in tight loops.
- **Profiling in production vs. dev:** `objgraph` adds overhead; use it in staging first. For production, instrument batch boundaries with lightweight memory snapshots (`psutil.Process().memory_info()`) to catch gradual leaks.
- **Connect to testing:** Unit tests should verify that transformations don't leak memory when called 10K times. Use a context manager or fixture to assert memory is released after each batch.
- **Related tools:** `tracemalloc` (built-in, low overhead), `memory_profiler` (line-by-line), and `pympler` (heap snapshots) complement `objgraph` for different profiling depths.
