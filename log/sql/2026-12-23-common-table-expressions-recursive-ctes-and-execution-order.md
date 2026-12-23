---
date: 2026-12-23
phase: sql
topic: Common table expressions: recursive CTEs and execution order
---

# Common table expressions: recursive CTEs and execution order

*SQL for analytics and engineering*

## Concept

A recursive CTE (common table expression) uses a base case and a recursive case to generate sequences, hierarchies, or chains by repeatedly applying the same logic until a termination condition is met. The base case establishes the starting rows; the recursive case joins the CTE to source tables to produce new rows. Execution order matters: the base case runs once, then the recursive case runs in iterations, each iteration stacking results on top of previous ones, until no new rows are produced.

Recursive CTEs are essential when you need to traverse tree structures (org charts, file hierarchies), find paths or chains (degrees of separation, job application workflows), or generate sequences without a pre-built numbers table. Without them, you'd need multiple self-joins or application-level iteration—both are slower and harder to reason about under time pressure.

The trap is unbounded recursion. If your termination condition is weak or missing, the query can spiral into infinite loops or hit database-specific recursion depth limits, causing timeouts or errors. You must always have a termination condition (usually a depth counter or a comparison that guarantees progress) and test with MAXRECURSION or RECURSIVE safety limits.

## Practice

**Problem:** You have a dataset of job postings. Some postings reference a "parent" job_id (representing a job family or tier). Write a query to find all jobs in the same family tree as a given job_id, showing the depth level and the root ancestor.

```sql
WITH RECURSIVE job_family AS (
  -- Base case: start with the target job
  SELECT 
    job_id,
    job_id AS root_job_id,
    job_title_short,
    0 AS depth
  FROM job_postings_fact
  WHERE job_id = 12345
  
  UNION ALL
  
  -- Recursive case: find all children and siblings via parent relationships
  SELECT 
    j.job_id,
    jf.root_job_id,
    j.job_title_short,
    jf.depth + 1
  FROM job_postings_fact j
  INNER JOIN job_family jf
    ON j.parent_job_id = jf.job_id
  WHERE jf.depth < 10  -- Termination: cap recursion depth
)
SELECT 
  root_job_id,
  job_id,
  job_title_short,
  depth
FROM job_family
ORDER BY depth, job_id;
```

## Notes

- **Termination is mandatory.** Always include a depth counter or a logical cutoff (e.g., `WHERE jf.depth < 10`) in the recursive case. Without it, you risk runaway queries. Test locally first with a small depth limit.

- **UNION vs. UNION ALL matters.** Use `UNION ALL` in recursive CTEs to avoid duplicate-removal overhead; the recursion terminates naturally when no new rows appear. `UNION` deduplicates at every iteration, which is both slower and can suppress legitimate rows you need.

- **Anchoring the recursion.** The base case must be rock-solid. If it returns no rows, the entire CTE is empty. Verify your WHERE clause on the starting condition before adding the recursive part.

- **Adjacent topics:** Recursive CTEs connect to query plan analysis (they can generate many intermediate rows, bloating memory and I/O), window functions (sometimes an alternative for ranking within families), and iterative vs. set-based thinking (crucial for interview reasoning).

- **Re-visit: performance.** For large trees, consider materialized paths or closure tables as denormalized alternatives. Recursion is elegant but can be slow on deep or wide hierarchies; always estimate the branching factor and depth before committing to recursive logic in production.
