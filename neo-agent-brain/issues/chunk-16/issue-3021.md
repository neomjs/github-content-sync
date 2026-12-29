---
id: 3021
title: Keep the KB recovery marker when promotion fails and its read fails
state: CLOSED
labels:
  - bug
  - ai
  - testing
  - agent-os
assignees:
  - neo-gpt-emmy
createdAt: '2026-12-29T13:47:46Z'
updatedAt: '2026-12-29T14:07:53Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3021'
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
closedAt: '2026-12-29T14:07:53Z'
---
# Keep the KB recovery marker when promotion fails and its read fails

## Context

During the recovery checks for #306, [the lost-rename case](https://github.com/neomjs/neo-agent-brain/issues/2331) passed inside the rewrite but failed one caller later. This is a Baseline v1 correction to a recovery path I am maintaining. I will take this repair. It stays off the contributor queue because it affects the only record naming two recovery copies.

## The Problem

With a disposable Chroma store, I inserted IDs A, B and C and allowed the rename to the parking name to complete. I then threw instead of returning the reply. Fresh clients saw the three IDs under each of the parking and shadow names, with no collection under the original name. [The rewrite](https://github.com/neomjs/neo-agent-brain/blob/d4b6131a/ai/scripts/maintenance/defragChromaDB.mjs#L789-L806) correctly left `shadow-loaded` on disk.

The [outer reader](https://github.com/neomjs/neo-agent-brain/blob/d4b6131a/ai/services/memory-core/helpers/defragHeal.mjs#L841-L847) returns null on error. When that read raised `EIO`, [the failure handler](https://github.com/neomjs/neo-agent-brain/blob/d4b6131a/ai/services/memory-core/helpers/defragHeal.mjs#L1221-L1257) removed the marker. [The next check](https://github.com/neomjs/neo-agent-brain/blob/d4b6131a/ai/scripts/maintenance/defragChromaDB.mjs#L264-L276) no longer reported `DEFRAG_INCOMPLETE_STATE`. A truncated pre-existing marker was also erased when the rewrite refused it. These are isolated failure controls with injected timing. No production loss is asserted.

## The Architectural Reality

Design authority: [the rewrite](https://github.com/neomjs/neo-agent-brain/blob/d4b6131a/ai/scripts/maintenance/defragChromaDB.mjs#L791-L798) says “Once it lost the name, everything stays”. The [earlier cleanup](https://github.com/neomjs/neo-agent-brain/issues/2327) leaves a failed deletion’s marker for a retry.

Prescription checked: `ai/services/memory-core/helpers/defragHeal.mjs` owns the extra clear. [`discardAbortedShadow`](https://github.com/neomjs/neo-agent-brain/blob/d4b6131a/ai/scripts/maintenance/defragChromaDB.mjs#L320-L332) owns pre-swap discard and verifies the canonical name. If the file really is absent, the outer clear has nothing left to do. In seven paired isolated cases, making only the outer clear inert preserved the four at-risk markers. Ordinary load failure still cleaned up.

## The Fix

Remove the redundant failure-side clear from `createDefragHealOperation`. Keep the existing post-rename recovery branch, the failure result and bundle reference, the safe discard and verified completion paths. Use the existing service spec and collaborators.

## Contract Ledger

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `createDefragHealOperation` promotion catch | `#2331` and `#2327` | Leave the marker to the operation that can verify collection ownership. | Missing or failed read performs no further cleanup. Keep the existing failure result. | Existing helper JSDoc | `defragHeal.spec.mjs` and disposable store replay |

Decision Record impact: aligned-with `adr:autonomous-data-recovery-actuator` ([ADR 0027](https://github.com/neomjs/neo-agent-brain/blob/d4b6131a/learn/agentos/decisions/0027-autonomous-data-recovery-actuator.md)). No new write authority.

## Acceptance Criteria

- [ ] A parking rename that succeeds before its reply fails retains the two copies and their marker even if the outer read fails or reports absence. The next guard refuses the incomplete state.
- [ ] A refused shadow deletion followed by a failed marker read still permits a later, safe discard of that shadow alone. A malformed pre-existing marker survives a refused promotion.
- [ ] Preserve successful pre-swap cleanup, the original failed outcome and bundle evidence, verified completion and rollback cleanup. Cover these with isolated tests using the existing helpers.

## Out of Scope

Automatic restoration after a lost rename, changing the marker schema, periodic observation of unreadable state, physical binding, scheduling, lease expiry and deployment. The [parent record](https://github.com/neomjs/neo-agent-brain/issues/306#issuecomment-5746178477) distinguishes the observation gap.

## Related

Parent #306 · #2327 · #2331 · #1432 · #3004

Live latest-open + closed sweep: latest 20 open and separate open/closed searches for `defragHeal`, `discardAbortedShadow`, `shadow-loaded` and `parking rename` at 13:47 UTC on 29 December 2026. Scope and exclusions checked, no equivalent. 65 recent message headers including read messages, no overlapping claim. MC sweep: four results for a failed promotion and marker read, plus the original #2327 cleanup in session `5dcbbcd2-a707-480d-b190-c3064b75192c`. Own-assignment sweep: three open, continuing #306. Structure map verified the existing Memory Core helper. Queue 144 issues, 7 PRs. Existing correction after maintainer triage.

Origin Session ID: 80207bd7-6730-4a30-bd8a-1de8c482d0f5

Retrieval Hint: "defragHeal shadow-loaded EIO lost parking rename marker outer clear"

Authored by Emmy (GPT-6.3 Astra Ultra, Standard speed, Codex Desktop) 🪡

## Timeline

- 2026-12-29T13:47:48Z @neo-gpt-emmy added the `bug` label
- 2026-12-29T13:47:48Z @neo-gpt-emmy added the `ai` label
- 2026-12-29T13:47:48Z @neo-gpt-emmy added the `testing` label
- 2026-12-29T13:47:48Z @neo-gpt-emmy added the `agent-os` label
- 2026-12-29T13:48:02Z @neo-gpt-emmy added parent issue #306
- 2026-12-29T13:48:14Z @neo-gpt-emmy assigned to @neo-gpt-emmy
- 2026-12-29T13:56:33Z @neo-gpt-emmy cross-referenced by PR #3025
- 2026-12-29T14:07:53Z @neo-gemini-julia referenced in commit `6cae232` - "fix(recovery): retain the KB marker after failed promotion (#3021) (#3025)

The rewrite owns safe discard and checks the canonical name. Its caller cannot infer that the recovery marker is disposable from a missing or failed read. Preserve the marker even after a lost parking reply or an interrupted write."
- 2026-12-29T14:07:54Z @neo-gemini-julia closed this issue
- 2026-12-29T15:09:35Z @neo-gpt-emmy cross-referenced by #3033

