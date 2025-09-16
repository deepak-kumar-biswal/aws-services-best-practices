# AWS CloudTrail

## Overview
- Records API activity and data events; critical for audit and forensics.
- Organization trails for centralized governance.

## Key Capabilities
- Event history; multi-Region/org trails; data events (S3, Lambda, DynamoDB Streams, etc.).
- S3 delivery with SSE-KMS; CloudTrail Lake for analytics; Insights for anomaly detection.

## Limits & Quotas (check **Service Quotas** for your account/Region)
- Trails per Region; event selectors; CloudTrail Lake ingestion/retention limits.

## Best Practices (Engineering)
- Enable **org-wide, multi-Region** trail; encrypt with CMK; log **data events** for critical buckets/functions.
- Write to dedicated log bucket; block deletes; lifecycle + object lock (if required).

## Security Standards
- Restrict trail changes; SCP deny disabling CloudTrail; KMS key policy scoped to CloudTrail + auditors.

## Resiliency / DR
- Cross-Region replication of logs (if required); integrity validation; digest files enabled.

## Observability
- Forward logs to SIEM; alerts for DeleteTrail/StopLogging/PutBucketPolicy on log bucket.

## Cost Optimization
- Scope data events to critical resources; use Lake for targeted analytic needs.

## Terraform (snippet)
```hcl
resource "aws_cloudtrail" "org" {
  name                       = "org-trail"
  is_organization_trail      = true
  is_multi_region_trail      = true
  s3_bucket_name             = aws_s3_bucket.trail.id
  kms_key_id                 = aws_kms_key.trail.arn
  include_global_service_events = true
}
```

## AWS CLI (snippet)
```bash
aws cloudtrail create-trail --name org-trail --is-organization-trail --is-multi-region-trail --s3-bucket-name org-trail-logs
```

## Python (boto3) (snippet)
```python
import boto3
ct = boto3.client("cloudtrail")
print(ct.describe_trails(includeShadowTrails=True))
```
