# AWS IAM

## Overview
- Identity, permissions, and policies for users, roles, and federated principals.
- Prefer SSO/federation + roles over IAM users.

## Key Capabilities
- Identity-based & resource-based policies; permission boundaries; session tags.
- Access Analyzer; policy validation; roles anywhere; service-linked roles.

## Limits & Quotas (check **Service Quotas** for your account/Region)
- Policy size; inline vs managed counts; role/session duration limits.
- STS call rate limits; tags per principal.

## Best Practices (Engineering)
- Use **roles & temporary credentials**; enforce MFA where applicable.
- Least privilege & scoped conditions; deny-by-default SCP guardrails.
- Use permission boundaries for developer roles; split duties (admin vs deploy).

## Security Standards
- No long-lived keys; rotate legacy keys; block root API keys; log all IAM activities.
- Use Access Analyzer to detect public/forwarded access; validate policies.

## Resiliency / DR
- Break-glass access with strict logging + time-bound permissions.

## Observability
- CloudTrail for all IAM actions; Config rules for MFA/keys/roles.

## Cost Optimization
- IAM itself is free; costs emerge from ancillary services (STS, CloudTrail, KMS).

## Terraform (snippet)
```hcl
resource "aws_iam_role" "app" {
  name = "prod-adenium-app"
  assume_role_policy = jsonencode({
    Version = "2012-10-17",
    Statement = [{
      Effect = "Allow",
      Principal = { Service = "ec2.amazonaws.com" },
      Action   = "sts:AssumeRole"
    }]
  })
}
resource "aws_iam_role_policy" "least" {
  role = aws_iam_role.app.id
  policy = jsonencode({
    Version = "2012-10-17",
    Statement = [{
      Effect = "Allow",
      Action = ["s3:GetObject"],
      Resource = ["arn:aws:s3:::prod-adenium-data/*"]
    }]
  })
}
```

## AWS CLI (snippet)
```bash
aws iam get-account-summary
```

## Python (boto3) (snippet)
```python
import boto3, json
iam = boto3.client("iam")
role = iam.get_role(RoleName="prod-adenium-app")
print(json.dumps(role["Role"], default=str, indent=2))
```
