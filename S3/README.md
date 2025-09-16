# Amazon S3

## Overview
- Durable object storage for data lake, static sites, logs, backups.
- Storage classes: Standard, IA, One Zone-IA, Glacier Instant/Deep, Intelligent-Tiering.
- Strong read-after-write consistency for PUT/DELETE of objects.

## Key Capabilities
- Bucket policies + Block Public Access; Object Ownership (ACLs disabled).
- Lifecycle policies for tiering/expiry; versioning; MFA Delete.
- S3 Inventory, S3 Access Points + MRAP; S3 Replication (CRR/SRR).
- Event notifications (SQS, SNS, Lambda).

## Limits & Quotas (check **Service Quotas** for your account/Region)
- Check bucket count quota; unlimited objects; object size up to 5 TB (multipart).
- Request rates automatically scale; per-request and bandwidth charges.
- Policy size limits; replication time/cost considerations.

## Best Practices (Engineering)
- Enable **Block Public Access** at account and bucket; **Object Ownership = Bucket owner enforced**.
- Turn on **versioning**; use **lifecycle** to transition/delete old versions.
- Use **partitioned prefixes** for lakes (e.g., `dt=YYYY/MM/DD`).
- Prefer **Parquet/ORC + compression** for analytics (Athena/Glue).

## Security Standards
- Default **SSE-KMS**; bucket policies with least privilege; VPC endpoints.
- S3 Access Points for multi-tenant; prevent public ACLs/policies.
- Log access with CloudTrail data events; require TLS (aws:SecureTransport).

## Resiliency / DR
- CRR for cross-Region DR; replication of delete markers depends on config.
- Versioning + MFA Delete for critical datasets.

## Observability
- S3 server access logs (to a dedicated log bucket) or CloudTrail data events.
- S3 Storage Lens for usage; CloudWatch metrics on bytes, requests, 4xx/5xx.

## Cost Optimization
- Lifecycle to IA/Glacier; Intelligent-Tiering for unknown access patterns.
- Compress + columnar to reduce Athena scan $; avoid small object explosion.

## Terraform (snippet)
```hcl
resource "aws_s3_bucket" "data" {
  bucket = "prod-adenium-data"
  force_destroy = false
  tags = { Environment = "prod", Application = "adenium" }
}
resource "aws_s3_bucket_ownership_controls" "this" {
  bucket = aws_s3_bucket.data.id
  rule { object_ownership = "BucketOwnerEnforced" }
}
resource "aws_s3_bucket_public_access_block" "this" {
  bucket                  = aws_s3_bucket.data.id
  block_public_acls       = true
  ignore_public_acls      = true
  block_public_policy     = true
  restrict_public_buckets = true
}
resource "aws_s3_bucket_versioning" "this" {
  bucket = aws_s3_bucket.data.id
  versioning_configuration { status = "Enabled" }
}
resource "aws_s3_bucket_server_side_encryption_configuration" "this" {
  bucket = aws_s3_bucket.data.id
  rule { apply_server_side_encryption_by_default { sse_algorithm = "aws:kms" } }
}
```

## AWS CLI (snippet)
```bash
aws s3api put-public-access-block --bucket prod-adenium-data \
  --public-access-block-configuration BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
```

## Python (boto3) (snippet)
```python
import boto3, json
s3 = boto3.client("s3")
resp = s3.get_public_access_block(Bucket="prod-adenium-data")
print(json.dumps(resp["PublicAccessBlockConfiguration"], indent=2))
```
