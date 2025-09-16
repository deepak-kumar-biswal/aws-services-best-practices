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


## Service Architecture Patterns
- Event-driven (S3/SNS/SQS/EventBridge)
- API backend via API GW/ALB
- Async pipelines with DLQ/on-failure destinations


## Networking & VPC Guidance
- Keep Lambda **out of VPC** unless needed; if in VPC, ensure adequate ENI capacity and endpoint usage


## Monitoring & Observability (CW/X-Ray)
- Enable Lambda Insights; structured logs; alarms on errors/throttles/duration; trace with X-Ray


## Compliance & Governance Notes
- Encrypt env vars with KMS; secrets in Secrets Manager/SSM; artifact signing


## Disaster Recovery / Resiliency Patterns
- Idempotent handlers; retries/backoff; regional duplication for critical flows


## CI/CD Integration
- SAM/CDK/Terraform pipelines; canary + linear traffic shift; provisioned concurrency for cold-start sensitive


## Common Pitfalls / Anti-Patterns
- Chatty functions; oversized packages; blocking on external HTTP; no DLQ


## Reference Architectures & Diagrams
### ASCII: API → Lambda → VPC DB (Private)

Clients --HTTPS--> API GW --IAM/JWT--> Lambda (ARM64)
                                   \--> VPC ENI --> RDS (TLS)

- Draw.io: `diagrams/lambda-api-to-rds.drawio`


## Security Threat Model
- Overprivileged role → least-priv, permission boundaries
- Data leakage in logs → scrubbing & scoped logging
- SSRF via HTTP → egress controls/VPC


## Performance Tuning Tips
- Use **ARM64**; tune memory to leverage CPU; keep warm via provisioned concurrency; reuse SDK clients outside handler


## Infrastructure as Code (CloudFormation & CDK)
### CloudFormation
```yaml
Resources:
  Fn:
    Type: AWS::Lambda::Function
    Properties:
      Runtime: python3.12
      Architectures: [ arm64 ]
      MemorySize: 1024
      Timeout: 30
```

### CDK (TypeScript)
```ts
import { aws_lambda as lambda } from 'aws-cdk-lib';
new lambda.Function(this, 'Fn', { runtime: lambda.Runtime.PYTHON_3_12, architecture: lambda.Architecture.ARM_64, handler: 'app.handler', code: lambda.Code.fromAsset('build') });
```


## Cost Modeling Examples
- Right-size memory; batch events; avoid excessive invocations; compare Provisioned vs On-Demand for p95 latency SLOs
