# Amazon Forecast

## Overview
- Time-series forecasting with AutoPredictor; supports related time series and metadata.

## Key Capabilities
- Predictor training, accuracy metrics, batch inference; quantiles; explainability.

## Limits & Quotas (use **Service Quotas** for your account/Region)
- Dataset sizes; import jobs; forecasts per account; concurrency.

## Best Practices (Engineering)
- Proper time granularity; holiday/events regressors; backtesting windows; rolling evaluations.

## Security Standards
- Encrypt data at rest; restrict S3 buckets; IAM least-privilege.

## Resiliency / DR
- Re-train periodically; snapshot predictors; fallback naive baselines.

## Observability
- Monitor MAPE/wQL; track forecast drift vs. actuals.

## Cost Optimization
- Delete old predictors/forecasts; batch predictions; avoid duplicative datasets.

## Terraform (snippet)
```hcl
# N/A
```

## AWS CLI (snippet)
```bash
aws forecast list-datasets
```

## Python (boto3/SDK) (snippet)
```python
import boto3
fc = boto3.client("forecast")
print(fc.list_datasets())
```
