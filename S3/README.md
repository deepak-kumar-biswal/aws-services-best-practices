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


## Service Architecture Patterns
- Private data lake with Access Points + MRAP
- Static site via CloudFront **OAC**
- Event-driven (S3 → SQS/Lambda)


## Networking & VPC Guidance
- Use **Gateway Endpoint** for S3; block public access; restrict bucket policy to VPC endpoints or CloudFront OAC


## Monitoring & Observability (CW/X-Ray)
- CloudTrail data events; S3 server access logs or Storage Lens; metrics on 4xx/5xx


## Compliance & Governance Notes
- Object Ownership = Bucket owner enforced; versioning + object lock (if required)


## Disaster Recovery / Resiliency Patterns
- CRR/SRR for DR; replication metrics; replicate delete markers per policy


## CI/CD Integration
- Bucket policies and lifecycle via IaC; validate policies pre-merge; block-public-access guardrails


## Common Pitfalls / Anti-Patterns
- Public buckets; ACLs enabled; millions of tiny files; no lifecycle policies


## Reference Architectures & Diagrams
### ASCII: Private S3 with Access via VPC Endpoints

 [App Subnet] --(Interface EP: S3 Access Point)*--> [VPC] --(GW Endpoint)--> [S3 Bucket]
   * or use Access Point + OAC via CloudFront for public distribution

- Draw.io: `diagrams/s3-private.drawio`


## Security Threat Model
- Public exposure → **Block Public Access/OAC**
- Data exfiltration → endpoint/bucket policy conditions
- Integrity → versioning/MFA delete


## Performance Tuning Tips
- Use **multipart**; parallel PUTs; S3 Transfer Acceleration when needed


## Infrastructure as Code (CloudFormation & CDK)
### CloudFormation
```yaml
Resources:
  Bucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: prod-adenium-data
      OwnershipControls:
        Rules:
          - ObjectOwnership: BucketOwnerEnforced
```

### CDK (TypeScript)
```ts
import { Stack } from 'aws-cdk-lib';
import { aws_s3 as s3 } from 'aws-cdk-lib';
const b = new s3.Bucket(this, 'Data', { blockPublicAccess: s3.BlockPublicAccess.BLOCK_ALL, enforceSSL: true });
```


## Cost Modeling Examples
- Lifecycle to IA/Glacier; Intelligent-Tiering for unknown patterns; estimate Athena scan saved by Parquet/Compression
