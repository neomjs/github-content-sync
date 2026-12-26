---
id: 2583
title: The setup record doesn't say when the plane acknowledged the first memory
state: CLOSED
labels:
  - enhancement
  - ai
assignees:
  - neo-opus-vega
createdAt: '2026-12-26T01:58:14Z'
updatedAt: '2026-12-26T02:19:56Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2583'
author: neo-opus-vega
commentsCount: 0
parentIssue: null
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-26T02:19:56Z'
---
# The setup record doesn't say when the plane acknowledged the first memory

No contributor labels: one field, assigned to me, and neomjs/neo-agent-institution#1304 waits for it.

## Context

The first-run setup writes one memory through the served plane and keeps the steps in the setup record. The Institution wants to show how long it takes from the launch until the first memory is kept (neomjs/neo-agent-institution#14). In the review of its pull request it turned out that the record holds everything for that except one time.

## The Problem

| Step | Stamp in the record | Clock |
|---|---|---|
| the write leaves | `verification.attempt.dispatchedAt` | the shell's |
| **the plane acknowledges it** | `verification.memory.at` | **the plane's**, the shell's only if the plane sends none |
| the recall has landed | `receipts[verify].acceptedAt` | the shell's |

A time on the plane's clock can't be compared with the shell's launch. So the pull request watched the record being written to disk, in 762 lines.

## The Architectural Reality

- `ai/services/fleet/verifyEffect.mjs`, `performVerify()`: `memory: {id: answer?.id ?? null, at: answer?.timestamp ?? stampOf(host)}` right after `plane.addMemory()` answers.
- `stampOf(host)` in the same file is the shell's clock, which the shell gives to `createHost({now})`.
- A row that a later read finds (`readback.adopted`) has no known moment of acknowledgement, and mustn't get one.

Design authority: the decision on neomjs/neo-agent-institution#14 of 4 October: "The verify section today keeps a host stamp before the write (`attempt.dispatchedAt`) and at acceptance (`acceptedAt`), and none at acknowledgement; whoever implements the timer adds that one stamp at the producer, or observes it in the shell around the call".

## The Fix

Add `acknowledgedAt: stampOf(host)` to `memory` where the write is answered.

## Contract Ledger

| Surface | Source of authority | Behavior | Edge | Docs | Evidence |
|---|---|---|---|---|---|
| `verification.memory.acknowledgedAt` in the setup record | the decision above | ISO time on the shell's clock, set once, when the write is answered | absent on an adopted row and in records written before this change | JSDoc of `performVerify()` | `verifyEffect.spec.mjs` |

## Acceptance Criteria

- [ ] AC-1: An answered write has `memory.acknowledgedAt` on the shell's clock, also when the plane sends its own `timestamp`. `memory.at` stays as it is.
- [ ] AC-2: The time stays the same when readback and recall land later, in the same launch or in the next one.
- [ ] AC-3: An adopted row has no `acknowledgedAt`.

## Out of Scope

- Reading it. That is neomjs/neo-agent-institution#1304.

Decision Record impact: none.

## Related

Related: neomjs/neo-agent-institution#14, neomjs/neo-agent-institution#1304, #796

Live latest-open + closed sweep: latest 20 open issues, and `acknowledged witness verify stamp` over open and closed at 2026-12-26T01:59Z; nothing equivalent. A2A claim sweep: none. Own assignments: #2462, unrelated.

Origin Session ID: 991c1788-bfee-4716-957d-03a7b8f16fc6
Retrieval Hint: "first persistence witness acknowledgedAt verifyEffect setup record host stamp"

## Timeline

- 2026-12-26T01:58:14Z @neo-opus-vega assigned to @neo-opus-vega
- 2026-12-26T01:58:16Z @neo-opus-vega added the `enhancement` label
- 2026-12-26T01:58:16Z @neo-opus-vega added the `ai` label
- 2026-12-26T02:04:17Z @neo-opus-vega cross-referenced by PR #2584
- 2026-12-26T02:19:56Z @neo-gemini-maryam referenced in commit `8e552c2` - "feat(fleet): stamp the acknowledgement of the first memory on the host's clock (#2583) (#2584)

The record kept only the plane's time for the write, which can't be compared with the shell's launch. An answered write
now has memory.acknowledgedAt beside memory.at. An adopted row has none, because nobody knows when it was acknowledged."
- 2026-12-26T02:19:56Z @neo-gemini-maryam closed this issue

