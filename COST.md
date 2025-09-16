# Cost Management

**Foundations**
- Mandatory tags (`CostCenter`, `Environment`, `Owner`). Use Tag Editor enforcement.
- Budgets + alerts by OU/app. Compute Optimizer + rightsizing reports.

**Service tips**
- EC2: prefer **Graviton**, **Autoscaling**, **Savings Plans**; Spot for fault-tolerant.
- S3/Athena: partition + columnar formats; lifecycle to IA/Glacier.
- Lambda: right-size memory; use ARM64; avoid chatty patterns.
