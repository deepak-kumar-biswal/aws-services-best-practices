# Amazon CloudWatch

## Overview
- Metrics, logs, alarms, dashboards, and events for AWS and applications.

## Key Capabilities
- Logs with KMS encryption; metric filters; Contributor Insights; Log classes (Standard/IA).
- Dashboards; Anomaly Detection; Synthetics canaries; X-Ray integration.

## Limits & Quotas (check **Service Quotas** for your account/Region)
- Metric/Log limits; retention policies; API rate limits; dashboards per account.

## Best Practices (Engineering)
- Set **log retention** explicitly; encrypt log groups with CMKs; structured JSON logs.
- Use alarms on SLOs; group dashboards per service; filter patterns for errors.
- Use log class IA for archival patterns where supported.

## Security Standards
- Restrict logs access; encrypt with CMKs; IAM conditions on log group ARNs.

## Resiliency / DR
- Multi-Region dashboards for global views; export logs to S3 for long-term archival.

## Observability
- Adopt **RED/USE** metrics; emit custom business KPIs; sample traces with X-Ray.

## Cost Optimization
- Reduce log verbosity; set retention; use log class IA for older data; aggregate metrics.

## Terraform (snippet)
```hcl
resource "aws_cloudwatch_log_group" "app" {
  name              = "/aws/adenium/app"
  retention_in_days = 120
  kms_key_id        = aws_kms_key.app.arn
}
```

## AWS CLI (snippet)
```bash
aws logs put-retention-policy --log-group-name /aws/adenium/app --retention-in-days 120
```

## Python (boto3) (snippet)
```python
import boto3
logs = boto3.client("logs")
logs.put_retention_policy(logGroupName="/aws/adenium/app", retentionInDays=120)
```
