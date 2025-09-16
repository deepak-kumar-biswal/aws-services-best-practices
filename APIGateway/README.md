# Amazon API Gateway

## Overview
- Managed API front door (REST/HTTP/WebSocket) with auth, throttling, caching, and WAF.
- Integrates with Lambda, VPC private integrations, and service proxies.

## Key Capabilities
- Custom domains + ACM; usage plans & API keys; JWT auth with Cognito/IdP.
- Stage variables; Canary deployments; request/response models & validation.

## Limits & Quotas (check **Service Quotas** for your account/Region)
- Payload size/timeouts; rate limits per stage; integration and route limits.

## Best Practices (Engineering)
- Use **HTTP API** for simpler/lower-latency needs; **REST API** for advanced features.
- Private integrations via VPC Link/PrivateLink; enable WAF for edge protections.
- Validate payloads; set appropriate timeouts; enable access logs + tracing.

## Security Standards
- JWT/Authorizers; mTLS if required; throttle & quota to protect backends.
- Custom domains with ACM; enforce TLS1.2+; per-route auth and RBAC.

## Resiliency / DR
- Multi-AZ/regional; backends behind ALB/NLB; circuit breaking via retries/timeouts at clients.

## Observability
- Access logs with JSON; execution logs; metrics per stage; X-Ray tracing.

## Cost Optimization
- HTTP API cheaper than REST; enable caching for read-heavy; reduce payload size.

## Terraform (snippet)
```hcl
resource "aws_apigatewayv2_api" "http" {
  name          = "adenium-http"
  protocol_type = "HTTP"
}
```

## AWS CLI (snippet)
```bash
aws apigatewayv2 get-apis
```

## Python (boto3) (snippet)
```python
import boto3
api = boto3.client("apigatewayv2")
print(api.get_apis()["Items"])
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
