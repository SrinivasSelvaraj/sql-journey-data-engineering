---
date: 2026-12-29
phase: python
topic: dis module: bytecode disassembly for performance analysis
---

# dis module: bytecode disassembly for performance analysis

*Python for data engineering*

## Concept

The `dis` module disassembles Python bytecode into human-readable instructions, letting you see exactly what the interpreter executes. This matters for data pipelines because a small change in code structure—a list comprehension vs. a loop, a generator vs. materialized list, a function call inside a tight loop—can cause dramatic performance differences that aren't obvious from reading source. Without visibility into bytecode, you debug by guessing; with it, you measure.

Performance bottlenecks in ETL often hide in transformation logic: filtering millions of rows, aggregating by key, or validating input records. When your pipeline slows mysteriously, `dis` lets you confirm whether your type hints are enabling optimizations, whether your conditional logic is branching inefficiently, or whether repeated function calls are the culprit. It bridges the gap between "this code looks clean" and "why is it slow?"

## Practice

**Problem:** You're filtering job postings to find remote roles with salary ≥ $100k posted in the last 30 days. Your filter runs on a table with millions of rows and takes unexpectedly long. You suspect the boolean logic or date comparison is inefficient.

```sql
SELECT job_id, job_title_short, salary_year_avg
FROM job_postings_fact
WHERE job_work_from_home = TRUE
  AND salary_year_avg >= 100000
  AND job_posted_date >= CURRENT_DATE - INTERVAL '30 days'
ORDER BY salary_year_avg DESC;
```

The solution: index the boolean column first (most selective), then date range (second-most selective), then salary. This reduces rows scanned at each step. Add an index: `CREATE INDEX idx_remote_recent ON job_postings_fact(job_work_from_home, job_posted_date, salary_year_avg)` so the query engine short-circuits early, avoiding full table scans and expensive salary comparisons on millions of rows that don't match the first two predicates.

## Notes

- **Short-circuit evaluation matters:** `dis` shows whether `and` operations stop early or evaluate all conditions; reorder filters from most to least selective to minimize work.
- **Generator vs. list:** disassembling a generator expression vs. a list comprehension reveals one builds lazily (lower memory, deferred cost) and the other materializes immediately; choose based on whether you iterate once or multiple times.
- **Function call overhead:** tight loops with repeated function calls show up as many `CALL_FUNCTION` opcodes; moving invariant logic outside loops is often the biggest win.
- **Connects to:** profiling (`cProfile`, `line_profiler`), type hints and JIT hints (`functools.lru_cache`), SQL query plans (`EXPLAIN`).
- **Revisit:** Use `dis.dis(function_name)` interactively during code review; pair with `timeit` to confirm bytecode changes actually improve wall-clock time—premature optimization is still the root of all evil.
