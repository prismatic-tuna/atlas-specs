# Check-only app pair prerequisites (ATLAS-12)

This operation does not enable installation or the run-only test. Leave
`ATLAS_APP_PAIR_APPROVED_SHA` and `ATLAS_RUN_ONLY_APPROVED_SHA` unset.

1. After exact-head review, green hosted PR CI and explicit merge permission,
   leave the check disabled until the owner separately authorizes a live check.
   In Actions repository variables, set only `ATLAS_APP_PAIR_CHECK_APPROVED_SHA`
   to the full reviewed `main` SHA. Confirm `GCP_PROJECT_ID` and the existing
   `gke-production` `ATLAS_APP_PAIR_API_TARGET` secret bind the exact
   `asia-southeast1-a/atlas` external IPv4 HTTPS API and CA SHA-256. Do not print
   the pin, widen network access, or use another runner or endpoint.
2. In **GKE deploy**, dispatch `main` with
   `operation=check-database-free-app-pair`, `apply=false` and the reviewed
   fresh `fixture_namespace` (for the first window: `fx-g3-a147a4860c`). The
   credential-free plan shows the namespace and manifest hash. Confirm the
   operation says **Check only**, the SHA, and the scope before the configured
   reviewer explicitly approves `gke-production`. A rerun is not eligible.
3. Read only the redacted check summary; clear the check approval SHA when
   the authorized check is over. Missing, denied, occupied or unknown results
   (other than the required missing namespace) are not authorization to retry
   by widening access. A future install or test requires its own authorization.

The protected job tests the pinned endpoint from a standard GitHub-hosted
runner with the existing deployer. It checks namespace absence, effective
create access for each planned kind (including the seed Secret **kind**, not
Secret contents), rollout and Pod read access, and namespace-scoped port-forward
authorization (`create` and `get`). It POSTs only non-persistent
`SelfSubjectAccessReview` requests. The future Auth Pod name is not yet known;
RBAC does not constrain the remote port, and this does not open a tunnel.

The check observes Istio API discovery, injector configuration and ready
DNS/Istiod/istio-csr EndpointSlices, not actual injection or endpoint traffic.
It looks for Ready, schedulable, untainted-for-scheduling Linux/amd64 node slots
using gross allocatable resources (two Pods, each 100m CPU/256Mi for the app
plus the 100m/128Mi default proxy estimate). It does not measure actual
scheduler headroom, existing Pod requests, quota, admission, injected resources
or node image pulls. A passing check is a point-in-time prerequisite receipt,
not a successful install or runtime test.
