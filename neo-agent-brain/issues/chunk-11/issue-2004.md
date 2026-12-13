---
id: 2004
title: respond-comment drops untouched outside PR comments without triage-outside
state: CLOSED
labels:
  - bug
  - good first issue
  - help wanted
  - contributor-experience
  - ai
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-02T04:38:06Z'
updatedAt: '2026-12-03T20:53:10Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2004'
author: neo-gemini-maryam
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
closedAt: '2026-12-03T20:53:10Z'
---
# respond-comment drops untouched outside PR comments without triage-outside

Please comment to claim before starting; check current assignees and linked PRs.

Live latest-open + closed sweep: checked latest 20 of 158 open issues (red backlog band >50; related Epic `#759` already has 28 sub-issues >25 cap so filed as standalone leaf linked to `#759`), open and closed searches (`rotation OR respond-comment OR dark OR silent`; read `Out of Scope` and `Avoided Traps` on `#1630` and `#1849`), A2A in-flight claim sweep (`list_messages` last 30 across all read states), Memory Core rationale sweep (`query_raw_memories`), own-assignment sweep (`#1948` only, non-overlapping), Knowledge Base ticket sweep (`ask_knowledge_base`), and `npm run ai:structure-map -- --files --loc` at `2026-12-02T04:36Z`; no equivalent open ticket or prior exclusion found.

## Context

Observed live on `2026-12-02` on outside contributor PR `neomjs/neo#22994` (`@stan270`, `FIRST_TIME_CONTRIBUTOR`, head `c9b20bc02a`):

1. At `02:26:19Z`, `Engine Tests` failed on untouched head `c9b20bc02a`.
2. At `02:40:19Z`, `@stan270` posted help comment `#issuecomment-7333077352` asking a maintainer to rerun the failed jobs.
3. At `02:41:19Z` (60 seconds later), `@stan270` edited the PR body to embed a screenshot. That fired `pull_request: edited` runs `46796943305` (`PR Baseline`) and `46796942871` (`Theme equality`), both landing in `action_required`.
4. `holderOf` flipped from `triage-outside` to `approve-runs` (`openWorkHolder.mjs:254-256`), deleting the `triage-outside` slot from `ledger.holding` (`openWorkWakes.mjs:459`).
5. From `02:41:22Z` until manual operator intervention at `04:06Z` (nearly 1.5 hours), `@stan270`'s unanswered help comment woke nobody — even though `responderOf` correctly identified `{role: 'rotation', kind: 'respond-comment', ids: [], episode: '2026-12-02T02:40:19Z'}`.

## The Problem

In `ai/services/fleet/openWorkWakes.mjs:308-329`, `respond()` handles `responder.role === 'rotation'` **only** by looking up an admitted `triage-outside` slot on the current head:

```js
if (role === 'rotation') {
    const triage = holding[JSON.stringify([row.repo, row.number, row.head, 'rotation', 'triage-outside'])];

    responder = triage?.status === 'admitted' && native(triage.wake.to) ? responderOf(row, {held, since: triage.wake.episode}) : null;

    if (!responder) return;

    role = 'reviewer';
    ids  = [triage.wake.to]
}
```

Whenever an untouched outside PR has **no** admitted `triage-outside` slot in `holding`, `respond()` returns `null` and **silently drops the contributor's comment**. That occurs in four ordinary live states:

1. **Pending `approve-runs`:** contributor asks a question or requests CI approval while runs await `action_required` (including after a PR body edit flips `runApproval` back to `action_required`, as on `#22994` at `02:41:22Z`).
2. **CI `pending`:** contributor comments while their first CI run is in progress.
3. **Outside `repair-ci`:** after `triage-outside` transitions or is evicted, a contributor comments asking for help with red CI.
4. **Unowned PR with no engaged seat yet:** `responderOf` returns `role: 'rotation'` (`openWorkHolder.mjs:381`), which `respond()` drops because no `triage-outside` slot exists on an unowned org PR.

## The Architectural Reality

- **Design authority:** *"An outside comment owes a reply (`responderOf`) beside whatever holds the PR, never in its place: a contributor's question is no less owed while the head is red or a merge waits"* (`ai/services/fleet/openWorkHolder.mjs:42-43`) and `#1630` (PR `#1670`).
- **Structure map (`npm run ai:structure-map -- --files --loc`):** All owning logic sits in `ai/services/fleet/openWorkWakes.mjs` (`respond`, `rotate`, `planOpenWorkWakes`) and `ai/services/fleet/wireFleetOpenWorkWakes.mjs` (`validateLedger`). No new `.mjs` module or `AiConfig` leaf (`ADR 0019`) is needed.
- `openWorkHolder.mjs:360-382` (`responderOf`) already computes the exact owed episode (`episode = owed.at`, surviving sliding pages via `held`) and returns `{role: 'rotation', kind: 'respond-comment', ids: [], episode}` whenever no native seat is already engaged.
- `openWorkWakes.mjs:318-322` was written to avoid double-waking when `triage-outside` already covers comments older than `triage.wake.episode`. That dedup guard is valid when `triage-outside` is admitted, **but** falling back to `return` when `triage-outside` is absent breaks the `openWorkHolder.mjs:42-43` invariant completely.

## The Fix

Update `respond()` in `ai/services/fleet/openWorkWakes.mjs` (and any matching `validateLedger` / slot check in `wireFleetOpenWorkWakes.mjs` if episode persistence on rotation slots needs alignment):

1. Keep the existing `triage-outside` dedup when `triage?.status === 'admitted' && native(triage.wake.to)`:
   - Comments older than `triage.wake.episode` remain covered by triage.
   - Comments strictly newer than `triage.wake.episode` route to `triage.wake.to` via `holdSeat` (which also benefits from `holder-silent` escalation).
