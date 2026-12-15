---
date: 2026-12-15
phase: cloud
topic: IP address charges: unused elastic IPs
---

# IP address charges: unused elastic IPs

*Cloud platforms and storage*

## Concept

Elastic IPs (EIPs) in AWS are static public IP addresses that persist even when an EC2 instance is stopped, making them valuable for maintaining consistent endpoints. However, AWS charges for EIPs that are allocated but not associated with a running instance—typically $0.005/hour per unused EIP. This creates a hidden cost that accumulates quickly: an unattached EIP costs ~$36/month, making unused elastic IPs one of the easiest billing surprises to miss.

The cost matters because data engineering workloads often spin up and tear down infrastructure rapidly. Teams may allocate an EIP for a job, release the instance, but forget to release the EIP itself. Over months, dozens of orphaned IPs can accumulate across development, testing, and production environments. Without visibility into EIP allocation and usage, your monthly bill grows while you receive no computational benefit.

Without tracking unused EIPs, cloud costs become unpredictable and "waste" becomes invisible. This directly impacts resource planning and makes it harder to attribute infrastructure spending to actual workloads. It's a small problem per EIP but a systematic one—the kind that reveals poor infrastructure hygiene and lack of automation.

## Practice

**Problem:** A data team needs to identify all Elastic IPs provisioned in their AWS account and flag which ones are not currently attached to running instances, so they can clean up unused allocations and reduce unnecessary charges.

```sql
SELECT
    allocation_id,
    public_ip,
    instance_id,
    association_id,
    allocation_timestamp,
    CASE 
        WHEN instance_id IS NULL OR instance_id = '' THEN 'UNASSOCIATED - INCURRING CHARGES'
        ELSE 'ASSOCIATED'
    END AS eip_status,
    DATEDIFF(day, allocation_timestamp, CURRENT_DATE) AS days_allocated
FROM aws_elastic_ips
WHERE allocation_timestamp IS NOT NULL
ORDER BY eip_status DESC, days_allocated DESC;
```

This query surfaces which EIPs are costing money (those without an associated instance), how long they've been allocated, and prioritizes cleanup by tenure.

## Notes

- **Automation over vigilance:** Use AWS Config rules or CloudTrail monitoring to automatically alert when EIPs are allocated but unassociated for >7 days rather than relying on monthly bill reviews.
- **Related cost centers:** Unused NAT Gateways ($32/month), stopped RDS instances, and orphaned EBS volumes follow the same pattern—allocation without active use.
- **Tag and enforce:** Tag all EIPs with project, environment, and cost center; use resource-based policies to prevent allocation without required tags.
- **Lifecycle automation:** Terraform or CloudFormation should handle EIP creation/destruction as part of infrastructure-as-code, never manual allocation.
- **Revisit:** This connects to cost allocation tagging, reserved capacity planning, and infrastructure drift detection—all part of "observing your spend" in cloud engineering.
