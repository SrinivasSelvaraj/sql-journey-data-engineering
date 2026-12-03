---
date: 2026-12-03
phase: python
topic: poetry and pip-tools for deterministic dependency locking
---

# poetry and pip-tools for deterministic dependency locking

*Python for data engineering*

## Concept

Dependency locking ensures your Python pipeline runs identically across machines and time by pinning exact versions of every transitive dependency. `poetry` manages your project's direct dependencies and lock file (`poetry.lock`), while `pip-tools` compiles requirements with `pip-compile` to generate reproducible `requirements.txt`. Without locking, upgrading a minor dependency can silently break your data pipeline months later—your code hasn't changed, but numpy, pandas, or a JSON parser did. This matters especially in data engineering where pipelines run on schedulers, CI/CD systems, and production VMs that may have different base images.

The lock file captures not just `pandas==2.0.1` but every sub-dependency: `numpy==1.24.3`, `python-dateutil==2.8.2`, etc. When a teammate or the production environment installs from the lock file, they get byte-for-byte identical behavior. Without it, `pip install -r requirements.txt` with `pandas>=2.0` might pull `2.1.4` on Tuesday and `2.2.1` on Wednesday, causing a schema mismatch or type coercion surprise mid-pipeline.

## Practice

**Problem:** Your ETL reads job postings, transforms salary and location fields, and writes to a fact table. A downstream BI tool depends on consistent types and NULL handling. You've specified `pandas>=1.5` and `sqlalchemy>=2.0`, but after three months, a minor update to `pyarrow` changes timestamp parsing behavior, corrupting your `job_posted_date` column.

**Solution:** Lock your dependencies with Poetry.

```
# pyproject.toml
[tool.poetry.dependencies]
python = "^3.10"
pandas = "^2.0"
sqlalchemy = "^2.0"
pyarrow = "^12.0"

# Then run: poetry lock
# This generates poetry.lock with all pinned versions

# In CI/production, use: poetry install
# This installs exact versions from poetry.lock

# Alternative with pip-tools:
# requirements.in contains your direct deps
# pip-compile requirements.in → requirements.txt (all pinned)
# pip install -r requirements.txt
```

## Notes

- **Mistake:** Committing `poetry.lock` or `requirements.txt` to `.gitignore`—you lose reproducibility across the team. Always commit lock files to version control.
- **Mistake:** Using `pip install package` directly in production instead of installing from lock file; you're recreating the non-deterministic environment you tried to prevent.
- **Connection:** Lock files pair with containerization (Docker); freeze dependencies in the lock file, then `RUN poetry install` in a Dockerfile for bit-identical images.
- **Revisit:** Understand transitive vs. direct dependencies; use `poetry show --tree` or `pip freeze` to audit what's actually installed, especially before data validation tests.
- **Adjacent:** This complements type hints and schema validation—locked, known versions let you trust that `pd.Series.str.lower()` behaves the same way every run, reducing flaky tests.
