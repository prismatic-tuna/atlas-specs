# Atlas current-state specifications

Gate 3 accepted baseline for commit a5450f3765ec9b7ad77e46a852a12a47a42aa769. Each requirement records observed behavior under its stated conditions. The source links use repository paths and line numbers at this snapshot. Evidence and scenario checks are static.

| Capability | Records |
|---|---:|
| [Account sessions and devices](specs/account-sessions/spec.md) | 8 |
| [Tenant access](specs/tenant-access/spec.md) | 2 |
| [Tenant operations and presentation](specs/tenant-operations/spec.md) | 4 |
| [Feature delivery](specs/feature-delivery/spec.md) | 2 |
| [Vue interactions](specs/vue-interactions/spec.md) | 6 |
| [Documentation navigation](specs/documentation-navigation/spec.md) | 1 |
| [Request handling and gateway health](specs/request-handling/spec.md) | 4 |

Use the [crosswalk](../../analysis/openspec-reconciliation.md) to compare target intent. The [traceability matrix](../validation/traceability-matrix.md) links feature, rule and test evidence. [Unresolved questions](../validation/open-questions.md) remain outside this baseline.

From the repository root, run the following with OpenSpec 2.4.1 on PATH. The installed executable on this machine is /workspace/atlas-tools/node_modules/.bin/openspec.

```sh
(cd docs/as-is && openspec validate --all --strict --no-interactive)
openspec validate --all --strict --no-interactive
```

The first command checks this current-state project. The second checks the separate root target project.
