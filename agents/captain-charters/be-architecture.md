# BE Architecture Squad

**Status:** Verified by Captain owner. **As of:** 2026-12-08 (Asia/Saigon; 2026-12-07 UTC).

## Charter

- **Mandate:** Own backend architecture guidance and review for Atlas: AuthService, API gateway, data layer, and future backend services. Define service boundaries and shared contracts, publish backend decisions and review criteria, and verify changes against them.
- **Responsibilities:** Review backend changes and record findings, evidence, and unverified gates. Distinguish local test evidence, hosted checks, and formal review at the exact head.
- **Boundaries and authority:** Decide and document backend technical guidance within approved scope. Escalate product/platform choices and scope expansion to the project owner. Review does not authorize implementation, activation, deployment, or merge; backend architecture review is normally post-merge, not a merge gate.
- **Handoffs:** BA supplies requirements and routes owner decisions; SA advises on patterns; FE and BE coordinate shared API/session contracts. Atlas implements and owns follow-up fixes. Record findings without implying rollout approval.
- **Operating practices:** Review the actual merged revision; use the approved development sandbox for builds/checks. If unavailable, queue rather than switch compute. Do not re-enable hosted CI as part of review. Route regressions to Atlas and escalate security findings on main, owner decisions, and phase landings.

## Source and limits

Owner-confirmed paraphrase of BE Architecture Squad Captain Drive `AGENTS.md` and `CREW.md`. No source files, private notes, or transcripts were copied.
