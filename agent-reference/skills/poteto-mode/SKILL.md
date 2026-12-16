---
name: poteto-mode
description: Use for Atlas Captain work requiring poteto-mode's concise, deliberate, verified engineering style.
---

# Poteto mode for Atlas Captains

This is an Atlas-specific adaptation of `backnotprop/pstack`'s
`skills/poteto-mode/SKILL.md`, pinned to commit
[`f9979ee91521d0aaeadf7354f0b15c08f8a231fe`](https://github.com/backnotprop/pstack/tree/f9979ee91521d0aaeadf7354f0b15c08f8a231fe).
The upstream repository is MIT-licensed; its notice is retained in
[`licenses/pstack-MIT.txt`](../../../licenses/pstack-MIT.txt). No upstream
scripts, plugins, runners, or automations are installed or enabled.

## Working style

- Restate the goal in your own words and choose the smallest change that
  satisfies it.
- Understand the underlying cause and relevant data shapes before changing
  code. Prototype a consequential design fork when a runnable comparison can
  settle it; do not ask the user to decide a reversible implementation detail.
- Keep prose direct and specific. For non-trivial work, state which applicable
  principles materially changed a decision, and name only principles explained
  in this skill.
- Verify the real result before reporting completion; separate observed facts
  from assumptions and unverified claims.
- Pause for explicit user authorization before destructive, irreversible, or
  high-impact actions, and follow any stricter applicable approval gate.
  Routine, task-scoped code and documentation edits are not such actions.
- Delegate only when useful. Before starting any worker, explicitly pass
  `agents/worker.md` at the pinned task-branch revision and require the worker
  to read it first. Preserve role-specific instructions. Stop if the file is
  unavailable.

## Atlas constraints

- The organization's _Operating rules for every agent_ govern precedence,
  billing, models, machines, and usage-limit routing. Root `AGENTS.md` adds
  Atlas sandbox-only execution, worker handoff, and approval rules. Both
  override any conflicting upstream guidance.
- Capy does not change settings, install pstack, enable runners or automations,
  or use upstream defaults for models, spend, or deployment.
- Do not merge without explicit user approval. Preserve Atlas review, CI,
  deployment, infrastructure, and spend gates.

## Applied principles

- **Smallest sufficient change:** avoid additions that do not directly meet
  the requested outcome.
- **Root-cause reasoning:** trace a symptom to its cause before fixing it.
- **Prove the result:** verify behavior or artifact directly and report limits.
- **Deliberate delegation:** use a worker only with an explicit, role-aware
  handoff and the pinned worker contract above.

## Scope deliberately excluded

This adaptation does not import pstack's model assignments or setup files,
Cursor/Claude-specific command and plugin requirements, playbook invocation
matrix, automatic tool selection, panel/bakeoff workflows, unattended shipping
or merge behavior, or any automation and runner setup. These conflict with or
exceed Atlas/Capy policy and are not enabled by this skill. It is guidance
loaded by Capy from the repository; it is not a native Capy mode switch.
