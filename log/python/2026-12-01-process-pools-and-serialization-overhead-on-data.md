---
date: 2026-12-01
phase: python
topic: Process pools and serialization overhead on data
---

# Process pools and serialization overhead on data

*Python for data engineering*

## Concept

Process pools enable parallel execution by spawning worker processes, but they incur serialization overhead when passing data between the main process and workers. Each argument, return value, and shared state must be pickled (converted to bytes) and unpickled, which is expensive for large DataFrames, dictionaries, or custom objects. This overhead matters most when your task is lightweight relative to the data size—if a worker spends 100ms processing but 500ms serializing, parallelization will slow you down. Without awareness of serialization costs, you'll create pipelines that appear parallel but execute slower than sequential code, especially when working with data engineering's typical large datasets.

The breaking point arrives when you try to parallelize fine-grained operations (e.g., processing individual rows) or pass multi-GB DataFrames to workers. SharedMemory and reduced-copy approaches (like passing file paths instead of data) become essential. In data pipelines, this often manifests as unexplained slowness or memory spikes when using `multiprocessing.Pool` or `concurrent.futures.ProcessPoolExecutor` without optimizing what gets shipped between processes.

## Practice

**Problem:** You need to validate and enrich 500,000 job postings by looking up salary ranges and location tiers. A naive approach spawns a process pool and passes each row's dictionary to a worker function, causing massive serialization overhead.

**Solution:** Instead of passing row data between processes, write to a staging table, process in batches using window functions and joins, and avoid inter-process communication entirely.

```sql
-- Load raw postings into staging
INSERT INTO job_postings_staging 
SELECT job_id, job_title_short, salary_year_avg, job_work_from_home, 
       job_posted_date, job_location 
FROM raw_uploads 
WHERE processed_flag = FALSE;

-- Enrich and validate in a single pass using window functions
INSERT INTO job_postings_fact
SELECT 
  jp.job_id,
  jp.job_title_short,
  CASE 
    WHEN jp.salary_year_avg < 30000 THEN NULL  -- invalid marker
    ELSE jp.salary_year_avg 
  END AS salary_year_avg,
  jp.job_work_from_home,
  jp.job_posted_date,
  COALESCE(lt.location_tier, 'UNKNOWN') AS job_location,
  ROW_NUMBER() OVER (PARTITION BY jp.job_title_short ORDER BY jp.job_posted_date) AS title_rank
FROM job_postings_staging jp
LEFT JOIN location_tiers lt ON jp.job_location = lt.location_code
WHERE jp.job_posted_date >= CURRENT_DATE - INTERVAL '90 days';

UPDATE job_postings_staging SET processed_flag = TRUE;
```

## Notes

- **Serialization rule of thumb:** If your task duration is less than 10× the serialization time, avoid multiprocessing. Profile with `timeit` before parallelizing.
- **Common mistake:** Passing entire DataFrames to workers. Instead, partition by index ranges, write to temp files, or pass file paths and let workers read their slice.
- **SharedMemory pattern:** Use `multiprocessing.shared_memory` or memory-mapped NumPy arrays for read-heavy workloads; avoids pickle round-trips but adds complexity.
- **Connects to:** Batch processing (reduce per-unit overhead), database-native parallelism (SQL window functions), and async I/O (I/O-bound tasks don't need process pools, threads suffice).
- **Revisit:** When adding logging to parallel code—print/write statements in workers can become bottlenecks; use a queue-based logger or write to separate files per worker.
