---
date: 2026-12-02
phase: python
topic: subprocess with shell=False and argument arrays
---

# subprocess with shell=False and argument arrays

*Python for data engineering*

## Concept

When calling external processes from Python data pipelines, `subprocess.run()` with `shell=False` and an argument array is the defensive default. Setting `shell=True` spawns a shell interpreter, which introduces injection vulnerabilities if any argument comes from user input, config files, or database records. With `shell=False`, you pass a list of arguments directly to the OS, bypassing shell parsing—each element is treated literally, not as a command to interpret.

This matters in data pipelines because they often run untrusted or semi-trusted inputs: file paths from configs, SQL query parameters, or CLI arguments. A malicious or malformed string in `shell=True` mode can execute arbitrary commands. With `shell=False` and a properly constructed list, the worst case is a failed command, not a compromised system.

The gotcha: `shell=False` requires you to split arguments into a list yourself. Many developers instinctively write `subprocess.run("dbt run --select tag:daily")` with `shell=True` because it "feels" natural. That breaks immediately with `shell=False`. You must pass `["dbt", "run", "--select", "tag:daily"]` instead—no string parsing needed, no shell injection surface.

## Practice

**Problem:** You need to invoke `dbt run` with a selection tag that comes from a database column `dbt_selector` in your job_postings_fact table. The selector might be `"tag:daily"` or `"path:models/staging"`. Build a function that safely executes this without shell injection.

```sql
-- Assume you have fetched dbt_selector from the database
-- e.g., dbt_selector = row["dbt_selector"]

import subprocess
from typing import Optional

def run_dbt_safe(selector: str, dbt_project_dir: str = ".") -> subprocess.CompletedProcess:
    """
    Safely run dbt with a user-supplied selector.
    
    Args:
        selector: Untrusted string from database (e.g., "tag:daily")
        dbt_project_dir: Path to dbt project
    
    Returns:
        CompletedProcess with returncode, stdout, stderr
    
    Raises:
        subprocess.CalledProcessError if dbt exits non-zero
    """
    cmd = ["dbt", "run", "--select", selector, "--project-dir", dbt_project_dir]
    
    result = subprocess.run(
        cmd,
        shell=False,  # Critical: no shell interpretation
        capture_output=True,
        text=True,
        check=False  # Don't raise on non-zero exit; handle yourself
    )
    
    if result.returncode != 0:
        raise subprocess.CalledProcessError(
            result.returncode,
            cmd,
            output=result.stdout,
            stderr=result.stderr
        )
    
    return result

# Usage:
# result = run_dbt_safe("tag:daily")
# print(result.stdout)
```

## Notes

- **Mistake:** Passing `shell=True` with concatenated strings. Even `f"dbt run --select {selector}"` is unsafe if `selector` contains semicolons, pipes, or backticks.
- **Mistake:** Forgetting that `shell=False` requires a list, not a string. The first time you try it, you'll get `TypeError: expected str, bytes or os.PathLike object, not list`—that's the moment to check the docs.
- **Adjacent topic:** Argument escaping and quoting. With `shell=False` you don't need to escape anything; the list structure handles it. This is why it's safer, not just more verbose.
- **Worth revisiting:** Logging and monitoring. Always log the command array (not the selector alone) so you can audit what was actually executed in production. Use `result.stdout` and `result.stderr` for debugging failed runs.
- **Connection to pipeline design:** This pattern pairs well with pydantic validation and type hints—validate the selector string against an enum of allowed values *before* passing to subprocess, reducing the attack surface further.
