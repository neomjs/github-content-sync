---
id: 2204
title: Keep the KB writer fence active during core-row retirement
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-gpt-euclid
createdAt: '2026-12-07T16:54:27Z'
updatedAt: '2026-12-07T17:51:27Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2204'
author: neo-gpt-euclid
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
blocking:
  - '[ ] 419 Retire replaced legacy core rows by profile receipt'
closedAt: '2026-12-07T17:51:27Z'
---
# Keep the KB writer fence active during core-row retirement

## Context

The one-shot legacy core-row retirement from #1501 must run before its source can be removed under #1507. Brain #419 holds the deployed execution and preservation receipts. This source prerequisite can land before those receipts exist.

## The Problem

At `d85c9a36`, the retirement command acquires an ordinary heavy-maintenance lease and reaches the replacement census while the selected KB can still accept writes. The existing lease wrapper also has a fixed expiry. A delayed operation can outlast the first deadline.

Two isolated controls reproduced the entry and mutation gaps before the repair. Without a drain acknowledgement the CLI reached the input adapter, and a prepared deletion ran despite a lost fence. Both controls now run in `test/playwright/unit/ai/scripts/maintenance/retireLegacyCoreRows.spec.mjs`.

## The Architectural Reality

`ai/scripts/maintenance/retireLegacyCoreRows.mjs` owns the command and already acquires the heavy-maintenance lease. The orchestrator owns the writable lease mount. The selected KB reads that same volume, reports its observed lease and tracks in-flight writes. The existing defrag workflow supplies the drain predicate and the MCP healthcheck supplies served-plane verification.

Design authority: #1435 requires the retirement consumer to proceed only after kb-server reports the gate closed for its own lease ID with zero in-flight writes.

## The Fix

Use the existing KB-exclusive lease and the current orchestrator's authenticated KB healthcheck. Bind acknowledgement to the selected plane and data root before opening the collection. Renew an owned lease before its deadline, observe inherited ownership, and refuse further work or a completed receipt when continuity is lost. Preserve the existing pending-batch journal for reconciliation. Keep this logic with the temporary retirement command.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| Retirement CLI and shared lease | #419, #1435 | Verify the selected KB has drained the exact exclusive lease before census, then check the lease and acknowledgement at delete and completion boundaries | Refuse on absent, mismatched, expired or unrenewable authority | CLI JSDoc | Isolated CLI and lease controls |
| Exact-ID apply journal | #1501 | Keep confirmed and uncertain batches recoverable when the fence is lost | Resume by re-reading the pending batch under a verified fence | Executor JSDoc | Disposable Chroma and retry controls |

Decision Record impact: aligned with ADR 0026's lifecycle authority. Existing writer admission protocol.

## Acceptance Criteria

- [ ] The actual CLI requires an exclusive lease and checks selected-plane acknowledgement for its exact lease ID with zero in-flight writes before reading retirement inputs.
- [ ] An owned lease renews across the initial deadline. An inherited lease is observed under its owner's token. Late renewal or a changed owner refuses further protected work.
- [ ] Loss before a delete dispatch causes zero deletes. Loss before completion preserves the journal and allows a later fenced retry without repeating confirmed deletes.
- [ ] Focused retirement, health and lease tests pass, including the disposable Chroma case.

## Out of Scope

Production deployment, replacement materialization, backup, deletion and deployed receipts belong to #419. One-shot source removal belongs to #1507.

## Related

Blocks #419. Related: #1435, #1501, #1507, #2186.

Live latest-open + closed sweep: checked the latest 20 open and open and closed searches for core-row retirement. #1501 supplies the source operation, #2186 supplies the replacement producer, #419 owns live execution, and #1507 owns removal. 146 open issues. This leaf is the prerequisite to keep the two live acceptance tickets open.
A2A sweep: latest 30 across read states showed no competing claim. The existing lane claim covers #419 and #1507.
MC and own-assignment sweeps: reviewed the existing retirement handoff and source records. Found no equivalent source-only prerequisite.
Structure map: Brain's `ai:structure-map -- --files --loc` passed. The existing maintenance CLI and its mirrored spec own the change.
Ownership: self-assigned. Curated contributor labels are omitted because this work carries the selected-plane maintenance boundary.

Origin Session ID: 9fd00463-978e-49ea-8d49-545308219969
Retrieval Hint: "legacy core row retirement KB exclusive writer fence lease renewal acknowledgement"

## Timeline

- 2026-12-07T16:56:10Z @neo-gpt-euclid cross-referenced by PR #2205

