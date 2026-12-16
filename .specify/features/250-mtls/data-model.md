# Data model: Service-to-service mTLS

There is no application data. The entities below are the Terraform
resources, Kubernetes and Istio objects, script inputs and AuthService
options this feature defines, with the rules the checks enforce. Field paths
use Terraform attribute or Kubernetes object notation.

## CasPool (`google_privateca_ca_pool.mesh`, `terraform/cas.tf`)

| Field                                                 | Rule                                                                                   |
| ----------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `name`                                                | `${var.cluster_name}-mesh`                                                             |
| `location`                                            | `var.region`                                                                           |
| `tier`                                                | `DEVOPS` (R-250-2)                                                                     |
| `publishing_options.publish_ca_cert` / `.publish_crl` | `false` / `false`                                                                      |
| `issuance_policy.maximum_lifetime`                    | `86400s` (24 h, R-250-2)                                                               |
| `issuance_policy.allowed_key_types`                   | RSA modulus ≥ 2048, or ECDSA P-256                                                     |
| `issuance_policy.baseline_values`                     | `is_ca = false`; `digital_signature`, `key_encipherment`; `server_auth`, `client_auth` |
| `issuance_policy.identity_constraints.cel_expression` | Every SAN is a `URI` starting `spiffe://cluster.local/ns/` or a `DNS` ending `.svc`    |

## RootCa (`google_privateca_certificate_authority.mesh_root`)

| Field                                                          | Rule                                                                   |
| -------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `pool`                                                         | `CasPool.name`                                                         |
| `certificate_authority_id`                                     | `${var.cluster_name}-mesh-root`                                        |
| `type`                                                         | `SELF_SIGNED`                                                          |
| `lifetime`                                                     | `315360000s` (10 years)                                                |
| `key_spec.algorithm`                                           | `EC_P256_SHA256`                                                       |
| `config.x509_config.ca_options`                                | `is_ca = true`, `max_issuer_path_length = 0`                           |
| `deletion_protection`                                          | `var.deletion_protection`; never changed without approval (spec Risks) |
| `skip_grace_period` / `ignore_active_certificates_on_deletion` | `false` / `false`                                                      |

**State transitions**: created (Terraform apply) → enabled, signing →
(approved rotation only) second root added to the bundle → old root
disabled → deleted after its grace period. Rotation is out of band
(R-250-8).

## CasIssuerIdentity (`cas.tf`)

| Field                                          | Rule                                                                                        |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `google_service_account.cas_issuer.account_id` | `${var.cluster_name}-cas-issuer`                                                            |
| `pool_member.role`                             | `roles/privateca.certificateRequester` on `CasPool` only (G-4)                              |
| `wi_member.role`                               | `roles/iam.workloadIdentityUser`                                                            |
| `wi_member.member`                             | `serviceAccount:${var.project_id}.svc.id.goog[cert-manager/cert-manager-google-cas-issuer]` |

## CasOutputs (`cas.tf`)

| Field                        | Rule                                                      |
| ---------------------------- | --------------------------------------------------------- |
| `cas_pool`                   | `CasPool.name`; becomes `MESH_CA_POOL`                    |
| `cas_root_ca`                | `RootCa.certificate_authority_id`; becomes `MESH_ROOT_CA` |
| `cas_issuer_service_account` | issuer GSA email; becomes `MESH_CAS_ISSUER_SA`            |

## MeshEnv (input of `install-mesh.sh` and `checks/mesh.sh`)

| Field                | Rule                                                                                       |
| -------------------- | ------------------------------------------------------------------------------------------ |
| `KUBE_CONTEXT`       | First and only argument; non-empty; passed as `--context` / `--kube-context` on every call |
| `MESH_PROJECT_ID`    | Required; project ID regex `^[a-z][a-z0-9-]{4,28}[a-z0-9]$`                                |
| `MESH_REGION`        | Required; non-empty                                                                        |
| `MESH_CA_POOL`       | Required; equals `CasOutputs.cas_pool`                                                     |
| `MESH_ROOT_CA`       | Required; the root the bundle must contain (R-250-8)                                       |
| `MESH_CAS_ISSUER_SA` | Required by `install-mesh.sh` only; an `@<project>.iam.gserviceaccount.com` email          |

No field has a default; a missing one exits `2` (G-3).

## MeshVersions (constants in `install-mesh.sh`)

