---
date: 2026-12-03
phase: python
topic: importlib.metadata for reading installed package versions
---

# importlib.metadata for reading installed package versions

*Python for data engineering*

## Concept

`importlib.metadata` is the standard library module for querying metadata about installed packages—names, versions, entry points, and dependencies—without importing them. This matters in data pipelines because you often need to log or validate the exact version of pandas, dbt, or Airflow running in production without side effects or circular imports. It replaces the deprecated `pkg_resources` and works reliably across virtual environments, containers, and CI/CD systems.

Without it, you either hardcode versions (breaks on upgrades), use fragile string parsing of `pip list` output, or import packages just to read `__version__` (slow, can trigger initialization code). In a typed, testable pipeline, `importlib.metadata` lets you assert dependencies at runtime before processing begins, fail fast with clear errors, and generate accurate audit logs of your stack.

## Practice

**Problem:** Your data pipeline needs to verify that pandas ≥ 1.3.0 is installed before transforming a large job_postings_fact table. If the version is insufficient, log which version exists and raise a typed error. Write a reusable function that checks this and returns the actual version.

```python
from importlib.metadata import version, PackageNotFoundError
from typing import Tuple

def validate_pandas_version(min_major: int = 1, min_minor: int = 3) -> Tuple[int, int, int]:
    """
    Check pandas version meets minimum requirement.
    
    Returns:
        Tuple of (major, minor, patch) version numbers.
        
    Raises:
        PackageNotFoundError: pandas not installed.
        ValueError: version below minimum requirement.
    """
    try:
        ver_string = version("pandas")
    except PackageNotFoundError as e:
        raise PackageNotFoundError("pandas not installed; required for job_postings_fact ETL") from e
    
    parts = tuple(int(x) for x in ver_string.split(".")[:3])
    if parts[:2] < (min_major, min_minor):
        raise ValueError(
            f"pandas {ver_string} installed but {min_major}.{min_minor}+ required"
        )
    return parts

# Usage in pipeline
if __name__ == "__main__":
    ver = validate_pandas_version(1, 3)
    print(f"✓ pandas {ver[0]}.{ver[1]}.{ver[2]} validated")
```

## Notes

- **Don't parse `__version__` strings manually.** Use `packaging.version.parse()` if you need comparison logic; `importlib.metadata.version()` returns a string that may contain pre-release or local tags.
- **Entry points are powerful.** Use `entry_points()` to discover plugins or task handlers registered by installed packages—great for dynamic pipeline loading without hardcoding imports.
- **Combine with dataclass freezing and pytest fixtures.** Validate versions in a setup fixture and cache the result; this avoids repeated filesystem calls during test runs.
- **Adjacent: `sys.modules`, dependency graphs, and lock files.** Know what's already imported; understand how to read `requirements.txt` or `pyproject.toml` for declared vs. actual versions.
- **Revisit when upgrading environments.** Use this in CI/CD smoke tests to catch version mismatches before production runs; pair with logging to audit trail every job_postings_fact transformation's dependency footprint.
