# Contract: `infra/gcp/terraform/cas.tf`

One file added to the existing Terraform root `infra/gcp/terraform/`. It uses
the root's pinned Terraform (`= 1.13.5`), provider (`hashicorp/google`
`6.50.0`), lockfile and GCS backend unchanged. It adds no input variables
and reads `var.project_id`, `var.region`, `var.cluster_name` and
`var.deletion_protection`.

## Resources

| Address                                                          | Purpose                                                                            | Data model                      |
| ---------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ------------------------------- |
| `google_project_service.privateca`                               | Enable `privateca.googleapis.com`, `disable_on_destroy = false`                    | —                               |
| `google_privateca_ca_pool.mesh`                                  | DevOps-tier pool, 24 h cap, mesh-only CEL constraint                               | `CasPool`                       |
| `google_privateca_certificate_authority.mesh_root`               | Self-signed EC P-256 root, deletion safeguards on                                  | `RootCa`                        |
| `google_service_account.cas_issuer`                              | Identity of the in-cluster issuer                                                  | `CasIssuerIdentity`             |
| `google_privateca_ca_pool_iam_member.cas_issuer_requester`       | `roles/privateca.certificateRequester` on the pool                                 | `CasIssuerIdentity.pool_member` |
| `google_service_account_iam_member.cas_issuer_workload_identity` | `roles/iam.workloadIdentityUser` for `cert-manager/cert-manager-google-cas-issuer` | `CasIssuerIdentity.wi_member`   |

The pool depends on the API resource; the Workload Identity member depends on
the cluster (the identity pool exists only once the cluster does).

## Outputs (none sensitive)

| Output                       | Value            | Consumer             |
| ---------------------------- | ---------------- | -------------------- |
| `cas_pool`                   | pool name        | `MESH_CA_POOL`       |
| `cas_root_ca`                | root CA ID       | `MESH_ROOT_CA`       |
| `cas_issuer_service_account` | issuer GSA email | `MESH_CAS_ISSUER_SA` |

## Rules

- Only `*_iam_member` IAM resources; no `_iam_policy`, `_iam_binding`, key or
  Google-managed identity (G-4). The root's existing additive-IAM check must
  pass with this file.
- `terraform validate` passes offline (`init -backend=false`) on hosted CI.
- Apply happens only through the approval-gated deploy; the deployer needs
  CAS admin rights granted by the bootstrap (plan O-2).
- Changing `deletion_protection`, `skip_grace_period` or
  `ignore_active_certificates_on_deletion` needs explicit owner approval.
