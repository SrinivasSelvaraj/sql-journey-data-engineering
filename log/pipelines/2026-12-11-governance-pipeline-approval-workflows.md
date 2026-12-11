---
date: 2026-12-11
phase: pipelines
topic: Governance: pipeline approval workflows
---

# Governance: pipeline approval workflows

*Pipelines and orchestration*

## Concept

Pipeline approval workflows enforce a human or automated gate before data transformations reach production. They sit between code commit and execution, catching schema changes, breaking transformations, permission violations, and business logic errors before they corrupt downstream datasets. Without them, a single typo in a join condition or a silent type coercion can silently propagate bad data through your warehouse for days, triggering cascading failures in reports and ML models that depend on it.

The workflow typically includes: (1) a change manifest that declares what will execute, (2) automated validation checks (schema drift, lineage conflicts, permission scopes), (3) a human or policy-based approval step, and (4) an audit log that records who approved what and when. This matters most when multiple teams own different parts of the pipeline, when regulatory compliance requires attestation, or when transformations affect high-impact domains like billing or customer segmentation.

Without approval gates, teams discover data quality issues reactively—after they've already corrupted fact tables. The cost of fixing bad data downstream (restatement, customer trust, regulatory fines) far exceeds the latency cost of a 15-minute approval loop.

## Practice

**Problem:** You maintain `job_postings_fact`. A junior analyst writes a transformation that joins job postings to a new external vendor table on `job_location`, but the vendor table uses a different location format (e.g., "New York, NY" vs. "new-york-ny"). The join produces NULLs for 40% of rows. Without approval workflow, this silently updates `job_postings_fact` tonight, breaking all downstream salary analysis dashboards by morning.

**Solution — approval workflow check:**

```sql
-- Pre-deployment validation query
SELECT 
  COUNT(*) as total_rows,
  COUNT(CASE WHEN job_location IS NULL THEN 1 END) as null_locations,
  ROUND(100.0 * COUNT(CASE WHEN job_location IS NULL THEN 1 END) / COUNT(*), 2) as null_pct
FROM (
  SELECT jp.job_id, jp.job_location, vt.vendor_location
  FROM job_postings_fact jp
  LEFT JOIN vendor_table vt 
    ON LOWER(REPLACE(jp.job_location, ' ', '-')) = vt.vendor_location
  LIMIT 10000
)
WHERE null_pct > 5.0
HAVING null_pct > 5.0;

-- Approval gate logic: if null_pct > 5%, require human review + sign-off
-- Ticket is blocked until analyst fixes the join logic or documents the expected loss
```

The query surfaces data quality risk *before* deployment. Approval system sends this result to the pipeline owner, who either approves with documented exception or rejects, forcing the analyst to fix the location normalization logic.

## Notes

- **Common mistake:** approval workflows that are too slow or cumbersome create pressure to bypass them (manual deployments, shadow pipelines). Keep the happy path under 5 minutes; only escalate complex changes.
- **Data lineage integration:** approval workflows must know downstream dependents. If `job_postings_fact` feeds three dashboards and an ML model, rejection should auto-notify all owners of the blocked change.
- **Automated vs. manual gates:** use automated checks (schema validation, row count deltas, null % thresholds) to pass 80% of safe changes instantly; reserve human approval for logic changes, permission escalations, or anomalies.
- **Audit and rollback:** every approval must log the approver, timestamp, and change hash. Pair with rollback capability so a bad approval can be undone in <5 minutes.
- **Revisit:** this connects to data contracts, CI/CD for data, and observability (you need robust monitoring to know *when* a bad change slipped through).
