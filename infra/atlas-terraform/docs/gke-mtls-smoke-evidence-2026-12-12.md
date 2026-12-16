# GKE/CAS mesh smoke evidence — 2026-12-12

## Scope and provenance

This report records the outcome-only evidence from the successful `GKE deploy`
workflow run [48967728834](https://github.com/prismatic-tuna/atlas-monorepo/actions/runs/48967728834)
and its [deploy job 150611391796](https://github.com/prismatic-tuna/atlas-monorepo/actions/runs/48967728834/job/150611391796).
The run used source revision
[`00833d27ac823e27df1e4721fe74294808c6d473`](https://github.com/prismatic-tuna/atlas-monorepo/tree/00833d27ac823e27df1e4721fe74294808c6d473).
Run start was 2026-12-12 11:17 UTC; the deploy job ran 11:22–11:31 UTC and
completed successfully. The run's deployment steps included applying the
approved plan, installing/upgrading the mesh, deploying workloads by digest,
and running `infra/gke/verify.sh` from that exact source revision. The
workflow summary, job steps and narrowly filtered `PASS` outcomes were checked.

## Architecture and boundary

```mermaid
flowchart LR
  subgraph G["Gateway workload"]
    GA["api-gateway app"] -->|"loopback plaintext: 127.0.0.1:5001"| GS["gateway sidecar"]
  end
  GS -->|"mesh mTLS; Gateway SPIFFE identity"| AS["Auth sidecar"]
  subgraph A["Auth workload"]
    AS -->|"loopback plaintext: 127.0.0.1:5001"| AA["auth-service app"]
  end
  subgraph I["Separate certificate issuance and mesh trust"]
    CM["cert-manager + istio-csr"] -->|"Google CAS issuer request"| CAS[("Google CAS pool atlas-mesh")]
    CAS -->|"issued workload certificate"| CM
    CM -. "certificate delivery / trust setup" .-> GS
    CM -. "certificate delivery / trust setup" .-> AS
  end
```

The app-to-local-sidecar hops are loopback plaintext; the inter-workload
sidecar-to-sidecar boundary is mesh mTLS. The issuance path is separate from
the application RPC path. No portal or public endpoint is in this scope.

## Evidence and gaps

| Check / gate                         | Observed outcome in run 48967728834                                                                                                                                                           | Gap / status                                                                                                                                                                                   |
| ------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Workflow and source                  | `GKE deploy` completed successfully at source `00833d27ac823e27df1e4721fe74294808c6d473`; plan and deploy jobs succeeded.                                                                     | Evidence is scoped to this run and revision.                                                                                                                                                   |
| CAS issuer and requests              | Issuer Ready; all observed mesh CertificateRequests referenced the CAS issuer.                                                                                                                | Does not prove all G1 leaf-property and identity requirements.                                                                                                                                 |
| Gateway identity                     | Ready gateway workload sidecar certificate carried the expected Gateway SPIFFE identity.                                                                                                      | No peer certificate, leaf metadata, or per-connection TLS witness was captured.                                                                                                                |
| Positive RPC                         | `GetJwks` from gateway to Auth succeeded over the mesh mTLS path.                                                                                                                             | Does not establish the full RPC allowlist, JWT behavior, or G3.                                                                                                                                |
| Selected policy / transport outcomes | Selected unlisted-RPC and wrong-workload-identity samples were denied by mesh policy; the outside-mesh plaintext sample was rejected. Missing-JWT `GetMe` was rejected by AuthService itself. | Bounded samples only; not a broad policy or application-auth suite.                                                                                                                            |
| G1–G10 acceptance                    | No full acceptance gates were run.                                                                                                                                                            | Every G1–G10 gate remains **UNRUN**; see the standing procedure. Renewal/adoption, connection aging, outage recovery, trust transition, and fixture/resource/cost evidence remain outstanding. |

## Positive-test flow and evidence

1. The workflow applied its approved plan, installed/upgraded the mesh, deployed
   workloads by digest, and invoked `infra/gke/verify.sh` from the cited source.
2. The verifier observed the CAS issuer Ready and mesh CertificateRequests
   referencing that issuer, then checked a Ready gateway sidecar certificate
   for its expected SPIFFE identity.
3. The gateway app called `GetJwks` through its loopback sidecar endpoint. The
   verifier reported success for gateway-to-Auth `GetJwks` over mTLS.
4. The verifier reported “All mesh checks passed.” This is smoke evidence for
   the checks and samples above, not completion of the standing acceptance
   procedure; all G1–G10 remain UNRUN.

## Observed successful checks

The Verify mesh script reported:

- The Google CAS issuer was Ready, and all mesh CertificateRequests used the
  CAS issuer.
- A Ready gateway workload's sidecar certificate carried the expected
  gateway SPIFFE identity.
- The gateway-to-auth `GetJwks` RPC succeeded over mTLS.
- The script's unlisted-RPC and wrong-workload-identity samples were denied by
  mesh policy; its plaintext-from-outside-the-mesh sample was rejected.
- `GetMe` without a JWT was rejected by the auth service itself. This is
  application-level auth evidence, not a mesh-policy rejection and not an
  end-to-end valid/invalid JWT suite.
- The script reached “All mesh checks passed.”

These paired positive and negative outcomes provide bounded evidence that,
for this deployed revision and the samples the script ran, CAS-backed mesh
issuance/readiness, the gateway workload identity, the allowed gateway→auth
`GetJwks` path, and selected policy and transport boundaries worked together.
They do not establish broader acceptance criteria or production readiness.

## Limits and pending evidence

The run did not capture per-connection TLS handshake or peer-certificate
evidence, certificate-chain/leaf metadata (including serial fingerprint,
validity, key properties or EKUs), or a separately joined RPC-to-connection
witness. It did not test renewal or post-renewal adoption; the renewal baseline
and observation remain pending. `GetMe` was exercised without a JWT and was
rejected; the report does not claim a valid-JWT success or a broad JWT policy
test. These are smoke checks, not full G1–G10 results: all gates in the
[standing acceptance procedure](gke-cas-mtls-acceptance.md) remain UNRUN.

The logs mention temporary cleanup after the job, but that alone is not an
inventory proving test-fixture removal, preservation of all standing
resources, or residual cost. No production traffic or production claim is
implied. The run and source links above provide provenance; this report
intentionally excludes raw logs, credentials, payloads, certificate bytes,
resource identifiers and personal identifiers.
