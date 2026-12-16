# SPEC-NNN: Title

<!-- Standalone: one technical concern, readable and deliverable on its own.
Name files, paths, packages and interfaces; never cite another spec or its
requirement IDs, and never link pull requests, branches or existing code.
If a section starts describing a second technology or
contract, it belongs in another spec. -->

| Field    | Value                                                                 |
| -------- | --------------------------------------------------------------------- |
| Status   | Draft / Approved / Delivered / Superseded                             |
| Phase    | Cross-cutting / Monorepo / Services                                   |
| Assumes  | Concrete things that must already exist (paths, packages, interfaces) |
| Delivers | Paths this patch creates or changes                                   |

## Context

Why this patch exists and what the reader needs to know first. Two or three
paragraphs at most.

## Goals

- What this patch achieves, stated as outcomes.

## Out of scope

- What this patch deliberately does not do. Name each neighbouring concern
  it touches, without saying which spec covers it.

## Requirements

| ID      | Requirement    |
| ------- | -------------- |
| R-NNN-1 | The X MUST …   |
| R-NNN-2 | The Y SHOULD … |

## Design

Structure, interfaces, data shapes, sequence diagrams and the decisions
behind them. A spec has no open questions: make every choice here and record
it with its reason:

> **D-NNN-1** Decision. _Reason:_ why, and what was rejected.

## Acceptance criteria

| ID       | Check | How it runs                       |
| -------- | ----- | --------------------------------- |
| AC-NNN-1 | …     | `npm run …` in `<project folder>` |

## Risks

| Risk | Mitigation |
| ---- | ---------- |
