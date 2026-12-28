sc28_encryption.rego enforces SC-28 (every google_storage_bucket must carry a CMEK encryption block). ac3_no_public.rego enforces AC-3 (buckets must set uniform_bucket_level_access = true and public_access_prevention = "enforced"; ingress firewalls must not expose ports 22 or 3389 to 0.0.0.0/0). cm6_required_tags.rego enforces CM-6 (every labelable resource carries project, environment, managed_by, compliance_scope). Each policy is exercised by a test file under policies/tests/; opa test policies/ must report 8/8.

# policies

One control ID, one implementation per cloud. Same control, same framework, different resource types.

| File | Control | Cloud | Namespace |
|---|---|---|---|
| sc28_encryption.rego | SC-28 | GCP (GCS CMEK) | compliance.sc28 |
| ac3_no_public.rego | AC-3 | GCP (firewall) | compliance.ac3 |
| cm6_required_tags.rego | CM-6 | GCP (labels) | compliance.cm6 |
| sc28_encryption_aws.rego | SC-28 | AWS (S3 SSE) | compliance.sc28_aws |
| ac3_no_public_aws.rego | AC-3 | AWS (S3 public access block) | compliance.ac3_aws |
| cm6_required_tags_aws.rego | CM-6 | AWS (required tags) | compliance.cm6_aws |

Tests: `opa test -v policies/` (3.3 fixtures). AWS plan: `bash scripts/policy-gate.sh --workspace terraform/primitives/compliant-s3`.

