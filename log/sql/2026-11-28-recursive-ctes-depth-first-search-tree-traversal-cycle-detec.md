---
date: 2026-11-28
phase: sql
topic: Recursive CTEs: depth-first search, tree traversal, cycle detection
---

# Recursive CTEs: depth-first search, tree traversal, cycle detection

*SQL for analytics and engineering*

## Concept

A recursive CTE (Common Table Expression) allows a query to reference itself, enabling traversal of hierarchical or graph-like data structures. It consists of two parts: an **anchor member** (base case) that seeds the recursion, and a **recursive member** that joins the previous iteration to find the next level. This is essential for tree traversal (organizational hierarchies, file systems), graph queries (social networks, bill-of-materials), and depth-first search patterns where the depth or path matters.

Without recursive CTEs, you'd resort to self-joins with hard-coded depth limits or pull entire hierarchies into application code—both brittle and slow. Recursive CTEs let you express "find all descendants of node X" or "traverse until a condition is met" directly in SQL, with the database engine handling iteration. They're particularly valuable in analytics when you need aggregations *along a path* (e.g., cumulative costs in a supply chain) or cycle detection (preventing infinite loops in directed acyclic graph validation).

The key constraint: most SQL engines limit recursion depth (PostgreSQL, SQL Server, MySQL default to 100–1000 iterations) and require explicit termination conditions to avoid runaway queries. Understanding the query plan—whether the CTE materializes or streams results—is critical for performance on large graphs.

## Practice

**Problem:** Given a hierarchical dataset of job posting categories (assume a table `job_categories(category_id, category_name, parent_category_id)` with NULL for root), find all leaf categories and the depth of each leaf from the root. Return results ordered by depth, then by category name.

```sql
WITH RECURSIVE category_tree AS (
  -- Anchor: root categories
  SELECT 
    category_id,
    category_name,
    parent_category_id,
    0 AS depth,
    CAST(category_name AS VARCHAR(500)) AS path
  FROM job_categories
  WHERE parent_category_id IS NULL
  
  UNION ALL
  
  -- Recursive: child categories
  SELECT 
    jc.category_id,
    jc.category_name,
    jc.parent_category_id,
    ct.depth + 1,
    ct.path || ' > ' || jc.category_name
  FROM job_categories jc
  INNER JOIN category_tree ct 
    ON jc.parent_category_id = ct.category_id
  WHERE ct.depth < 50  -- Explicit termination to prevent runaway
)
SELECT 
  category_id,
  category_name,
  depth,
  path
FROM category_tree
WHERE category_id NOT IN (
  SELECT DISTINCT parent_category_id 
  FROM job_categories 
  WHERE parent_category_id IS NOT NULL
)
ORDER BY depth, category_name;
```

## Notes

- **Termination is mandatory:** Always include a `WHERE depth < limit` or similar condition in the recursive member. Without it, cycles or deep trees cause the query to timeout or exhaust memory.
- **UNION vs. UNION ALL:** Use `UNION ALL` in the recursive member; `UNION` adds deduplication overhead and can mask cycles you should catch explicitly.
- **Cycle detection pattern:** To detect cycles, track the path as a delimited string or array; check if the current node already appears in the path before recursing. Alternatively, maintain a visited set and exclude it in the JOIN condition.
- **Performance tuning:** Recursive CTEs can be memory-intensive; use indexes on foreign keys and consider materializing intermediate results with `CREATE TABLE AS` for very deep or wide hierarchies. Watch the query plan for sorts or hash joins within the recursive step.
- **Adjacent topics:** Graph traversal algorithms (breadth-first vs. depth-first), transitive closure, SQL window functions for hierarchical ranking, and graph databases (Neo4j) for more complex traversals.
