---
date: 2026-12-14
phase: cloud
topic: Idle resource identification: unused VM and storage
---

# Idle resource identification: unused VM and storage

*Cloud platforms and storage*

## Concept

Idle resource identification is the process of discovering and cataloging cloud infrastructure—VMs, storage volumes, databases, and compute instances—that consume costs without active use. These resources accumulate through failed deployments, forgotten experiments, or over-provisioning; they represent pure waste. In multi-cloud or large enterprise environments, identifying idle resources requires systematic querying of cloud provider APIs and resource metadata, then correlating usage metrics (CPU, network I/O, storage reads/writes) against actual workload patterns.

This matters because idle resources often account for 15–30% of cloud spend in mature organizations. Without visibility, teams cannot distinguish between intentionally reserved capacity and genuinely forgotten infrastructure. The cost compounds monthly while the business receives zero value. Query performance also suffers when unused compute nodes or bloated storage tiers remain attached to active clusters, introducing network latency and unnecessary failover complexity.

## Practice

**Problem:** You maintain a job posting database. Storage costs have increased 40% month-over-month. You suspect old job posting records (older than 2 years, never queried) are stored in hot tiers. Identify job posting records that should be archived to cold storage.

```sql
SELECT 
  DATE_TRUNC('month', job_posted_date) AS post_month,
  COUNT(*) AS record_count,
  ROUND(COUNT(*) * 0.001, 2) AS estimated_gb,
  CURRENT_DATE - MAX(job_posted_date) AS days_since_last_post
FROM job_postings_fact
WHERE job_posted_date < CURRENT_DATE - INTERVAL '2 years'
GROUP BY DATE_TRUNC('month', job_posted_date)
ORDER BY post_month ASC;
```

This query surfaces how much data is older than the retention threshold, organized by cohort. The result informs whether to move records to Glacier/Archive Storage and reduces hot tier costs proportionally.

## Notes

- **Common mistake:** Confusing "not recently queried" with "can be deleted"—archive instead, respecting compliance and legal holds.
- **Adjacent topic:** Cost allocation tagging; idle resources are easiest to spot when tagged by team/project, enabling chargeback accountability.
- **Adjacent topic:** Query performance profiling; unused indexes and unarchived cold data inflate scan times and memory pressure.
- **Metric to track:** Cost-per-query and cost-per-GB-scanned; both rise sharply when stale data remains in active tiers.
- **Worth revisiting:** Establish automated archive policies (e.g., move records >18 months old nightly) so idle identification becomes continuous, not reactive.
