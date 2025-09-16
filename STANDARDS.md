# Engineering Standards (Global)

**Regions & accounts**
- Separate **prod/non-prod** in different AWS accounts. Use OUs per env (prod, staging, dev, sandboxes).
- Prefer Regions with **3+ AZs** and required services. Document data residency constraints.
- Use **AWS Organizations** with **SCP guardrails** and **centralized logging**.

**Naming**
- `{env}-{app}-{component}-{purpose}` (e.g., `prod-adenium-web-alb`).
- Keep to lowercase, hyphen-separated; include **owner** and **cost-center** tags.

**Tagging (required keys)**
- `Environment`, `Application`, `Owner`, `CostCenter`, `DataClass`, `Backup`, `Criticality`, `Compliance`.

**Networking**
- Default private-first. Public subnets only for ingress edges (ALB/NLB/CloudFront/APIGW).
- Use **VPC endpoints** for S3, DynamoDB, SSM, KMS. Prefer **PrivateLink** for cross-VPC services.

**Security defaults**
- **SSE-KMS by default** on data stores (S3, RDS, DynamoDB, Logs, EBS).
- **IAM roles** with **least privilege**; avoid long-lived keys. Require MFA for any console users.
- **Block Public Access** on S3 account & buckets. S3 **Object Ownership = Bucket owner enforced**.

**Resiliency**
- Multi-AZ for stateful services; active/passive failover via Route53 where needed.
- DR tiers: RTO/RPO documented; backups + cross-Region replication for Tier-1.

**Observability**
- **CloudWatch Logs** + metrics + alarms + dashboards. Set **log retention** explicitly.
- Trace with **X-Ray** where applicable. Ship critical logs to a central account.

**CI/CD**
- Git-based flow, environment-specific workspaces, OPA/Conftest policy checks, `terraform validate/plan` with change approvals.
