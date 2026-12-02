---
date: 2026-12-02
phase: python
topic: shutil for recursive file operations and cleanup
---

# shutil for recursive file operations and cleanup

*Python for data engineering*

## Concept

`shutil` provides high-level file operations that handle recursive directory traversal and cleanup safely—critical when your data pipeline stages, transforms, or archives files across nested folder structures. Unlike `os.remove()` or `os.rmdir()`, `shutil.rmtree()` deletes entire directory trees in one call, and `shutil.copytree()` preserves permissions and metadata during bulk file movement. This matters because production pipelines often need to atomically swap staging directories, clean failed job outputs, or archive historical data without leaving orphaned intermediate files or partial deletions that corrupt subsequent runs.

Without proper cleanup, pipelines leak temporary directories, fill disk quotas, and become non-idempotent—rerunning a failed job creates conflicts instead of a fresh state. Manual recursive deletion using nested loops is error-prone and doesn't handle symlinks or permission issues consistently across OS platforms. `shutil` abstracts these platform differences and allows you to pass error handlers (via `onerror` callback) to continue cleanup even if some files fail, letting you log failures instead of crashing mid-pipeline.

## Practice

**Problem:** Your data pipeline extracts job postings into a staging directory `/data/staging/job_postings_raw/`, transforms them, and loads into a fact table. If the load fails, you need to roll back by removing the entire staging tree and log which files couldn't be deleted. Without cleanup, re-running the pipeline will conflict with stale files.

```python
import shutil
import logging
from pathlib import Path
from typing import Callable

logger = logging.getLogger(__name__)
staging_dir = Path("/data/staging/job_postings_raw")

def handle_remove_error(func: Callable, path: str, exc_info: tuple) -> None:
    """Callback to log deletion failures without stopping cleanup."""
    logger.warning(f"Failed to remove {path}: {exc_info[1]}")

def rollback_staging() -> None:
    """Atomically remove staging directory after failed load."""
    if staging_dir.exists():
        shutil.rmtree(staging_dir, onerror=handle_remove_error)
        logger.info(f"Rolled back {staging_dir}")

def archive_processed_data(source: Path, archive_base: Path) -> None:
    """Move processed directory to archive, replacing if exists."""
    archive_dest = archive_base / source.name
    if archive_dest.exists():
        shutil.rmtree(archive_dest)
    shutil.move(str(source), str(archive_dest))
    logger.info(f"Archived {source} to {archive_dest}")
```

## Notes

- **Don't ignore `ignore_errors=True`:** Setting `ignore_errors=True` silently swallows failures; use `onerror` callbacks instead to log and monitor what broke during cleanup.
- **Symlinks and permissions:** `shutil.copytree()` follows symlinks by default (`symlinks=False`); set `symlinks=True` if your staging includes symlinked data to avoid copying entire targets.
- **Atomic moves across filesystems:** `shutil.move()` falls back to copy+delete if source and destination are on different mounts; for atomic swaps, verify they're on the same filesystem or use explicit two-phase ops.
- **Connect to idempotency:** Combine `shutil` cleanup with transaction logs (write success marker last) so re-runs detect partial completion and retry safely.
- **Platform differences:** `shutil` handles Windows/POSIX permission differences, but test `onerror` behavior on your target OS—some permission errors behave differently between systems.
