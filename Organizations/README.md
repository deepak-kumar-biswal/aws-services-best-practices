# AWS Organizations & SCP

## Overview
- Multi-account governance with OUs, consolidated billing, and policy control.
- Service Control Policies (SCP) act as permission guardrails.

## Key Capabilities
- Create/Invite accounts; SCPs; Tag policies; CloudFormation StackSets; delegated admins.

## Limits & Quotas (check **Service Quotas** for your account/Region)
- Accounts per org; OUs per root/OU; policy size/attachments.

## Best Practices (Engineering)
- Root OU → env OUs (prod/nonprod/security/logging). Attach broad allow-list at Root; stricter at OU.
- Deny disabling security services; restrict Regions; deny creating IAM users/keys.
- Use delegated admin for GuardDuty/Config/CloudTrail/Backup.

## Security Standards
- Management account is sensitive; keep workloads out of it; enforce MFA and limited roles.
- Test SCPs; avoid blanket denies that block break-glass; document exception process.

## Resiliency / DR
- Separate blast radius by account; use shared services accounts for network/kms/logging.

## Observability
- Org-level CloudTrail; AWS Config aggregator; Cost & Usage Reports at payer.

## Cost Optimization
- Consolidated discounts; standard AWS charges apply per account; watch inter-account data transfer.

## Terraform (snippet)
```hcl
resource "aws_organizations_policy" "deny_unapproved_regions" {
  name        = "Deny-Unapproved-Regions"
  description = "Guardrail: deny non-approved regions"
  content     = file("scp-deny-unapproved-regions.json")
}
```

## AWS CLI (snippet)
```bash
aws organizations list-accounts
```

## Python (boto3) (snippet)
```python
import boto3
org = boto3.client("organizations")
print([a["Id"] for a in org.list_accounts()["Accounts"]])
```


## Service Architecture Patterns
- Baseline pattern + high-availability option; consider managed alternatives to reduce undifferentiated heavy lifting.
- Use decoupling (SQS/SNS/EventBridge) between tiers; prefer async for bursty workloads.


## Networking & VPC Guidance
- Private-first; endpoints for service access; SG least-privilege; NACLs coarse, SGs fine-grained.
- Split subnets: public ingress, private app, private data; two+ AZs minimum.


## Monitoring & Observability (CW/X-Ray)
- Emit structured JSON logs; set log retention; dashboards on latency/error rate/saturation.
- Add traces/segments for critical paths; alarms on SLOs + anomaly detection.


## Compliance & Governance Notes
- Tag data with classification; encrypt at rest/in transit; map to CIS AWS Foundations controls.
- Enable CloudTrail/Config; document data residency; apply SCP guardrails.


## Disaster Recovery / Resiliency Patterns
- Multi-AZ HA; backup/restore tested; RTO/RPO documented; cross-Region strategy where needed.


## CI/CD Integration
- Validate with `terraform validate`, policy-as-code (Conftest/OPA), and drift detection.
- Blue/green or canary deployments; approvals for prod; SBOM/artifact signing.


## Common Pitfalls / Anti-Patterns
- Public exposure by default; hardcoded credentials; no retention on logs; single-AZ deployments.


## Reference Architectures & Diagrams
- Include ASCII diagram below; maintain a draw.io source in `/diagrams` with AWS official icons.


## Security Threat Model
- STRIDE-style bullets: spoofing, tampering, repudiation, information disclosure, DoS, elevation of privilege.
- List mitigations: IAM least-priv, KMS, WAF/Shield, rate limits, private networking, logging.


## Performance Tuning Tips
- Right-size, prefer ARM/Graviton where supported; cache and batch; parallelize safely.


## Infrastructure as Code (CloudFormation & CDK)
- **CloudFormation**: minimal stack showing resource; **CDK**: minimal construct in TypeScript.


## Cost Modeling Examples
- Rough-order-of-magnitude (ROM) with assumptions; link to calculators; show scaling impact.