| Field                  | Rule                                                                                 |
| ---------------------- | ------------------------------------------------------------------------------------ |
| `ISTIO_VERSION`        | `1.32.1` (R-250-1)                                                                   |
| `CERT_MANAGER_VERSION` | `v1.21.3`                                                                            |
| `ISTIO_CSR_VERSION`    | `v0.20.0`                                                                            |
| `CAS_ISSUER_VERSION`   | `v0.15.0`                                                                            |
| `*_DIGEST`             | One `sha256:<64 hex>` per component image, including `istio/proxyv2` (G-7, plan O-3) |

## IstiodConfig (Helm values set by `install-mesh.sh`)

| Field                  | Rule                                              |
| ---------------------- | ------------------------------------------------- |
| `env.ENABLE_CA_SERVER` | `"false"`: Istio's built-in CA disabled (R-250-1) |
| `global.caAddress`     | `cert-manager-istio-csr.cert-manager.svc:443`     |
| `cni.enabled`          | `true` (R-250-1)                                  |
| `global.platform`      | `gke` (istiod and `istio/cni`)                    |
| `global.proxy.image`   | `istio/proxyv2` by digest                         |

## IstioCsrConfig (Helm values)

| Field                                              | Rule                                                      |
| -------------------------------------------------- | --------------------------------------------------------- |
| `app.certmanager.issuer.name` / `.kind` / `.group` | `istio-ca` / `GoogleCASIssuer` / `cas-issuer.jetstack.io` |
| `app.server.maxCertificateDuration`                | `24h` (R-250-2)                                           |
| `app.tls.rootCAFile`                               | Mounted from `TrustBundle.secret`                         |

## GoogleCASIssuer (`mesh/cas-issuer.yaml`)

| Field                                              | Rule                                                                                                                 |
| -------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| `metadata.name` / `metadata.namespace`             | `istio-ca` / `istio-system`                                                                                          |
| `spec.project` / `spec.location` / `spec.caPoolId` | Literal `${PROJECT_ID}` / `${REGION}` / `${CA_POOL}` in Git; filled from `MeshEnv` at install; no other `${…}` token |
| credentials                                        | None; the controller uses Workload Identity                                                                          |
| `status.conditions[Ready]`                         | `True` (R-250-7 check `cas-issuer-ready`)                                                                            |

## IstioSystemQuota (`mesh/istio-system-quota.yaml`)

| Field                                  | Rule                                      |
| -------------------------------------- | ----------------------------------------- |
| `metadata.name` / `metadata.namespace` | `gcp-critical-pods` / `istio-system`      |
| `spec.scopeSelector`                   | `PriorityClass In [system-node-critical]` |
| `spec.hard.pods`                       | `"1000"`                                  |

## TrustBundle

| Field          | Rule                                                                                                                                           |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `secret`       | Secret `istio-root-ca`, namespace `cert-manager`, key `ca.pem`; public certificates only; created once, never overwritten by install (R-250-8) |
| `configMap`    | ConfigMap `istio-ca-root-cert`, key `root-cert.pem`, in `atlas` (published by istio-csr)                                                       |
| `containsRoot` | SHA-256 fingerprint of the `MESH_ROOT_CA` certificate appears in both (R-250-8)                                                                |

## MeshNamespaceLabel (server-side apply, field manager `atlas-mesh`)

| Field                                          | Rule                |
| ---------------------------------------------- | ------------------- |
| `Namespace.metadata.name`                      | `atlas`             |
| `Namespace.metadata.labels["istio-injection"]` | `enabled` (R-250-3) |

## PeerAuthentication (`mesh/mesh-policy.yaml`)

| Field                                  | Rule                                                  |
| -------------------------------------- | ----------------------------------------------------- |
| `metadata.name` / `metadata.namespace` | `default` / `atlas`                                   |
| `spec.mtls.mode`                       | `STRICT` (R-250-3); no `portLevelMtls`, no `selector` |

## AuthorizationPolicy `default-deny`

| Field                                  | Rule                                                                              |
| -------------------------------------- | --------------------------------------------------------------------------------- |
| `metadata.name` / `metadata.namespace` | `default-deny` / `atlas`                                                          |
| `spec`                                 | `{}`: no selector, no rules; denies every request without another ALLOW (R-250-3) |

## AuthorizationPolicy `gateway-to-auth`

