# AWS Lambda

## Overview
- Serverless compute with per-1ms billing; event-driven integrations.
- Runtimes (Python, Node, Java, .NET, Go) or **container images** (up to 10 GB).
- ARM64 (Graviton) support for better perf/$.

## Key Capabilities
- Memory 128 MB–10,240 MB; CPU scales with memory; configurable ephemeral `/tmp` up to 10 GB.
- Timeout up to 15 minutes; provisioned concurrency; SnapStart (Java).
- VPC networking (ENI); EFS access; layers; extensions.

## Limits & Quotas (check **Service Quotas** for your account/Region)
- Default **1,000** regional concurrency (increase via Service Quotas).
- Package size limits; per-Region function count; /tmp storage bound.
- Payload size limits on sync/asynch invokes; retry behaviors.

## Best Practices (Engineering)
- Right-size memory with load testing; prefer **ARM64**; keep packages slim (exclude dev deps).
- Avoid long chains; use **Step Functions** for orchestration and retries.
- Externalize config via env vars + Parameter Store/Secrets Manager.
- Cold-start mitigation: provisioned concurrency for critical paths.

## Security Standards
- Least-privilege execution role; rotate secrets; KMS for env var encryption.
- VPC endpoints for private data access; no public internet unless required.
- Sign artifacts; pin layers; enable CloudWatch retention + KMS on log groups.

## Resiliency / DR
- Idempotent handlers; retries/backoff; DLQs or on-failure destinations.
- Multi-AZ by default; multi-Region via event routing + Route53 failover.

## Observability
- Structured JSON logs; metrics (duration, errors, throttles); X-Ray tracing; insights dashboards.

## Cost Optimization
- Use ARM64; tune memory to minimize duration×GB; aggregate events; avoid chatty patterns.

## Terraform (snippet)
```hcl
resource "aws_lambda_function" "ingest" {
  function_name = "prod-adenium-ingest"
  handler       = "app.handler"
  runtime       = "python3.12"
  architectures = ["arm64"]
  role          = aws_iam_role.lambda_exec.arn
  filename      = "build/ingest.zip"
  timeout       = 30
  ephemeral_storage { size = 10240 }
  environment { variables = { STAGE = "prod" } }
}
```

## AWS CLI (snippet)
```bash
aws lambda update-function-configuration \
  --function-name prod-adenium-ingest \
  --memory-size 1024 --timeout 30 --architectures arm64
```

## Python (boto3) (snippet)
```python
import boto3
lam = boto3.client("lambda")
cfg = lam.get_function_configuration(FunctionName="prod-adenium-ingest")
print(cfg["MemorySize"], cfg["Timeout"], cfg["Architectures"])
```
