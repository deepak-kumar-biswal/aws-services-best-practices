# AWS KMS

## Overview
- Managed key service for encryption at rest and in-transit integrations.
- Backs SSE-KMS for S3/EBS/RDS/Logs etc.; supports grants and key policies.

## Key Capabilities
- Customer managed keys (symmetric/asymmetric), automatic rotation, aliases.
- Grants for scoped delegation; multi-Region keys; key policies + IAM integration.

## Limits & Quotas (check **Service Quotas** for your account/Region)
- Key policy size; API rate limits; grant count per key; CMK per account considerations.

## Best Practices (Engineering)
- Centralize critical keys in security account; enforce **least privilege** key policies.
- Use grants for workload access; deny wildcards; enable rotation where appropriate.
- Monitor usage via CloudTrail; restrict kms:Decrypt to necessary principals/contexts.

## Security Standards
- Separation of duties (key admins vs users); break-glass with approval.
- Define encryption context; use VPC endpoints for KMS when calling privately.

## Resiliency / DR
- Multi-Region keys for replicated datasets; plan for key deletion with waiting period; test recovery paths.

## Observability
- CloudTrail key events; Config rules for encryption checks; alarms on disable/delete events.

## Cost Optimization
- Understand request charges; minimize high-frequency encrypt/decrypt by using data keys caching.

## Terraform (snippet)
```hcl
resource "aws_kms_key" "app" {
  description             = "App CMK"
  deletion_window_in_days = 30
  enable_key_rotation     = true
  policy = data.aws_iam_policy_document.kms.json
}
resource "aws_kms_alias" "app" { name = "alias/prod-adenium-app" target_key_id = aws_kms_key.app.id }
```

## AWS CLI (snippet)
```bash
aws kms list-keys
```

## Python (boto3) (snippet)
```python
import boto3
kms = boto3.client("kms")
aliases = kms.list_aliases()["Aliases"]
print([a["AliasName"] for a in aliases if "AliasName" in a])
```
