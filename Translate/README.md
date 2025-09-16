# Amazon Translate

## Overview
- Neural machine translation at scale; real-time and batch; custom terminology.

## Key Capabilities
- Language pair coverage; parallel data; Active Custom Translation (ACT).

## Limits & Quotas (use **Service Quotas** for your account/Region)
- Character limits per request; throughput; terminology size.

## Best Practices (Engineering)
- Detect language first; cache frequent phrases; use terminology for brand/technical terms.

## Security Standards
- Encrypt text at rest in logs; minimize sensitive content; VPC endpoints.

## Resiliency / DR
- Retry throttles; batch long docs.

## Observability
- Track quality metrics; human-in-the-loop for critical content.

## Cost Optimization
- Batch for large texts; avoid repeated translations; reuse caches.

## Terraform (snippet)
```hcl
# N/A
```

## AWS CLI (snippet)
```bash
aws translate translate-text --source-language-code en --target-language-code es --text "Hello"
```

## Python (boto3/SDK) (snippet)
```python
import boto3
tr = boto3.client("translate")
print(tr.translate_text(Text="Hello", SourceLanguageCode="en", TargetLanguageCode="es")["TranslatedText"])
```
