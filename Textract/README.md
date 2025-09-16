# Amazon Textract

## Overview
- OCR and document intelligence for forms, tables, invoices/receipts (specialized).

## Key Capabilities
- Synchronous (Detect/Analyze) and async (StartDocumentAnalysis) APIs; human review (A2I).

## Limits & Quotas (use **Service Quotas** for your account/Region)
- Page/document size; concurrency; job limits.

## Best Practices (Engineering)
- Choose specialized APIs for invoices/receipts/ID; provide high-res scans; pre-clean images.

## Security Standards
- Encrypt input/output; VPC endpoints; redact PII downstream.

## Resiliency / DR
- Batch large docs; checkpoint async jobs; archive JSON results.

## Observability
- Measure accuracy per field; track confidence; human review workflow metrics.

## Cost Optimization
- Prefer async for large batches; specialized APIs can reduce post-processing costs.

## Terraform (snippet)
```hcl
# N/A
```

## AWS CLI (snippet)
```bash
aws textract analyze-document --document '{"S3Object":{"Bucket":"b","Name":"doc.png"}}' --feature-types TABLES FORMS
```

## Python (boto3/SDK) (snippet)
```python
import boto3
tx = boto3.client("textract")
# Placeholder for actual call using S3 input
```