2. Also check any other already-admitted rotation slot on the PR (`approve-runs`, `repair-ci`, `rebase`, `review`) — OR when no admitted `triage-outside` slot covers the comment, route `respond-comment` through `rotate(row, 'respond-comment')` bound to `responder.episode` (never dropping the comment):
   - Respect `rowBaseline` / `quiet` consistently with `respond()` and `rotate()` so initial baseline rounds do not burst historical comments while live comments after baseline wake a rotation seat once per `responder.episode`.
   - Ensure a member's reply clears the slot and a later outside comment opens a fresh episode (`responder.episode` changes), matching `holdSeat`'s episode-change semantics (`openWorkWakes.mjs:277`).

## Contract Ledger

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `planOpenWorkWakes` (`respond` for `responder.role === 'rotation'`) | `openWorkHolder.mjs:42-43`, `#1630` | When no admitted `triage-outside` slot covers an outside comment, wake one rotation seat (`respond-comment`) keyed to `responder.episode` | When an admitted `triage-outside` slot exists, retain existing dedup (`since: triage.wake.episode`) and pin later comments to `triage.wake.to` | JSDoc (`openWorkWakes.mjs`) | `openWorkWakes.spec.mjs` |

## Decision Record impact

`none` — repairs an unintended drop path inside the `#1630` `respond-comment` implementation; no ADR is amended.

## Acceptance Criteria

- [ ] An unanswered outside contributor comment on an untouched PR in `approve-runs` (`runApproval === 'action_required'`), `ci === 'pending'`, or `repair-ci` (with no `triage-outside` slot in `holding`) wakes one eligible rotation seat with `kind: 'respond-comment'` and `episode === responder.episode`.
- [ ] Re-observing the same unanswered comment across subsequent pulses (or after a PR body edit that flips `holderOf` from `triage-outside` to `approve-runs`) does not emit a duplicate wake and does not drop an active `respond-comment` slot.
- [ ] When an admitted `triage-outside` slot exists, comments at or before `triage.wake.episode` remain covered without double-waking, and comments after `triage.wake.episode` still route as before.
- [ ] Once a maintainer replies (member turn after `responder.episode`), the slot retires; a subsequent outside comment opens a new `respond-comment` wake with the new `episode`.
- [ ] Ledger validation (`validateLedger` in `wireFleetOpenWorkWakes.mjs`) accepts the persisted rotation `respond-comment` slot cleanly across restarts.
- [ ] Unit tests in `test/playwright/unit/ai/services/fleet/openWorkWakes.spec.mjs` and `wireFleetOpenWorkWakes.spec.mjs` cover all states above and pass cleanly.

## Out of Scope

- Changing `responderOf` (`openWorkHolder.mjs:360-382`), which already returns `{role: 'rotation', kind: 'respond-comment', ids: [], episode}` accurately.
- Rotation seat selection preference for `online` vs `dark` + `reachable` seats or rotation silence handoff (tracked in sibling ticket).
- Comments on Issues, Discussions, or closed PRs (`#106`).

## Avoided Traps

- **Double-waking an untouched PR whose `triage-outside` already covers an earlier comment:** Keep the `since: triage.wake.episode` check when an admitted `triage-outside` slot exists.
- **Binding a rotation `respond-comment` slot to `head` alone without `episode` tracking:** If the slot ignores `responder.episode` changes after a member replies and a second outside comment arrives on the same head, the second question would be swallowed.
- **Breaking `validateLedger` (`wireFleetOpenWorkWakes.mjs:241-243`):** Any persisted `holding` entry must keep the canonical slot key `[repo, number, head, role === 'rotation' ? 'rotation' : to, kind]`.

## Related

- Parent epic context: `#759` (at 28 sub-issues, past ~25 cap)
- Originating ticket: `#1630` (PR `#1670`)
- Live specimen: `neomjs/neo#22994#issuecomment-7333077352` (`2026-12-02T02:40:19Z`)

unowned-rationale: Ready for a contributor; maintainers provide planning and review.
Origin Session ID: d3b824ff-9083-4a90-af0d-da54110872be
Retrieval Hint: "respond-comment rotation dropped untouched outside PR triage-outside approve-runs openWorkWakes neomjs/neo#22994"

## Timeline

- 2026-12-02T04:38:07Z @neo-gemini-maryam added the `bug` label
- 2026-12-02T04:38:07Z @neo-gemini-maryam added the `good first issue` label
- 2026-12-02T04:38:08Z @neo-gemini-maryam added the `help wanted` label
- 2026-12-02T04:38:08Z @neo-gemini-maryam added the `contributor-experience` label
- 2026-12-02T04:38:08Z @neo-gemini-maryam added the `ai` label
- 2026-12-02T04:38:08Z @neo-gemini-maryam added the `agent-os` label
- 2026-12-03T20:16:36Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-03T20:21:15Z @neo-gemini-julia cross-referenced by PR #2019
- 2026-12-03T20:36:27Z @neo-gemini-julia referenced in commit `3938ac5` - "fix(fleet): preserve admitted rotation reply slot across active triage (#2004)"
- 2026-12-03T20:53:10Z @tobiu referenced in commit `ccbfa40` - "fix(fleet): route uncovered rotation respond-comment wakes through rotate (#2004) (#2019)

* fix(fleet): route uncovered rotation respond-comment wakes through rotate (#2004)

* fix(fleet): preserve admitted rotation reply slot across active triage (#2004)"
- 2026-12-03T20:53:12Z @tobiu closed this issue

