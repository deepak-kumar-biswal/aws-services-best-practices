# Governance (Organizations + SCP)

**Structure**
- Root → OUs: `prod`, `nonprod`, `shared-services`, `logging`, `security`, `sandbox`.
- Central accounts: `audit-logging`, `security-tooling`, `network`, `shared-kms`.

**Guardrails (SCP)**
- Deny actions outside allowed Regions.
- Deny disabling CloudTrail/Config/GuardDuty.
- Deny creating IAM users and access keys (prefer SSO/roles).
- Allow-list service set per OU; explicit denies for prohibited services.
