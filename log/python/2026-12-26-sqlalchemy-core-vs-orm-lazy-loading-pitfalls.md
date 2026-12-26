---
date: 2026-12-26
phase: python
topic: sqlalchemy: core vs ORM, lazy loading pitfalls
---

# sqlalchemy: core vs ORM, lazy loading pitfalls

*Python for data engineering*

## Concept

SQLAlchemy offers two distinct APIs: **Core** (SQL expression language) and **ORM** (object-relational mapping). Core is lower-level and explicit—you write SQL-like Python that compiles directly to SQL, giving you fine control and predictable performance. ORM abstracts tables into Python classes, making code feel more Pythonic but hiding query behavior behind convenience. For data pipelines, Core is often safer: you see exactly what SQL executes, it's easier to test without a database, and you avoid the hidden query multiplication that ORM enables.

**Lazy loading** is ORM's silent killer. By default, accessing a relationship attribute (e.g., `job.company.industry`) triggers a *new database query* if that data wasn't already loaded—even inside a loop. A pipeline that iterates 10,000 job records and touches one relationship will fire 10,000 extra queries. Without explicit eager loading (`joinedload`, `selectinload`), you don't see this until production when queries run 100× slower than expected. This breaks testability: a unit test with 5 rows passes instantly; the same logic on real data hangs.

The fix: use **Core for extraction/transformation** (explicit, audit-able SQL), **ORM sparingly for single-object operations**, and **always eager-load relationships** if you must use ORM. In pipelines, prefer Core; it forces you to write the SQL you'd write anyway, making code readable and performant by default.

## Practice

**Problem:** You need to extract all job postings with salaries over $100k, grouping by location and work-from-home status, counting records and averaging salary. You also want only jobs posted in the last 30 days. Using ORM with lazy loading, this becomes a performance disaster if you later add filtering on company relationships.

**Solution (Core—recommended for pipelines):**

```sql
SELECT 
    job_location,
    job_work_from_home,
    COUNT(*) as job_count,
    ROUND(AVG(salary_year_avg), 2) as avg_salary
FROM job_postings_fact
WHERE salary_year_avg > 100000
  AND job_posted_date >= CURRENT_DATE - INTERVAL '30 days'
GROUP BY job_location, job_work_from_home
ORDER BY avg_salary DESC;
```

**Using SQLAlchemy Core:**
```python
from sqlalchemy import select, func, and_
from sqlalchemy.sql import text

stmt = (
    select(
        job_postings_fact.c.job_location,
        job_postings_fact.c.job_work_from_home,
        func.count().label("job_count"),
        func.round(func.avg(job_postings_fact.c.salary_year_avg), 2).label("avg_salary"),
    )
    .where(
        and_(
            job_postings_fact.c.salary_year_avg > 100000,
            job_postings_fact.c.job_posted_date >= func.current_date() - text("INTERVAL '30 days'"),
        )
    )
    .group_by(job_postings_fact.c.job_location, job_postings_fact.c.job_work_from_home)
    .order_by(func.avg(job_postings_fact.c.salary_year_avg).desc())
)

results = session.execute(stmt).fetchall()
```

This compiles to exactly one SQL query. Test it without a database by printing `str(stmt)`. Add filters without fear of hidden N+1 queries.

## Notes

- **N+1 query trap:** Looping over ORM objects and accessing relationships is the #1 performance killer in data pipelines. Use `joinedload()`, `selectinload()`, or `contains_eager()` if you must use ORM—or avoid ORM entirely.
- **Core is testable:** You can inspect and validate SQL before execution using `str(stmt)` and `stmt.compile()`. ORM hides this; you only find bugs at runtime.
- **Typing and ORM mismatch:** Core rows are tuples; ORM objects are instances. Mypy struggles with ORM query chaining. Core is easier to type (`list[tuple[str, bool, int, float]]`).
- **Hybrid approach:** Use Core for all extraction/aggregation (90% of pipelines), ORM only for single-object CRUD or very simple queries where you control the relationship depth.
- **Adjacent: connection pooling, batch inserts, `executemany()`:** Lazy loading combines with these—a slow query repeated in a loop defeats connection pooling gains. Always profile full pipeline execution, not individual queries.
