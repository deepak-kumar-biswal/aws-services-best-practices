# AWS Step Functions

## Overview
- Serverless workflow orchestration (Standard for long-running, Express for high-throughput).
- Built-in retries, error handling, input/output filtering with JSONPath.

## Key Capabilities
- Service integrations (SDK Integrations, EventBridge, Batch, Glue, Lambda, ECS, SageMaker).
- Map state for parallelization; nested workflows; callback tokens for human/async steps.
- Execution history, visual workflow, dynamic parameters.

## Limits & Quotas (check **Service Quotas** for your account/Region)
- Payload size ~256 KiB per state; execution history limit ~25,000 events (Standard).
- State transition rate limits per account/Region; configurable retention.
- Express workflow duration/throughput limits differ from Standard.

## Best Practices (Engineering)
- Use **Map** with S3 inputs for large fan-out; page results to avoid history limit.
- Model retries with exponential backoff; catch and route to compensating actions.
- Prefer service integrations over Lambda shims; validate inputs early.

## Security Standards
- Least-privilege state machine role; KMS encrypt execution data where supported.
- Invoke downstream with specific roles; avoid wildcards in `iam:PassRole`.

## Resiliency / DR
- Idempotent tasks; use **redrives** for transient failures; DLQ via SNS/SQS for terminal errors.
- Cross-Region failover with decoupled events and replicated S3 state.

## Observability
- CloudWatch execution metrics; logs per execution; X-Ray for integrated services where supported.

## Cost Optimization
- Prefer **Express** for high-throughput, short-lived workflows; Standard for long-running/visual traceability.

## Terraform (snippet)
```hcl
resource "aws_sfn_state_machine" "etl" {
  name     = "prod-adenium-etl"
  role_arn = aws_iam_role.sfn_role.arn
  definition = file("state-machine.asl.json")
}
```

## AWS CLI (snippet)
```bash
aws stepfunctions start-execution --state-machine-arn arn:aws:states:REGION:ACCOUNT:stateMachine:prod-adenium-etl --input '{"job":"daily"}'
```

## Python (boto3) (snippet)
```python
import boto3, json
sfn = boto3.client("stepfunctions")
resp = sfn.start_execution(stateMachineArn="arn:aws:states:REGION:ACCOUNT:stateMachine:prod-adenium-etl", input=json.dumps({"job":"daily"}))
print(resp["executionArn"])
```
