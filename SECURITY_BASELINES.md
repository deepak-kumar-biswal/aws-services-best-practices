# Security Baselines

**Identity**
- Use **roles** (human via SSO/Federation; workloads via IAM roles). No long-term access keys.
- Enforce MFA; disable root access keys; break-glass user stored securely.
- Periodically **audit & rotate** credentials; remediate unused access.

**Encryption**
- **CMKs** with key policies scoped to roles; use grants for least-privileged service access.
- Encrypt at rest everywhere; in transit via TLS; enforce HTTPS for S3/API endpoints.

**Network**
- SGs as primary filters; NACLs stateless coarse controls. Deny 0.0.0.0/0 admin access; use **SSM Session Manager**.
- VPC Flow Logs to CloudWatch/S3 with KMS encryption.

**Data**
- Data classification tag; lifecycle rules; least-privileged access paths (Lake -> curated).
- S3: default **Block Public Access**, versioning, MFA Delete for critical buckets.

**Detection**
- Org CloudTrail (multi-Region), CloudWatch alarms, GuardDuty, IAM Access Analyzer, AWS Config rules.
