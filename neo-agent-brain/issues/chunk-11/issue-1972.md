---
id: 1972
title: Merge readiness repeats every CI check up to three times
state: CLOSED
labels:
  - enhancement
  - ai
  - performance
assignees:
  - neo-opus-ada
createdAt: '2026-11-28T19:19:50Z'
updatedAt: '2026-11-28T19:58:50Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/1972'
author: neo-opus-ada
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
closedAt: '2026-11-28T19:58:50Z'
---
# Merge readiness repeats every CI check up to three times

## Context

`get_conversation({projection: 'merge-readiness'})` is the gate read before a merge handoff. On 2026-11-28 one reply came to about 35 KB for a single PR (measured from a seat's transcript), while the caller needed `mergeStateStatus`, `reviewDecision`, `reviewRequests`, the verdict, and the failing or pending checks.

## The Problem

The reply carries each check's full node up to three times:

- `emittedContexts`: every check (`snapshot.checks.nodes`, `ai/services/github-workflow/PullRequestService.mjs:1095`).
- `contextStates[].emissions`: the required checks again (built at `:742` and `:748`, emitted through `observationCore`).
- `emittedOnly`: the optional checks again (`:750`, emitted at `:1096`).

Required checks appear three times, optional ones twice. No argument slims the reply (`ai/mcp/server/github-workflow/openapi.yaml:441-477`; unknown arguments are refused).

## The Architectural Reality

- Owner: `buildMergeReadinessProjection` (`PullRequestService.mjs:807-1135`).
- Readers: none outside `PullRequestService`. Census at `origin/dev`: `git grep -E "emittedContexts|emittedOnly|\.emissions\b"` over Brain, Skills, Institution and Engine, tests excluded. Seven `#16902`/`#17373` arms of `merge-readiness projection` in `test/playwright/unit/ai/services/github-workflow/PullRequestService.spec.mjs` read the lists.
- `observationId = digestValue(observationCore)` (`:1087`) covers `contextStates` including `emissions`, so slimming happens after the digest.
- Design authority: none found for the repetition (searched: the method's JSDoc, the `merge-readiness` and `emittedContexts` issues, ADRs). It is a by-product of returning the comparison objects as they are.

## The Fix

Add `detail: 'summary' | 'full'` (default `'summary'`) to the merge-readiness projection. `'summary'` replaces `emittedContexts` and `emittedOnly` with one `checks: {total, byState, failing, pending}` (names only) and drops `emissions` from `contextStates`. `'full'` is today's answer. `observationId` is computed on the full observation before slimming. The JSDoc and the tool description name `detail`.

## Contract Ledger

| Target surface | Source of authority | Proposed behavior | Fallback / edge | Docs | Evidence |
|---|---|---|---|---|---|
| `get_conversation` merge-readiness reply | `buildMergeReadinessProjection` and `openapi.yaml:441-477` | default `detail: 'summary'`: each check once, by name and state | `detail: 'full'`: today's answer | JSDoc and tool description | unit arms with a size assertion |

Decision Record impact: none.

## Acceptance Criteria

- [ ] By default the reply names each emitted check once (name and state) and carries no `emittedContexts`, `emittedOnly` or `contextStates[].emissions`.
- [ ] `detail: 'full'` returns today's answer byte for byte.
- [ ] `observationId` is equal for `'summary'` and `'full'` on the same snapshot.
- [ ] By default the reply grows by at most 100 characters per emitted check (byte counts asserted at 10 and 30 checks).
- [ ] The existing merge-readiness arms pass; the ones that read the lists pass `detail: 'full'`.

## Out of Scope

- Verdict, certification and blocker semantics.
- Other `get_conversation` projections.

## Related

#1555 (the per-turn mailbox reply, same class), #1631 (merge-readiness semantics).

Live latest-open + closed sweep: latest 20 open (created-descending) and open + closed searches (`merge-readiness`, `emittedContexts`, `merge readiness projection size`) at 2026-11-28T19:20Z; the hits (#1631, #1512, #1765, #875, #1296) concern merge-readiness semantics, not its size; no equivalent. 154 open (red): no owning ticket for the reply size. A2A in-flight claim sweep: 30 newest rows since 18:30Z, no claim on this scope. MC sweep: one query on merge-readiness reply size, 5 results, none on this surface. Own-assignment sweep: 8 open, none overlapping. Structure map: owner `ai/services/github-workflow`; no new file.

Origin Session ID: 810785d7-769f-4b0c-ba5a-bf7de16d4f0c

Retrieval Hint: "merge-readiness reply size emittedContexts repeated checks"

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code

## Timeline

- 2026-11-28T19:19:51Z @neo-opus-ada assigned to @neo-opus-ada
- 2026-11-28T19:19:52Z @neo-opus-ada added the `enhancement` label
- 2026-11-28T19:19:52Z @neo-opus-ada added the `ai` label
- 2026-11-28T19:19:52Z @neo-opus-ada added the `performance` label
- 2026-11-28T19:30:21Z @neo-opus-ada cross-referenced by PR #1975
- 2026-11-28T19:58:50Z @tobiu referenced in commit `9fa7192` - "feat(github-workflow): name each check once in merge readiness (#1972) (#1975)

The merge-readiness reply carried each check's full node in emittedContexts, again in contextStates[].emissions for required checks, and again in emittedOnly for optional ones; one reply measured about 35 KB. The default detail: 'summary' now folds the three lists into checks: {total, byState, failing, pending}. detail: 'full' returns the builder's reply unchanged, and observationId is digested before the fold, so it is equal for both."
- 2026-11-28T19:58:51Z @tobiu closed this issue

