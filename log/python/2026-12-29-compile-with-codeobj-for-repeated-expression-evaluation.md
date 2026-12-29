---
date: 2026-12-29
phase: python
topic: compile() with codeobj for repeated expression evaluation
---

# compile() with codeobj for repeated expression evaluation

*Python for data engineering*

## Concept

`compile()` converts a Python expression string into a code object that can be executed multiple times without re-parsing. This matters in data pipelines when you need to apply the same filter, transformation, or validation rule to millions of rows—recompiling on each iteration wastes CPU. Without pre-compilation, each `eval()` or `exec()` call parses the expression again, adding latency that compounds across large datasets.

In data engineering, this pattern appears when building rule engines: a SQL WHERE clause translated to Python, a user-supplied transformation function, or dynamic filtering based on configuration. Pre-compiling the code object once at pipeline initialization, then reusing it during the processing loop, can reduce per-row overhead by 30–50%.

The risk without it: pipelines that feel mysteriously slow on large fact tables, or systems that timeout during batch jobs because they're re-parsing thousands of filter expressions per second instead of executing pre-compiled bytecode.

## Practice

**Problem:** You need to filter a job_postings_fact table by a user-supplied condition (e.g., "salary_year_avg > 120000 and job_work_from_home == True") and apply it to millions of rows. Recompiling the expression each row is too slow.

```python
# Compile once at pipeline init
filter_expr = "salary_year_avg > 120000 and job_work_from_home == True"
compiled_filter = compile(filter_expr, '<filter>', 'eval')

# Reuse during row iteration
for row in job_postings_fact:
    row_dict = {
        'salary_year_avg': row['salary_year_avg'],
        'job_work_from_home': row['job_work_from_home'],
        'job_posted_date': row['job_posted_date']
    }
    if eval(compiled_filter, {"__builtins__": {}}, row_dict):
        yield row  # Pass row through filter
```

## Notes

- **Security risk:** Always restrict `eval()` builtins (`{"__builtins__": {}}`) and validate expressions before compile; never eval untrusted user input directly.
- **Mode matters:** Use `'eval'` for expressions (return a value), `'exec'` for statements (no return), `'single'` for interactive single statements.
- **Adjacent pattern:** Connects to AST manipulation (`ast.parse()`) for safer static analysis of expressions before execution.
- **Common mistake:** Compiling inside loops defeats the purpose; move `compile()` to setup/initialization, not the row-processing phase.
- **Revisit:** Consider `numba.jit()` or `pandas.eval()` for vectorized operations on large arrays—they often outperform row-by-row `eval()`.
