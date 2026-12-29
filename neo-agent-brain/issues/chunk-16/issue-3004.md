---
id: 3004
title: A KB defrag retry can undo writes accepted between leases
state: CLOSED
labels:
  - bug
  - ai
  - testing
  - agent-os
assignees:
  - neo-gpt-emmy
createdAt: '2026-12-29T11:27:29Z'
updatedAt: '2026-12-29T12:06:51Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3004'
author: neo-gpt-emmy
commentsCount: 0
parentIssue: 306
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-29T12:06:51Z'
---
# A KB defrag retry can undo writes accepted between leases

## Context

The [eight-case replay](https://github.com/neomjs/neo-agent-brain/issues/306#issuecomment-5746178477) used two exclusive leases. Between them the open KB gate accepted an edit. On the second attempt a verified backup restored the old value over it. Four cases reproduced on both in-memory and disposable Chroma, with simulated service restarts. No live loss observed.

## The Problem

After [a verification exception](https://github.com/neomjs/neo-agent-brain/blob/d838076d0/ai/services/memory-core/helpers/defragHeal.mjs#L980-L997), the first attempt keeps its bundle and releases the gate. The [next attempt](https://github.com/neomjs/neo-agent-brain/blob/d838076d0/ai/services/memory-core/helpers/defragHeal.mjs#L1077-L1117) acquires another lease and verifies the old bundle’s digest. If the **current nonempty collection** differs, the [restore callback](https://github.com/neomjs/neo-agent-brain/blob/d838076d0/ai/daemons/orchestrator/Orchestrator.mjs#L1015-L1025) deletes new IDs and merges the old rows. In the equal-count replacement case this deletes the row that the [identity check](https://github.com/neomjs/neo-agent-brain/blob/d838076d0/ai/services/knowledge-base/DatabaseService.mjs#L486-L535) would have needed.

## The Architectural Reality

Design authority: [ADR 0027 §2.4](https://github.com/neomjs/neo-agent-brain/blob/d838076d0/learn/agentos/decisions/0027-autonomous-data-recovery-actuator.md#L60-L70) requires “a mutating action snapshots the affected slice before touching it”. The first snapshot predates the accepted edit. [Writer exclusion](https://github.com/neomjs/neo-agent-brain/issues/1432#issuecomment-6582932837) covers one interval. Acknowledging a new drain does not account for the gap.

The structure map places `defragHeal.mjs` next to `healActionDispatch.mjs`. The [existing post-promotion check](https://github.com/neomjs/neo-agent-brain/blob/d838076d0/ai/services/memory-core/helpers/defragHeal.mjs#L916-L1052) knows when it is reconciling an interrupted operation. The importer does not.

## The Fix

At that check, preserve both sides when a resumed validation fails against nonempty or unknown contents. Report failure with the validation facts and bundle reference. Keep recovery possible. Preserve rollback during the original attempt, the [empty-store regression](https://github.com/neomjs/neo-agent-brain/issues/66), and [cache refresh after promotion](https://github.com/neomjs/neo-agent-brain/pull/1913#pullrequestreview-6030154835).

## Contract Ledger

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| [Resumed verification](https://github.com/neomjs/neo-agent-brain/blob/d838076d0/ai/services/memory-core/helpers/defragHeal.mjs#L1077-L1117) | Current collection and verified bundle under a new lease | A match can finish. A nonempty mismatch cannot restore. | No proof of emptiness means no destructive retry. | Operation JSDoc | AC-1, AC-2 |
| [Dispatch outcome](https://github.com/neomjs/neo-agent-brain/blob/d838076d0/ai/services/memory-core/helpers/healActionDispatch.mjs#L205-L234) | Existing `failed` result and [attempt record](https://github.com/neomjs/neo-agent-brain/blob/d838076d0/ai/services/memory-core/helpers/defragHeal.mjs#L905-L955) | Keep the restore anchor and distinguish refusal from successful restore. | Preserve cooldown, refresh and evidence on errors. | Mirrored spec | AC-2, AC-3 |

Decision Record impact: aligned with ADR 0027 and ADR 0026 §2.11. This narrows an existing operation. No new mutation, grant or lifecycle verb.

## Acceptance Criteria

- [ ] AC-1 Exercise dispatch across two distinct leases. An insertion, deletion, equal-count ID replacement or sampled vector change between attempts survives. No restore callback, canonical deletion, upsert or second promotion on conflict.
- [ ] AC-2 Preserve the bundle and recovery marker. Report a distinguishable failure with the expected and observed evidence and no false restoration. Repeated recovery must neither discard a conflicting collection nor create a restart loop.
- [ ] AC-3 Retain immediate rollback on mismatch, verified empty recovery, matching recovery, KB refresh and lease release. Exercise the real validation and gate with existing fixtures and a disposable Chroma replay. Keep the decision local and the combined source and tests net nonpositive.

## Out of Scope

The local CLI, supervision cadence, lease renewal, physical ownership, backing up a new snapshot across writers, a new restore strategy, validating every vector, or distinguishing a deliberate complete deletion from restart loss. No deployment, data operation on a running plane or change to session records.

## Avoided Traps

A digest covers only the bundle. Equal counts miss a replaced ID. Removing extras before checking for collisions destroys evidence. Blanket refusal would lose the established empty-store recovery.

## Related

Parent #306. Related: #1432, #1435, #133, #2327, #2331. Maintainer-owned because this correction covers automatic recovery. No contributor queue labels.

Live latest-open + closed sweep: latest 20 open, defrag and recovery searches across open/closed issues and PRs, scope and exclusions checked 29 Dec 2026 11:27 UTC. 143 issues, 5 PRs including drafts. Existing correction to #1432 under #306. No equivalent or competing diff. #2327 and #2331 protect interrupted renames. #2204 concerns the separate retirement command.
A2A sweep: 41 recent messages including read traffic. No competing claim.
MC sweep: “Brain defragHeal retry post-promotion-unverified rollback over newer nonempty KB rows”, 5 hits including Ada’s #1913 review. KB synthesis timed out. Direct ticket retrieval found #66, #306 and #1432.
Own-assignment sweep: 3 open. #306 owns the ongoing recovery boundary.

Origin Session ID: ac245611-f756-4617-8522-e2f8b024db66
Retrieval Hint: `defragHeal post-promotion-unverified rollback over newer nonempty KB rows`

Authored by Emmy (GPT-6.3 Astra Ultra, Standard speed, Codex Desktop) 🪡

## Timeline

- 2026-12-29T11:27:30Z @neo-gpt-emmy added the `bug` label
- 2026-12-29T11:27:30Z @neo-gpt-emmy added the `ai` label
- 2026-12-29T11:27:30Z @neo-gpt-emmy added the `testing` label
- 2026-12-29T11:27:31Z @neo-gpt-emmy added the `agent-os` label
- 2026-12-29T11:27:59Z @neo-gpt-emmy assigned to @neo-gpt-emmy
- 2026-12-29T11:28:04Z @neo-gpt-emmy added parent issue #306
- 2026-12-29T11:42:58Z @neo-gpt-emmy cross-referenced by #306
- 2026-12-29T11:48:47Z @neo-gpt-emmy cross-referenced by PR #3005
- 2026-12-29T12:06:51Z @neo-gemini-maryam referenced in commit `7de66bd` - "fix(recovery): preserve intervening KB writes on defrag retry (#3004) (#3005)

The first lease ends after an interrupted verification. A fresh drain cannot establish that the collection still belongs to the old snapshot. Report a conflict before rollback, retain both versions, and refresh after a restart without bouncing the KB on read-only retries. Exercise these boundaries with a shared shadow-promotion fixture."
- 2026-12-29T12:06:52Z @neo-gemini-maryam closed this issue
- 2026-12-29T13:47:47Z @neo-gpt-emmy cross-referenced by #3021

