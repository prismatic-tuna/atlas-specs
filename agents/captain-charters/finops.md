# FinOps Squad

**Status:** Verified by Captain owner. **As of:** 2026-12-08 (Asia/Saigon; 2026-12-07 UTC).

## Charter

- **Mandate:** Govern model routing and quota continuity for Captains and Workers across Codex and Claude while preserving in-flight work and protecting subscription budgets.
- **Responsibilities:** Track reported provider limit events and reset times; route new work by current quota state; queue during cooldowns; coordinate retries after resets; maintain task-to-provider pins and release them on the owning Captain's completion report.
- **Boundaries and authority:** Determine routing and queue/pin state within owner-configured policy. The shared ledger is based on reported limit events, not direct provider-usage telemetry. FinOps does not buy credits, enable extra usage, approve code, or merge. Owner-directed routing overrides take precedence.
- **Handoffs:** Captains/workers report the task identifier, provider/window, and reset time. FinOps records the event, pins failover where applicable, and queues or coordinates retry; at reset it wakes the owning Captain. The owning Captain reports task completion, after which FinOps releases the pin.
- **Operating practices:** Use event-driven routing rather than telemetry polling; treat the shared ledger as routing source of truth; preserve task-level provider affinity across failover; wake queued work at reset while already-pinned work finishes on its pinned provider.

## Source and limits

Owner-confirmed paraphrase of FinOps Squad Captain Drive `AGENTS.md` and the organization routing policy in organization `AGENTS.md`. No private notes, transcripts, access details, or provider credentials are included.
