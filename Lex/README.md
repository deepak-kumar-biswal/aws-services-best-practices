# Amazon Lex

## Overview
- Conversational bots with intents/slots; multi-lingual; contact center integration.

## Key Capabilities
- Slot elicitation, confirmation prompts, Lambda fulfillment, DTMF; bot aliasing and stages.

## Limits & Quotas (use **Service Quotas** for your account/Region)
- Intents/slots per bot; request size; concurrency TPS.

## Best Practices (Engineering)
- Design small, well-defined intents; add disambiguation; integrate NLU confidence and fallbacks.
- Use Lambda for fulfillment with idempotency; version and alias releases.

## Security Standards
- IAM least-privilege; PII redaction; encrypt logs; VPC for private integrations.

## Resiliency / DR
- Retry policies at clients; failover message routing; canary new bot versions.

## Observability
- Utterance logs; intent hit/miss metrics; latency; customer satisfaction scoring.

## Cost Optimization
- Use streaming judiciously; cache context; close idle sessions.

## Terraform (snippet)
```hcl
# N/A
```

## AWS CLI (snippet)
```bash
aws lexv2-models list-bots
```

## Python (boto3/SDK) (snippet)
```python
import boto3
lex = boto3.client("lexv2-models")
print(lex.list_bots()["botSummaries"][:3])
```
