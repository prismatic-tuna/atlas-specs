# Owner-operated synthetic GetMe evidence

This is an opt-in for one positive control in the standing
[GKE/CAS acceptance procedure](gke-cas-mtls-acceptance.md). It does not run the
control, make a production-readiness claim, or authorize a merge or deployment.

## What changes

The normal `GKE deploy` rollout installs a named Envoy file log provider but
does not attach it or make it a default. A separate, explicit
`enable-getme-evidence` dispatch creates one namespaced `Telemetry` attachment.
It selects `app: auth-service` in `atlas`, in `SERVER` mode only. The Auth
sidecar receives gRPC on port 5001 and forwards to Auth on loopback; the logging
site is the inbound Envoy HTTP connection manager, not the app or the Gateway
outbound proxy. The filter only matches the exact POST RPC path, a downstream
mTLS connection with a validated peer, and the expected Gateway and Auth
SPIFFE URI SANs. The template has a request-start cutoff ten minutes after the
enable step begins; a request already started before that cutoff can still
emit at completion. An existing attachment cannot be renewed by another
enable dispatch: create fails until the owner disables it.

Envoy writes only UTC start time, a literal `/atlas.auth.v1.AuthService/GetMe`
RPC label, numeric gRPC status, downstream peer and local URI SANs, and
negotiated TLS version. No raw request path, query, headers, request/user IDs,
addresses, tokens, payloads, or certificate bytes are in the custom format.
Platform log envelopes and other log streams are not evidence and must not be
exported. No application auth, security policy, credential, trust or logging
backend changes are part of this proposal.

## Review and operate

1. Take the ordinary reviewed rollout first to install the inert provider.
   Both evidence operations use the same `main` dispatch, plan review,
   `apply: true`, and owner approval at `gke-production`. They require a
   fresh, matching, no-change Terraform plan and neither builds nor redeploys
   the workloads. Do not bypass a blocked plan or approval.
2. Before enabling, approve the synthetic account and fixture, any normal
   session touch and token refresh/exchange, the operator, the ten-minute
   maximum window, the evidence custodian, and cost. Reserve an owner who can
   approve disable promptly. Do not enable in shared or non-synthetic traffic:
   the logger cannot distinguish one synthetic request from a concurrent
   matching `GetMe`. Confirm both live sidecars, running revisions, workload
   labels/service accounts, single expected leaf URI SAN per sidecar, effective
   STRICT policy, and no conflicting Telemetry or broad logging. Check existing
   log access and retention first. Retain only the six allowlisted fields in
   restricted evidence for at most 24 hours; if the stdout log backend keeps
   the source longer, the owner must explicitly approve its actual retention
   before enabling. Do not change logging settings to run this test.
3. Dispatch `enable-getme-evidence`. Confirm the Auth sidecar has accepted the
   expected inbound config and that the Gateway does not have the custom
   logger. Before the recorded cutoff, use the normal authenticated portal
   flow for exactly one `GET /api/me` with the approved synthetic session. Do
   not use `verify.sh`, replay credentials, or export browser traffic for
   evidence. Record the UTC call window and edge success. Require one matching
   Auth `istio-proxy` entry with RPC `/atlas.auth.v1.AuthService/GetMe`, peer
   `spiffe://cluster.local/ns/atlas/sa/atlas-gateway`, local
   `spiffe://cluster.local/ns/atlas/sa/atlas-auth`, a negotiated TLS version, and
   gRPC status 0. The filter's validated downstream client cert plus the
   negotiated TLS version establish mTLS for that RPC; the log alone does not
   correlate it to one edge request if there was competing traffic. Missing,
   duplicate, or ambiguous evidence is inconclusive; do not retry without a
   separate owner decision.
4. Stop test traffic and dispatch `disable-getme-evidence`, even when no
   matching evidence was found. Confirm attachment deletion and convergence
   (no custom logger in the Auth inbound config); do not send another probe.
   If disable is blocked, stop and escalate to the owner. The cutoff limits
   new matches but is not attachment removal. Leave the inert provider in
   place or remove it in a separately reviewed rollout **after** verifying
   attachment deletion. Expire the retained evidence on schedule.

## Offline validation

Hosted `Terraform validate / istio-charts` renders the pinned official base
and istiod charts, validates the enabled attachment against the chart's
Telemetry v1 CRD schema, and checks the default path, namespace, selector,
traffic direction, identity mapping, cutoff, matched delete and exact emitted
field allowlist. `Terraform validate / validate` checks workflow and offline
infrastructure configuration. Neither job reaches GKE or proves live
configuration convergence or RPC behavior.

Pinned references: [Istio 1.32.1 inbound listener](https://github.com/istio/istio/blob/1.32.1/pilot/pkg/networking/core/listener_inbound.go),
[mode and provider resolution](https://github.com/istio/istio/blob/1.32.1/pilot/pkg/model/telemetry.go),
[filter installation](https://github.com/istio/istio/blob/1.32.1/pilot/pkg/networking/core/accesslog.go),
[Envoy 1.40 CEL attributes](https://www.envoyproxy.io/docs/envoy/v1.40.0/intro/arch_overview/advanced/attributes),
and [Envoy 1.40 format operators](https://www.envoyproxy.io/docs/envoy/v1.40.0/configuration/advanced/substitution_formatter).
