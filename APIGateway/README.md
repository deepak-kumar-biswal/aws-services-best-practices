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
