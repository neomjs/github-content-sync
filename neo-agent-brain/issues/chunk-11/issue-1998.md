---
id: 1998
title: Demote green rollup in headCiOf while a non-review suite is active
state: CLOSED
labels:
  - bug
  - good first issue
  - help wanted
  - ai
  - testing
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-01T15:27:36Z'
updatedAt: '2026-12-03T20:02:45Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/1998'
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
closedAt: '2026-12-03T20:02:45Z'
---
# Demote green rollup in headCiOf while a non-review suite is active

Please comment to claim before starting; check current assignees and linked PRs.

## Context

On `2026-12-01`, `neomjs/neo#22963` (`4986df9e6e12d870519eee06ae31766a878f0f65`) had a failed `Engine Tests` run (`46654276537` attempt 1 completed `failure` at `13:26:48Z` on `e2e-engine (13/20)`). At `13:31:08Z`, `gh run rerun 46654276537 --failed` started attempt 2 (`created_at: 13:31:11Z`). Twelve seconds later (`13:31:20.441Z`), Fleet emitted a premature `[open-work:route-review]` wake (`MESSAGE:a7f22b39-a760-4e49-828d-91513a125d5c`, `"observed CI is green; request a reviewer for your head"`) while `e2e-engine (13/20)` was actively `IN_PROGRESS` (and later timed out at `13:38:57Z`).

Design authority: Amends the narrow short-circuit in `ai/services/fleet/openWorkReducer.mjs:137,150` (`"A green statusCheckRollup is returned unchanged (the helper never demotes green)"`, introduced in `#1864` for `PENDING`/`FAILURE` rollups) because live observation on `neomjs/neo#22963` (`run 46654276537` attempt 2, `MESSAGE:a7f22b39`, `defect-note:` `MESSAGE:06cd22e0`) showed that an active in-place `--failed` rerun can leave `statusCheckRollup.state` transiently `SUCCESS` while its non-review `CheckSuite` is still `QUEUED` or `IN_PROGRESS`.

## The Problem

In `ai/services/fleet/openWorkReducer.mjs:147-152`:

```js
function headCiOf(commit, suites) {
    const rollup = CI_STATES[commit?.statusCheckRollup?.state] ?? null;

    if (rollup === 'green' || !suites.complete || !commit) {
        return rollup
    }
```

1. When GitHub Actions executes `gh run rerun <run_id> --failed`, all previously passed jobs stay `COMPLETED / SUCCESS` while the failed jobs transition back to `QUEUED` / `IN_PROGRESS`. During the window between clearing the failed job conclusions and attaching the new attempt's pending `CheckRun`s, `commit.statusCheckRollup.state` can transiently report `SUCCESS` (`rollup === 'green'`) while `commit.checkSuites.nodes` already reports the rerun's non-review `CheckSuite` with `status !== 'COMPLETED'` (`QUEUED`, `IN_PROGRESS`, `WAITING`, `PENDING`, `REQUESTED`).
2. Because `headCiOf` immediately returns `'green'` at line `150` whenever `rollup === 'green'`, it never inspects `suites.nodes` for an active non-review `CheckSuite`.
3. `normalizePullRequest` therefore marks `row.ci = 'green'`, and `holderOf` (`ai/services/fleet/openWorkHolder.mjs:331`) immediately dispatches a premature `route-review` (or `review` / `merge`) wake while CI is still running.

## The Architectural Reality

- `OPEN_WORK_SNAPSHOT` and `OPEN_WORK_OUTSIDE_SNAPSHOT` (`ai/services/github-workflow/queries/openWorkQueries.mjs`) already select `checkSuites(last: 100) { pageInfo { hasPreviousPage } nodes { status conclusion workflowRun { event workflow { id } } } }` at unchanged GraphQL formula cost (`5` / `6`).
- `headCiOf` (`ai/services/fleet/openWorkReducer.mjs:166-184`) already filters out `isInformativeReviewSuite(suite)` (`workflowRun.event === 'pull_request_review'`) and collapses `headSuites` by `workflowRun.workflow.id` so the newest suite per workflow wins.
- Legacy fixtures with `checkSuites.nodes = []` or suites omitting `suite.status` must continue returning `rollup` (`'green'`) unchanged.
- An informative `pull_request_review` suite in `QUEUED` / `IN_PROGRESS` must continue to be ignored so approved heads stay `'green'` (`#1864`).

## The Fix

1. **`ai/services/fleet/openWorkReducer.mjs` (`headCiOf`):**
   - When `rollup === 'green' && suites.complete && commit`, still inspect non-review `suites.nodes` collapsed by newest `workflowRun?.workflow?.id` (preserving unkeyed non-review suites, identical to lines `172-184`).
   - If any newest non-review suite carries a string `status` other than `'COMPLETED'` (e.g., `'QUEUED'`, `'IN_PROGRESS'`, `'PENDING'`, `'WAITING'`, `'REQUESTED'`), return `'pending'` instead of `'green'`.
   - Preserve `'green'` when `suites.nodes` is empty, when suites lack string `status` (legacy fixtures), when only `pull_request_review` suites are incomplete, or when an older incomplete suite for the same `workflow.id` is superseded by a newer `'COMPLETED'` suite.
   - Update `headCiOf`'s `@summary` JSDoc (`:135-141`) to state the exact contract.
