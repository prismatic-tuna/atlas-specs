# Private service deployment

## Purpose

Deploy a reproducible gateway and Auth pair for private Development verification. This reconstructed scope excludes public ingress, integrated readers and production activation.

## Contract

### Rules 215

**Private service deployment** · [Acceptance](#requirement-215-private-service-deployment)

**Scope** — `infra/gcp/gke/` in the target application.

- **R-215-1** The `atlas` namespace MUST enforce Pod Security baseline before workload creation.
- **R-215-2** Use one dedicated service account per workload. Disable automatic token mounts on accounts and pod templates. Only explicitly scoped projected identities may be used.
- **R-215-3** Run non-root with RuntimeDefault seccomp, read-only root, no privilege escalation and ALL capabilities dropped. Declare CPU and memory requests and a memory limit.
- **R-215-4** Reserve `namespace.yaml` for the namespace and service accounts. Each other `<service>.yaml` MUST define exactly one Deployment and one ClusterIP Service, both named for the file and matched by `app: <service>`. Exclude Ingress, Gateway, NodePort and LoadBalancer from this private deployment.
- **R-215-5** Render the single `${IMAGE}` placeholder only with an image pinned by SHA-256 digest. Reject tags, including tag plus digest.
- **R-215-6** The deploy command MUST require the complete manifest service set exactly once as `<service>=<image>@sha256:<64 lowercase hex>` arguments following the context. Reject empty context, malformed, missing, duplicate or unknown entries before cluster contact.
- **R-215-7** Apply the namespace and security prerequisites before workloads. Stop on the first failure and bound each rollout wait to 180 seconds.
- **R-215-8** The Development pair MUST run one replica each with Recreate. This profile tolerates downtime and loss of process-local state.
- **R-215-9** Probe gateway local health via `/healthz` and readiness via `/readyz`. Missing readiness blocks deployment.
- **R-215-10** Use Development mode for the private fixture. Only an optional separately provisioned Secret may supply seed credentials.
- **R-215-11** Verification MUST check pinned client and server compatibility, available replicas, running digests including init containers, namespace policy, internal exposure and health via port-forward. Require gateway HTTP 200 with JSON status ok and Auth HTTP/2 status 200 over h2c for the private fixture.
- **R-215-12** Run executable verification extensions from `checks/*.sh` in C locale name order with the explicit context. Propagate failure.
- **R-215-13** Deployment tools MUST use strict shell error handling and an explicit nonempty context and MUST redact credentials, kubeconfigs and payloads.
- **R-215-14** The workflow MUST verify version and SHA-256 pins for kubectl and kubeconform, pin the Kubernetes schema source by commit and match the server minor release. Refuse missing or mismatched pins.

## Requirements

### Requirement: 215 Private service deployment

The deployment MUST validate the complete input before touching the cluster and verify the resulting workload state before reporting success.

Apply [the Private service deployment rules](#rules-215).

#### Scenario: AC-215-1 — Schema validation

- **WHEN** the hosted job validates every committed manifest against pinned Kubernetes schemas
- **THEN** each document passes strict validation without cluster access.

#### Scenario: AC-215-2 — Private deployment policy

- **WHEN** the job mutates a fixture to enable token automount, public exposure, extra replicas or privilege escalation
- **THEN** each mutation fails independently.

#### Scenario: AC-215-3 — Invalid deployment input

- **WHEN** a service is omitted, duplicated, unknown, tagged or malformed or the context is empty
- **THEN** the command fails before any call to the cluster client.

#### Scenario: AC-215-4 — Shell quality

- **WHEN** hosted lint runs against every deployment and check script
- **THEN** the pinned ShellCheck run reports no errors or warnings.

#### Scenario: AC-215-5 — Approved deployment

- **WHEN** the owner-approved workflow deploys the complete pinned pair
- **THEN** all rollout, identity, health, exposure and extension checks pass or the run fails.

#### Scenario: AC-215-6 — Repeated deployment

- **WHEN** the identical approved inputs are submitted twice
- **THEN** pod templates and running image digests are unchanged and no new rollout starts.
