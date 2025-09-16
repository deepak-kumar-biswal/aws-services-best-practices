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
