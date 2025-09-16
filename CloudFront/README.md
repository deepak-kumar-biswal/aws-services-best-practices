# Amazon CloudFront

## Overview
- Global CDN for static/dynamic content; integrates with S3, ALB, API Gateway.
- Security at edge: AWS WAF, Shield, geo restrictions, signed URLs/cookies.

## Key Capabilities
- Origin Access Control (OAC) for S3; cache policies; origin request policies; functions@edge/CloudFront Functions.

## Limits & Quotas (check **Service Quotas** for your account/Region)
- Behaviors per distribution; distribution count per account; invalidation rate limits.

## Best Practices (Engineering)
- Use **OAC** to lock S3 buckets; TLS1.2+; HSTS; compress at edge; cache-busting via versioned paths.
- Separate behaviors for static vs API; tune TTLs; origin shields for high cache hit ratio.

## Security Standards
- Enable WAF; geo/IP blocks as needed; signed URLs for private content; S3 block public access with OAC only.

## Resiliency / DR
- Multi-origin failover (primary/secondary) with health checks; regional edge caches.

## Observability
- Real-time metrics; standard logs to S3/Kinesis; CloudWatch metrics; attack logs in WAF.

## Cost Optimization
- Compress and cache; minimize invalidations; choose price class appropriately.

## Terraform (snippet)
```hcl
resource "aws_cloudfront_distribution" "cdn" {
  enabled = true
  origin {
    domain_name = aws_s3_bucket.data.bucket_regional_domain_name
    origin_id   = "s3-origin"
    s3_origin_config { origin_access_identity = null } # Prefer OAC via separate resource
  }
  default_cache_behavior {
    allowed_methods  = ["GET","HEAD"]
    cached_methods   = ["GET","HEAD"]
    target_origin_id = "s3-origin"
    viewer_protocol_policy = "redirect-to-https"
  }
  default_root_object = "index.html"
  price_class = "PriceClass_100"
}
```

## AWS CLI (snippet)
```bash
aws cloudfront list-distributions
```

## Python (boto3) (snippet)
```python
import boto3
cf = boto3.client("cloudfront")
print([d["Id"] for d in cf.list_distributions().get("DistributionList",{}).get("Items",[])])
```
