# Amazon Personalize

## Overview
- Real-time personalization/recommendations using your interaction/catalog/user data.

## Key Capabilities
- Recipes (HRNN, SIMS, ranking); event trackers; campaign endpoints; filters.

## Limits & Quotas (use **Service Quotas** for your account/Region)
- Dataset import sizes; concurrent training; TPS for campaigns; filter count.

## Best Practices (Engineering)
- Clean historical data; define schema carefully; send real-time events; A/B test campaigns.

## Security Standards
- Encrypt datasets/models; limit access to S3 buckets; least-privilege roles.

## Resiliency / DR
- Blue/green campaigns; snapshot datasets; re-train on drift schedule.

## Observability
- Track CTR/engagement; offline metrics vs online A/B; latency and TPS.

## Cost Optimization
- Pick right recipe; scale campaign min/max TPS; stop unused solutions.

## Terraform (snippet)
```hcl
# N/A
```

## AWS CLI (snippet)
```bash
aws personalize list-datasets
```

## Python (boto3/SDK) (snippet)
```python
import boto3
pz = boto3.client("personalize")
print(pz.list_datasets())
```
