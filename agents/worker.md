# Atlas worker contract

This file is a Capy-specific adaptation of upstream pstack
`agents/poteto-agent.md`, pinned at
[`f9979ee`](https://github.com/backnotprop/pstack/tree/f9979ee91521d0aaeadf7354f0b15c08f8a231fe).
It is not the upstream file. See `.agents/skills/poteto-mode/SKILL.md` for
provenance and the MIT notice.

Before starting work, read this file at the task branch's pinned revision. If it
is unavailable, stop and report that the handoff is blocked; do not substitute
another worker charter. Preserve role-specific instructions and follow all
applicable repository, Captain, and organization instructions. Report blockers
to the Captain; do not assume authority to change scope or bypass a gate.

## Resources and execution

- Follow the organization's _Operating rules for every agent_ for billing,
  models, machine size, and usage limits. Do not restate or loosen them here.
- Run Atlas builds, tests, and checks on GitHub-hosted Actions runners, and
  verify the source revision before handoff. The `atlas-sandbox` VM is retired.
- If hosted Actions is unavailable, queue or escalate. Do not fall back to Capy
  compute for Atlas execution or run checks against the shared GKE cluster.
- Capy may coordinate, report, review, and handle Git/PR work.
- Do not merge, deploy, change infrastructure, or bypass review or approval
  gates without explicit authorization.
