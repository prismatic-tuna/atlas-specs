# Unresolved interpretations at Gate 2

These identifiers track questions separately from verified behavior. They are excluded from the verified requirement denominator.

| ID and status | Question | Evidence and needed decision |
|---|---|---|
| GAP-01 · INFERRED · medium | Does the flag reader always share persistent tenant data with Auth in a supported environment? | The dependency graph shows overlapping contracts. Memory is process-local. Confirm provider topology. |
| GAP-02 · PARTIAL · high | Is self-service enrollment expected? | REQ-AUTH-001 exposes a registration RPC. No matching public route or admin screen was established. Identify the intended caller. |
| GAP-03 · CONFLICTING · high | What is the active CI policy? | README and .github/workflows/ci.yml differ in apparent scope. Hosted settings and recent runs would resolve enforcement. |
| GAP-04 · UNKNOWN · low | Which production writer and actor authority own audited edits? | REQ-FLAGS-002 and REQ-TENANT-003 follow different paths. Confirm where the opt-in writer runs and how CLI actions are recorded. |
| GAP-05 · UNKNOWN · low | What are the accepted bounds for delayed revocation and permission changes? | Q03 and Q04 identify constants and failure windows. Business tolerances require an owner decision. |
| GAP-06 · CONFLICTING · high | Which specification set carries accepted intent? | openspec/config.yaml describes target architecture. openspec/conversion-review.md leaves numbered specifications pending owner review. Preserve both until reconciliation. |
| GAP-07 · UNKNOWN · low | Is Ping still consumed? | Client and proto exist without a mapped host. Confirm consumers before classification as obsolete. |

Each feature record carries additional local questions. No future proposal or quality recommendation was promoted to verified behavior.

### Concrete mismatch for GAP-06

The verified production startup scenario in openspec/specs/authentication/spec.md:55–58 expects startup to proceed once the transport and other prerequisites pass. apps/auth-service/src/auth-service/Program.cs:9–12 unconditionally refuses non-Development startup. The same OpenSpec document names an apps/atlas-services layout at lines 11–13, while the analyzed host is under apps/auth-service and shared data projects are under packages/dotnet. These are material differences between target intent and the current checkout. No production-ready mode was inferred from successful OpenSpec validation.
