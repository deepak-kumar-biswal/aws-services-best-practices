# Amazon Kendra

## Overview
- Enterprise semantic search over unstructured content with connectors and FAQs.
- Supports incremental sync, facets, access control filtering.

## Key Capabilities
- Document enrichment, custom synonyms, relevance tuning, query suggestions.
- Connectors for S3, SharePoint, Confluence, Salesforce, etc.

## Limits & Quotas (use **Service Quotas** for your account/Region)
- Index size/document count; query TPS; data source/concurrent sync limits (varies by edition).

## Best Practices (Engineering)
- Normalize formats (PDF/HTML/Markdown); enrich metadata; map ACLs; tune relevance with click logs.
- Secure connectors via VPC endpoints; schedule syncs off-peak.

## Security Standards
- Encrypt index and data source with KMS; least-privileged roles; PII redaction as needed.

## Resiliency / DR
- Multi-AZ managed; export index settings; backup critical FAQs.

## Observability
- Query logs; click-through analytics; feedback loops; CloudWatch metrics.

## Cost Optimization
- Choose edition by document/query needs; optimize sync frequency; filter noisy sources.

## Terraform (snippet)
```hcl
# Placeholder for Kendra index
resource "aws_kendra_index" "main" {
  name        = "prod-knowledge"
  role_arn    = aws_iam_role.kendra.arn
  edition     = "DEVELOPER_EDITION"
}
```

## AWS CLI (snippet)
```bash
aws kendra list-indices
```

## Python (boto3/SDK) (snippet)
```python
import boto3
kd = boto3.client("kendra")
print(kd.list_indices())
```
