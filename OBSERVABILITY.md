# Observability (CloudWatch, X-Ray, Alarms)

**Standards**
- CloudWatch Logs: explicit retention (e.g., 90d nonprod, 400d prod). Encrypt log groups with CMKs.
- Metrics: define SLOs → alarms (ErrorRate, Latency, Saturation, Availability).
- Tracing: X-Ray on APIs/Lambda; propagate trace headers; sample rates per env.
- Dashboards per service; use synthetic canaries for critical user flows.
