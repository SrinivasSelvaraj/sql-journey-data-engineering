---
date: 2026-12-01
phase: python
topic: multiprocessing vs threading: GIL and CPU-bound work
---

# multiprocessing vs threading: GIL and CPU-bound work

*Python for data engineering*

## Concept

Python's Global Interpreter Lock (GIL) prevents multiple threads from executing bytecode simultaneously within a single process, making **threading unsuitable for CPU-bound work**. Only one thread holds the GIL at a time, so parallelizing compute-heavy tasks (parsing CSVs, transforming millions of rows, training models) with threads gives no speedup—you get context-switching overhead instead. **Multiprocessing** sidesteps the GIL by spawning separate processes, each with its own interpreter and GIL, enabling true parallelism on multi-core systems.

In data pipelines, this distinction is critical: I/O-bound operations (network requests, database queries, file reads) release the GIL, so threading works well and uses less memory than multiprocessing. CPU-bound operations (filtering, aggregating, regex matching) hold the GIL and require multiprocessing to scale. Choosing wrong means your pipeline either stalls on a single core (threading for CPU work) or explodes memory usage unnecessarily (multiprocessing for I/O work).

Without understanding GIL behavior, you may build a "parallel" pipeline that runs slower than serial code, or accidentally serialize work you thought was parallel. Type hints and unit tests won't catch this—only profiling and architecture decisions prevent it.

## Practice

**Problem:** You receive 50 GB of job posting CSVs. Each file needs aggressive cleaning (regex sanitization, salary parsing, date normalization). You want to process four files at once on a 4-core machine. Should you use threading or multiprocessing?

**Solution:** Use multiprocessing because salary parsing and regex are CPU-bound.

```python
from multiprocessing import Pool
from pathlib import Path
from datetime import datetime
import re
from typing import Dict, List

def clean_job_posting(row: Dict[str, str]) -> Dict[str, str]:
    """CPU-bound: regex, parsing, transformation."""
    row['job_title_short'] = re.sub(r'\s+', ' ', row['job_title_short']).strip()
    
    if row['salary_year_avg']:
        row['salary_year_avg'] = int(re.sub(r'[^\d]', '', row['salary_year_avg']))
    
    row['job_posted_date'] = datetime.strptime(
        row['job_posted_date'], '%Y-%m-%d'
    ).date()
    
    row['job_work_from_home'] = row['job_work_from_home'].lower() == 'true'
    
    return row

def process_file(filepath: Path) -> List[Dict[str, str]]:
    """Read one file and clean all rows."""
    rows = []
    with open(filepath) as f:
        for line in f:
            rows.append(clean_job_posting(parse_csv_line(line)))
    return rows

if __name__ == '__main__':
    files = list(Path('data/').glob('job_postings_*.csv'))
    
    with Pool(processes=4) as pool:
        results = pool.map(process_file, files)
    
    all_postings = [row for batch in results for row in batch]
```

## Notes

- **GIL only blocks Python bytecode:** C extensions (NumPy, pandas) often release the GIL, so `df.apply()` with NumPy vectorization may parallelize implicitly; profile before assuming threading is useless.
- **Multiprocessing overhead:** Spawning processes costs ~50–100 ms and copying data between processes is expensive; only use it when per-task work >> serialization cost (e.g., processing large files, not tiny batches).
- **Thread pools for I/O:** Use `concurrent.futures.ThreadPoolExecutor` for database inserts, API calls, or file I/O; it's lighter than multiprocessing and GIL releases during blocking I/O.
- **Profiling beats theory:** `cProfile` or `py-spy` will show if your "parallel" code is actually parallel; Wall time vs. CPU time is the diagnostic: if wall time ≈ CPU time, you're not parallelizing.
- **Adjacent: async/await** is another I/O pattern (single-threaded, cooperative multitasking); better for hundreds of concurrent requests but incompatible with blocking libraries like requests (use `httpx` or `aiohttp` instead).
