# Framework readiness at Gate 1

The checkout already has three overlapping descriptions of intent. Preserve their provenance during comparison.

| Evidence | Interpretation |
|---|---|
| `specs/README.md`, `specs/000-template.md`, 55 other numbered documents | Draft design with explicit assumptions, acceptance criteria and an index that owns build order. |
| `.specify/integration.json`, `.specify/features/`, `.specify/memory/constitution.md` | Spec Kit integration metadata 1.5.1.dev0 for Claude and Codex, constitution 1.2.0, 56 feature specs. Feature 215 (GKE service deployment) has no same-number counterpart in specs/. Completion markers do not prove implementation. |
| `openspec/config.yaml`, `openspec/specs/` | Existing spec-driven project with 23 capability specs. Its configuration calls them target architecture and points to the constitution. Keep observed behavior separate. |
| `openspec/changes/refine-atlas-domains/`, `openspec/conversion-review.md` | Pending proposal, design, tasks and 23 delta specs. Conversion review cites da00fdc, retains numbered specs pending owner review and disclaims implementation coverage. Do not count deltas twice or reinitialize this project. |

## Tool and agent discovery

PATH lookup, workspace binaries, manifests, tracked paths and available skills exposed no BMAD installation, project context workflow, analyst, architect or deep reconnaissance agents. The OpenSpec project is present but no runnable CLI or pinned CLI version was found. Global npm listing could not inspect the absent user prefix. Neither framework version can be established from the schema name. No framework command or validation was run. This pass used Git, static inspection and parallel evidence collection.

The ten repository skills in `.agents/skills/` cover poteto-mode and Spec Kit analyze, checklist, clarify, constitution, converge, implement, plan, specify and tasks. These are separate from BMAD. Root AGENTS.md and agents/ describe hosted execution and worker roles. Nested guides cover atlas-vue, pure-utils and Terraform. Check their scope before future execution.

## Installation decision

Approval required before installing. [BMAD official installer](https://github.com/bmad-code-org/BMAD-METHOD) uses `npx bmad-method install` from the intended project directory. Select the Method module and Codex integration, then inventory the installed version and available workflows. [OpenSpec official setup](https://github.com/Fission-AI/OpenSpec) uses `npm install -g @fission-ai/openspec@latest` then `openspec --version`. Use an isolated prefix for the CLI. Skip project initialization in Atlas. Inspect installed help before selecting validation options. Neither installation is required to read the inventory.

## Gate 1 approval and Gate 2 execution

The installation decision above is historical. After approval, npm installed BMAD Method 7.2.1 and OpenSpec CLI 2.4.1 under /workspace/atlas-tools. The Method installer targeted /workspace/atlas-tools/context with the Codex integration. Its skills include bmad-project-context, bmad-deep-recon, bmad-agent-analyst, bmad-agent-pm, bmad-agent-architect and bmad-review. No framework initialization ran inside Atlas.

Applied the instruction inventory and source verification portions of project context, codebase-mode research questions and the installed recon_kit.py ledger, business and architecture perspectives, and independent verification-gap review. The user-defined output schema and gates govern these artifacts. No AGENTS.md adoption, interactive ticket generation or automated certification is implied. See [research ledger](recon/claims.md).

From the Atlas root, the isolated binary at /workspace/atlas-tools/node_modules/.bin/openspec ran validate --all --strict --no-interactive with telemetry disabled. All 24 existing items passed. The isolated tools are local to this machine. The cloud setup draft still describes the original Vue workflow.
