# Amazon Comprehend

## Overview
- NLP APIs for language detection, sentiment, key phrases, entities, PII redaction; custom classifiers/NER.

## Key Capabilities
- Batch and real-time; custom models; PII detection/redaction; targeted sentiment.

## Limits & Quotas (use **Service Quotas** for your account/Region)
- Throughput per endpoint; document size limits; job concurrency.

## Best Practices (Engineering)
- Pre-clean text; handle language detection first; cache results; evaluate on domain data.

## Security Standards
- Encrypt outputs with KMS; private VPC endpoints; least-privileged roles.

## Resiliency / DR
- Retry transient errors; batch large jobs; snapshot custom models.

## Observability
- Track confidence scores; error rates; latency; CloudWatch metrics.

## Cost Optimization
- Batch where possible; avoid reprocessing unchanged text; choose custom models only when needed.

## Terraform (snippet)
```hcl
# Example custom classifier is out-of-scope; use IAM + jobs
```

## AWS CLI (snippet)
```bash
aws comprehend detect-sentiment --language-code en --text "I love this product!"
```

## Python (boto3/SDK) (snippet)
```python
import boto3
comp = boto3.client("comprehend")
print(comp.detect_sentiment(Text="Great job!", LanguageCode="en"))
```
