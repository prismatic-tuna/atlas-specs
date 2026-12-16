# Offline G1 workload certificate verifier

This is a certificate-property verifier for a future named disposable workload
under ATLAS-12, not a live collector deployment or a G1 pass. The standing
smoke check is unchanged. Do not run this against a live workload without a
separately approved window, target, execution location and evidence custodian.

## Certificate source and evidence

The existing `pilot-agent request GET certs` check uses Envoy's
[`/certs` metadata](https://www.envoyproxy.io/docs/envoy/latest/api-v3/admin/v3/certs.proto).
It can sample SAN and validity, but omits signed certificate bytes, public
keys and KU/EKU. It cannot verify signatures, a trust path or TLS purposes.

[Istio 1.32.1's SDS implementation](https://github.com/istio/istio/blob/1.32.1/security/pkg/nodeagent/sds/sdsservice.go)
supplies the workload certificate chain as inline bytes in the `default`
resource. The verifier uses [Envoy's server-side config projection](https://www.envoyproxy.io/docs/envoy/latest/operations/admin#operations-admin-interface-config-dump)
on the same local admin listener as `/certs`. The sole request selects the
active `default` resource, projecting only its name and
`secret.tls_certificate.certificate_chain.inline_bytes`. It uses no proxy,
redirect, alternate address or fallback. An unexpected projection, a
file-backed chain or an unavailable admin listener fails closed. Do not
expose the listener or broaden the query to get a result.

The verifier is designed to run in the selected Pod's network namespace
without sending the response outside it. Inputs are one independently
reviewed public root PEM and the exact expected workload SPIFFE URI from the
approved target inventory. It does not read the workload's key or trust the
root in the presented chain. It checks actual validity (currently valid,
at most 24 hours), one exact SPIFFE URI SAN, RSA of at least 2048 bits or
ECDSA P-256, and exactly digital signature/key encipherment KU and client/server
EKUs. It verifies the signed path to the approved root independently for TLS
client and server purposes. On success it emits only time, fingerprints,
key properties, verified usage and the expected-URI match; it does not emit
the URI, raw serial, certificate bytes, private keys or configuration.

The result does not establish which Pod UID, KSA, rollout or connection used
the sampled active SDS resource. It also does not establish effective peer
trust, private key possession, the CAS project/pool, or the
request-to-issuer-to-leaf join. The issuer fingerprint identifies the signing
certificate in the validated path, not a CAS issuance record. DevOps CAS
does not retain per-leaf issuance records. Target binding and the CAS join
remain `unknown`; the verifier does not substitute for those acceptance
checks or authorize fixture creation.

## Hosted verification

The existing credential-free **Terraform validate** workflow runs the check
on its GitHub-hosted `istio-charts` job. It creates throwaway certificates in
runner scratch, activates the leaf using file-backed SDS on the
digest-pinned Istio 1.32.1 proxy, and runs the verifier on loopback in a
container with no external network. Test signing keys stay in scratch and
are not available to that container; its synthetic TLS key is used by Envoy,
not by the verifier. No input bodies or keys are uploaded or logged.

The positive case compares the redacted output against independently derived
fingerprints, validity and the expected field inventory. Negative cases
exercise a mismatched SPIFFE URI, an unrelated same-subject root even when the
correct root is sent with the leaf, each single-purpose EKU, missing KU,
an out-of-profile key and excess lifetime.