| Field                                     | Rule                                                                                                                                                                                                                            |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `metadata.name` / `metadata.namespace`    | `gateway-to-auth` / `atlas`                                                                                                                                                                                                     |
| `spec.selector.matchLabels.app`           | `auth-service`                                                                                                                                                                                                                  |
| `spec.action`                             | `ALLOW`                                                                                                                                                                                                                         |
| `spec.rules`                              | Exactly one rule                                                                                                                                                                                                                |
| `spec.rules[0].from[0].source.principals` | Exactly `["cluster.local/ns/atlas/sa/atlas-gateway"]` (R-250-4)                                                                                                                                                                 |
| `spec.rules[0].to[0].operation.methods`   | `["POST"]`                                                                                                                                                                                                                      |
| `spec.rules[0].to[0].operation.ports`     | `["5001"]`                                                                                                                                                                                                                      |
| `spec.rules[0].to[0].operation.paths`     | Exactly these ten, no wildcard: `/atlas.auth.v1.AuthService/` + `Login`, `Logout`, `Refresh`, `ExchangeToken`, `ExchangeFlagsToken`, `MintMembershipToken`, `GetJwks`, `GetMe`, `ListMyMemberships`, `GetPermissions` (R-250-4) |

## Sidecar `auth-service`

| Field                              | Rule                                            |
| ---------------------------------- | ----------------------------------------------- |
| `spec.workloadSelector.labels.app` | `auth-service`                                  |
| `spec.ingress[0].port`             | `number: 5001`, `name: grpc`, `protocol: GRPC`  |
| `spec.ingress[0].defaultEndpoint`  | `127.0.0.1:5001` (app listens on loopback only) |

## Sidecar `api-gateway`

| Field                                  | Rule                                          |
| -------------------------------------- | --------------------------------------------- |
| `spec.workloadSelector.labels.app`     | `api-gateway`                                 |
| `spec.egress[0].port`                  | `number: 5001`, `name: auth`, `protocol: TCP` |
| `spec.egress[0].bind` / `.captureMode` | `127.0.0.1` / `NONE` (R-250-5)                |
| `spec.egress[0].hosts`                 | `["./auth-service.atlas.svc.cluster.local"]`  |

## WorkloadCertificate (observed in each sidecar)

| Field      | Rule                                                                                                                                    |
| ---------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| `uriSan`   | Exactly `spiffe://cluster.local/ns/<ns>/sa/<sa>`; for the gateway `spiffe://cluster.local/ns/atlas/sa/atlas-gateway` (R-250-2, R-250-7) |
| `lifetime` | `notAfter − notBefore` ≤ 86400 s (R-250-2)                                                                                              |
| `chain`    | Verifies against the `MESH_ROOT_CA` certificate alone                                                                                   |

## MeshCheck (`checks/mesh.sh` output)

| Field  | Rule                                                                              |
| ------ | --------------------------------------------------------------------------------- |
| `id`   | One of the twelve IDs in contracts/mesh-check-cli.md, in that order               |
| `line` | `PASS <id>` or `FAIL <id>: <reason>`; reasons name objects, never Secret contents |
| `exit` | `0` all pass; `1` first failure; `2` usage, environment or tool error             |

## ProbeObject (created and deleted by `checks/mesh.sh`)

| Field                                       | Rule                                                                                  |
| ------------------------------------------- | ------------------------------------------------------------------------------------- |
| `metadata.name`                             | `mesh-probe-<run>`, `plain-probe-<run>`, `atlas-probe-<run>`; `<run>` is 8 random hex |
| `metadata.labels["atlas.dev/verify-probe"]` | `"true"`                                                                              |
| `image`                                     | The api-gateway image digest currently deployed                                       |
| lifetime                                    | Deleted on exit; swept by later runs after 1 h                                        |

## AuthTransportOptions (AuthService configuration section `AuthTransport`)

| Field                       | Rule                                                                                                                                                                              |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Mode`                      | `Loopback` or `Mesh`; anything else refuses startup. Default `Loopback` in Development; required `Mesh` in Production (R-250-6)                                                   |
| `AllowedPeers`              | List of URIs matching `^spiffe://cluster\.local/ns/[a-z0-9-]+/sa/[a-z0-9-]+$`; at least one when `Mode=Mesh`; production value `spiffe://cluster.local/ns/atlas/sa/atlas-gateway` |
| environment                 | `Development` or `Production`; any other refuses startup                                                                                                                          |
| Production extras           | `DevSeed:Password` must be unset; every configured listener must be loopback (`127.0.0.1`, `[::1]`, `localhost`)                                                                  |
| per-call rule (`Mode=Mesh`) | Last element of `x-forwarded-client-cert` has `URI=` in `AllowedPeers`, else `PermissionDenied` before the handler; `/healthz` exempt                                             |

**State transitions** (plan O-4): Development/`Loopback` → Development/`Mesh`
(after `checks/mesh.sh` passes) → Production/`Mesh` (after `checks/mesh.sh`
passes again in Mesh mode). Rollback is redeploying the previous manifest
through the approval gate.
