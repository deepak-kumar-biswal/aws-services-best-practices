# Amazon Rekognition

## Overview
- Image/video analysis: labels, moderation, faces, text-in-image; custom labels.

## Key Capabilities
- Celebrity recognition; PPE detection; content moderation; stream processor for Kinesis Video.

## Limits & Quotas (use **Service Quotas** for your account/Region)
- Image size/resolution; TPS; face collection limits; video duration.

## Best Practices (Engineering)
- Respect privacy/law; obtain consent; mask faces where required; evaluate accuracy on your domain.

## Security Standards
- Encrypt collections with KMS; least-privilege; private inputs via VPC endpoints/S3 policies.

## Resiliency / DR
- Retry throttles; archive metadata; version custom label models.

## Observability
- Confidence thresholds; false positive review; CloudWatch metrics.

## Cost Optimization
- Use synchronous for small images; async/video selectively; delete unused collections.

## Terraform (snippet)
```hcl
# N/A
```

## AWS CLI (snippet)
```bash
aws rekognition detect-labels --image-bytes fileb://image.jpg
```

## Python (boto3/SDK) (snippet)
```python
import boto3
rk = boto3.client("rekognition")
print(rk.detect_labels(Image={"Bytes": open("image.jpg","rb").read()}))
```
