# Framework readiness at Gate 1

The checkout already has three overlapping descriptions of intent. Preserve their provenance during comparison.

| Evidence | Interpretation |
|---|---|
| `specs/README.md`, `specs/000-template.md`, 55 other numbered documents | Draft design with explicit assumptions, acceptance criteria and an index that owns build order. |
| `.specify/integration.json`, `.specify/features/`, `.specify/memory/constitution.md` | Spec Kit integration metadata 1.5.1.dev0, constitution 1.2.0, 56 feature specs. Feature 215 (GKE service deployment) has no same-number counterpart in specs/. Completion markers do not prove implementation. |
| `openspec/config.yaml`, `openspec/specs/` | Existing spec-driven project with 23 capability specs. Its configuration calls them target architecture and points to the constitution. Keep observed behavior separate. |
| `openspec/changes/refine-atlas-domains/`, `openspec/conversion-review.md` | Pending proposal, design, tasks and 23 delta specs. Conversion review cites da00fdc, retains numbered specs pending owner review and disclaims implementation coverage. Do not count deltas twice or reinitialize this project. |
