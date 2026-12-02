---
date: 2026-12-02
phase: python
topic: logging.handlers: rotating files, syslog handlers
---

# logging.handlers: rotating files, syslog handlers

*Python for data engineering*

## Concept

Logging handlers determine *where* log messages go and *how they're managed*. `RotatingFileHandler` writes to disk but automatically archives old files when size or count thresholds are exceeded, preventing log files from consuming unbounded storage. `SyslogHandler` sends logs to the system's syslog daemon (Linux/Unix) or network syslog server, centralizing logs across machines and integrating with standard OS tooling. In data pipelines, this matters because pipelines run for hours or days, generate high log volume, and must survive in production without manual intervention—unbounded logs fill disks, crash jobs, and lose historical evidence of failures.

Without rotation, a single pipeline execution can produce a 10GB log file. Without syslog integration, logs scatter across dozens of worker machines, making post-mortem debugging impossible. `RotatingFileHandler` solves the disk problem; `SyslogHandler` solves the observability problem. Both are essential for pipelines that extract, transform, and load data at scale.

## Practice

**Problem:** Your ETL pipeline logs job postings ingestion and transformations. After running daily for a month, the log file is 50GB and fills the disk, crashing the pipeline. You need logs rotated by size and also sent to a centralized syslog server for compliance and debugging.

```python
import logging
import logging.handlers
import sys

# RotatingFileHandler: rotate when file hits 100MB or after 10 backups
file_handler = logging.handlers.RotatingFileHandler(
    filename='pipelines/job_postings_etl.log',
    maxBytes=100 * 1024 * 1024,  # 100 MB
    backupCount=10
)
file_handler.setFormatter(logging.Formatter(
    '%(asctime)s | %(name)s | %(levelname)s | %(message)s'
))

# SyslogHandler: send to local syslog or remote server
syslog_handler = logging.handlers.SyslogHandler(
    address=('syslog.company.internal', 514)  # or '/dev/log' for local
)
syslog_handler.setFormatter(logging.Formatter(
    'job_postings_etl[%(process)d]: %(levelname)s - %(message)s'
))

logger = logging.getLogger('job_postings_etl')
logger.setLevel(logging.INFO)
logger.addHandler(file_handler)
logger.addHandler(syslog_handler)

# Usage
logger.info("Starting ingestion: job_postings_fact table")
logger.warning(f"Skipped {100} rows with NULL salary_year_avg")
logger.error("Failed to connect to warehouse; retrying in 60s")
```

## Notes

- **Rotation naming**: `RotatingFileHandler` appends `.1`, `.2`, etc. to old files; configure `backupCount` to match your retention policy (e.g., 10 backups × 100MB ≈ 1GB total).
- **Syslog levels matter**: syslog has fewer severity levels than Python logging; map DEBUG/INFO to INFO, WARNING/ERROR to WARN/ERR, or use a custom `SyslogHandler` subclass to remap.
- **Timestamp gotcha**: syslog handlers ignore your formatter's timestamp (syslog daemon adds its own); include job/process context in the message itself instead.
- **Network resilience**: `SyslogHandler` with UDP can silently drop logs if the syslog server is down; use TCP or implement retry logic for critical alerts.
- **Adjacent topics**: structured logging (JSON formatters), log aggregation stacks (ELK, Splunk), and correlation IDs for tracing requests across machines all build on these handlers.