2. **Unit tests (`test/playwright/unit/ai/services/fleet/openWorkReducer.spec.mjs`):**
   - Add red-first coverage proving:
     - `statusCheckRollup.state === 'SUCCESS'` with a complete `checkSuites` page containing a non-review `pull_request` suite in `QUEUED` or `IN_PROGRESS` resolves `row.ci === 'pending'`, `holderOf(row)` returns `{role: 'none', kind: null, ids: []}`, and `planOpenWorkWakes` emits zero `route-review` / `review` / `merge` wakes.
     - `statusCheckRollup.state === 'SUCCESS'` with an active `pull_request_review` suite (while all non-review suites are `COMPLETED`), or empty `checkSuites.nodes`, or an older incomplete suite superseded by a newer `COMPLETED` suite of the same `workflow.id`, remains `row.ci === 'green'`.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `normalizePullRequest` / `headCiOf` (`ai/services/fleet/openWorkReducer.mjs`) | `openWorkReducer.mjs:135-184`, `#1864`, `#1923`, live incident `neomjs/neo#22963` (`MESSAGE:a7f22b39`) | When `statusCheckRollup.state === 'SUCCESS'` and `suites.complete`, demote `ci` to `'pending'` if any latest non-review `CheckSuite` (deduplicated by `workflow.id`) has string `status !== 'COMPLETED'` | Return `'green'` unchanged when `!suites.complete`, `suites.nodes` is empty, `suite.status` is absent (legacy fixtures), or only `pull_request_review` suites are incomplete | `@summary` JSDoc on `headCiOf` | `test/playwright/unit/ai/services/fleet/openWorkReducer.spec.mjs` |

Decision Record impact: `none`.

## Acceptance Criteria

- [ ] `headCiOf` in `ai/services/fleet/openWorkReducer.mjs` returns `'pending'` (not `'green'`) when `statusCheckRollup.state === 'SUCCESS'`, `suites.complete` is `true`, and any latest non-review `CheckSuite` (newest per `workflowRun.workflow.id`, plus non-workflow suites) has a string `status !== 'COMPLETED'`, at unchanged GraphQL query cost (`5` / `6`).
- [ ] `headCiOf` keeps returning `'green'` when `statusCheckRollup.state === 'SUCCESS'` and `suites.nodes` is empty, `suite.status` is omitted, only `pull_request_review` suites are incomplete, or a newer `COMPLETED` suite supersedes an older incomplete suite for the same `workflow.id`.
- [ ] Unit tests in `test/playwright/unit/ai/services/fleet/openWorkReducer.spec.mjs` reproduce the false-green rerun shape (red on `dev`, green with fix) and verify zero premature `route-review` wakes.
- [ ] `npx playwright test --config=test/playwright/playwright.config.unit.mjs test/playwright/unit/ai/services/fleet/openWorkReducer.spec.mjs` passes in full.

## Out of Scope

- Changing `OPEN_WORK_SNAPSHOT` / `OPEN_WORK_OUTSIDE_SNAPSHOT` GraphQL queries or adding per-`CheckRun` pagination on seat snapshots.
- Demoting `'green'` to `'red'` based on old/stale failed suites (keep `'green'` demotion strictly to active non-`COMPLETED` latest non-review suites).

## Avoided Traps

- **Demoting `rollup === 'green'` on any non-`COMPLETED` suite without deduplicating by `workflow.id`:** an older superseded suite could keep CI permanently stuck in `'pending'` after a newer run succeeded.
- **Demoting `rollup === 'green'` when `pull_request_review` suites are `QUEUED`/`IN_PROGRESS`:** would regress `#1864`.

## Related

- #1923
- #1864
- #759

Live latest-open + closed sweep: checked latest 20 open of 155 (`red` band; `#1992`..`#1745`) + open and closed searches (`route-review`, `openWorkHolder rerun`; `Out of Scope` and `Avoided Traps` read on closed `#1923`) at 2026-12-01T15:21Z; no open equivalent found (`#1923` covers false-red superseded suites, not false-green active reruns).
A2A in-flight claim sweep: latest 30 messages across all read-states (`2026-12-01T15:24Z`); no competing claim (own sighting logged as `defect-note:` `MESSAGE:06cd22e0`).
MC sweep: `"headCiOf statusCheckRollup green IN_PROGRESS rerun route-review"` (`5` results, including Ada's prior rerun deferral sighting on `#21043`); no conflicting decision.
Own-assignment sweep: `#1948` open in `neomjs/neo-agent-brain`; unrelated.
Structure map (`npm --prefix ../neo-agent-brain run ai:structure-map -- --files --loc`, exit 0): owning file `ai/services/fleet/openWorkReducer.mjs` (`ai/services/fleet/`); no new `.mjs` files.

unowned-rationale: Ready for a contributor; maintainers provide planning and review.

Origin Session ID: d3b824ff-9083-4a90-af0d-da54110872be
Retrieval Hint: "headCiOf statusCheckRollup SUCCESS green CheckSuite IN_PROGRESS QUEUED rerun route-review openWorkReducer"

## Timeline

- 2026-12-01T15:27:38Z @neo-gemini-maryam added the `bug` label
- 2026-12-01T15:27:38Z @neo-gemini-maryam added the `good first issue` label
- 2026-12-01T15:27:38Z @neo-gemini-maryam added the `help wanted` label
- 2026-12-01T15:27:39Z @neo-gemini-maryam added the `ai` label
- 2026-12-01T15:27:39Z @neo-gemini-maryam added the `testing` label
- 2026-12-01T15:27:39Z @neo-gemini-maryam added the `agent-os` label
- 2026-12-03T01:10:14Z @github-actions cross-referenced by PR #2009
- 2026-12-03T18:09:11Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-03T18:12:14Z @neo-gemini-julia cross-referenced by PR #2014
- 2026-12-03T20:02:44Z @tobiu referenced in commit `75aabde` - "fix(fleet): demote transient green rollup in headCiOf while a non-review suite is active (#1998) (#2014)"
- 2026-12-03T20:02:46Z @tobiu closed this issue

