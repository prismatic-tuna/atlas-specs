# Test mesh control-plane certificate renewal

This change is for the standing internal acceptance mesh, not production. It
does not change workload mTLS, the 24h workload request cap, the CAS pool/root,
trust, admission, IAM, or deployment and deletion protections.

| Certificate                           | Previous configuration                    | New configuration                    | Modeled issues/day |
| ------------------------------------- | ----------------------------------------- | ------------------------------------ | -----------------: |
| istiod serving (`Certificate/istiod`) | 1h lifetime, renew 30m before expiry      | 12h lifetime, renew 4h before expiry |             48 → 3 |
| istio-csr gRPC serving                | 1h lifetime, renew at ~2/3 elapsed        | 12h lifetime, renew at ~2/3 elapsed  |             36 → 3 |
| Workload leaves                       | Four 24h leaves, rotating about every 12h | Unchanged                            |              8 → 8 |
| **Total**                             |                                           |                                      |        **92 → 14** |

The model assumes one steady istio-csr replica, a single istiod Certificate
shared by its replicas, four continuously running workload pods, and issued
validities matching the requests. It excludes startup, retry and rollout
bursts and verification probes. These are not measured rates, consumer
attribution, or billing.

The pinned [istio-csr chart](https://github.com/cert-manager/istio-csr/blob/v0.20.0/deploy/charts/istio-csr/values.yaml)
sets istiod's duration and renewal reserve separately from the gRPC serving
duration and workload cap. Its [gRPC TLS provider](https://github.com/cert-manager/istio-csr/blob/v0.20.0/pkg/tls/tls.go)
waits two-thirds of the time until actual certificate expiry. The 12h requests
fit the [checked-in CAS pool's 24h ceiling](../environments/gke/cas.tf);
the 1h chart defaults cite [NIST SP 800-204A SM-DR13](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-204A.pdf),
which recommends identity cert lifetimes as short as manageable, preferably
on the order of hours, not a fixed 1h limit.

**Security tradeoff:** a stolen control-plane private key and leaf can
remain usable until that leaf expires, for up to 12h instead of 1h. The
[DevOps tier](https://docs.cloud.google.com/certificate-authority-service/docs/tiers)
cannot revoke individual leaves. Rotation and rollback do not revoke an
already issued certificate. Before rollout, the owner and PKI/security
reviewers must confirm the risk is acceptable, the target remains test-only,
the root has sufficient remaining validity, and no effective policy imposes
a shorter limit. Do not proceed if any of these checks fail.

## Rollout and rollback

Only use the [owner-approved GKE rollout](sync-workflow.md#owner-reviewed-acceptance-deploy).
Merging runs a plan only. An approved `rollout` runs Helm `upgrade --install`
against the existing istio-csr release even with an empty Terraform plan.
The changed container args roll the istio-csr pod; the replacement requests
a serving leaf at startup before it can become Ready. cert-manager normally
reissues the istiod leaf on the duration change when the current request is
present, otherwise on its renewal check. The unchanged istiod Deployment
mounts `istiod-tls` and watches the certificate files, so this values change
does not require a deliberate istiod restart. `Certificate/istiod` can still
be Ready with the previous leaf during reissuance; verify the successor.

Plan for a short issuance spike and possible interruptions to new enrollment,
renewal, or control-plane connections if the new serving pod is unschedulable,
unready, or cannot obtain a leaf. Do not promise uninterrupted service: the
existing rollout also builds and redeploys app images, and changed pod
templates can recreate the single-replica Auth and Gateway Deployments and
discard their in-memory development state. Verify issuer and control-plane
readiness, wait for all four Atlas Deployments, and check the existing
`verify.sh` results (Gateway-to-Auth mTLS succeeds; unlisted RPC, wrong
identity, outside-mesh plaintext, and `GetMe` without a JWT remain denied).
Treat an unexpected failure or baseline change as a stop and escalate to the
owner.

For rollback, revert the values change through a reviewed PR and rerun the same
guarded `rollout` from `main` with fresh approval. That restores the 1h
requests and 30m istiod renewal reserve; expect another istio-csr pod rollout
and possible immediate istiod issuance. If the normal workflow cannot recover
the mesh, escalate to the incident owner under the
[emergency process](sync-workflow.md#emergency-changes). Do not delete or
replace the root, trust bundle, or serving Secrets to force renewal.

## Verify issuance after separate approval

1. Compare the same CA's aligned `privateca.googleapis.com/ca/cert/create_count`
   deltas in comparable pre- and post-rollout UTC windows (preferably 48h
   each, after rollout settles). Record sampling coverage, replicas, restarts,
   rollouts, and probes. Track `create_request_count` separately; it is not
   issuance. A drop on this CA is an aggregate result, not per-consumer
   attribution or a billing result.
2. Observe `Certificate/istiod` validity and `renewalTime` across successors
   and confirm the serving endpoint adopted the new leaf using only public
   validity metadata from an authorized check. For istio-csr, if already
   collected, observe the serving TLS request counter
   `cert_manager_istio_csr_tls_provider_certificate_requests_total` by pod
   and result across renewals; account for resets. Successful attempts alone
   do not prove the leaf's lifetime or wire adoption. Expect roughly 8h
   between steady renewals for both; record actual intervals and repeat the
   approved health checks after renewal.
3. If metadata, counters, or coverage are absent, report what is unknown
   rather than treating it as zero. Do not export certificates, keys, secrets,
   or raw logs, or enable new logging just for this comparison.
