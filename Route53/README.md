# Amazon Route 53

## Overview
- Highly available DNS with health checks and traffic policies.
- Supports public and private hosted zones; integration with Cloud Map.

## Key Capabilities
- Routing policies: simple, weighted, latency, geolocation, geoproximity, failover, multivalue answer, IP-based.
- Health checks + DNS failover (active-active or active-passive).
- Traffic Flow (visual policies), alias targets for AWS resources (ALB/CloudFront/API GW).

## Limits & Quotas (check **Service Quotas** for your account/Region)
- Records per hosted zone (check Service Quotas); hosted zones per account; API rate limits.
- Health check limits; traffic policy limits; reusable delegation sets quotas.

## Best Practices (Engineering)
- Use **alias** to AWS endpoints; enable health checks where failover is required.
- Separate zones per environment; use private hosted zones for internal names.
- Automate via IaC; keep TTLs balanced (low for dynamic, higher for static).

## Security Standards
- Least-privilege on change sets; DNSSEC for public zones if compliance requires.
- Audit changes via CloudTrail; restrict hosted zone modifications to pipeline roles.

## Resiliency / DR
- Active-active with multivalue/latency + health checks; active-passive with failover records.

## Observability
- Query logging to CloudWatch or S3 via VPC resolver query logging; health check metrics.

## Cost Optimization
- Minimize unnecessary health checks; consolidate hosted zones when appropriate.

## Terraform (snippet)
```hcl
resource "aws_route53_zone" "public" { name = "example.com" }
resource "aws_route53_record" "www" {
  zone_id = aws_route53_zone.public.zone_id
  name    = "www"
  type    = "A"
  alias {
    name                   = aws_lb.web.dns_name
    zone_id                = aws_lb.web.zone_id
    evaluate_target_health = true
  }
}
```

## AWS CLI (snippet)
```bash
aws route53 list-hosted-zones
```

## Python (boto3) (snippet)
```python
import boto3
r53 = boto3.client("route53")
zones = r53.list_hosted_zones()["HostedZones"]
print([z["Name"] for z in zones])
```
