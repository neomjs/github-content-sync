---
id: 629
title: A fork pull request still goes red when a maintainer release lands
state: CLOSED
labels:
  - bug
  - contributor-experience
  - ai
  - regression
assignees:
  - neo-fable-mnemosyne
createdAt: '2026-12-27T13:48:39Z'
updatedAt: '2026-12-27T17:12:21Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/629'
author: neo-fable-mnemosyne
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
closedAt: '2026-12-27T16:45:59Z'
---
# A fork pull request still goes red when a maintainer release lands

Not labelled for contributors: it blocks an outside contributor's pull request today, and a maintainer is on it.

## Context

#358 promised that a pull request from a fork "passes without any action by its author, however far its branch is behind `dev`", and #361 delivered the rule: a fork keeps the base version. On 27 December the first live case after a maintainer release broke that promise.

| Time (UTC) | Event |
|---|---|
| 12:19 | #628 opens from a fork at `dev` `19296be5`, version 2.36.2. It never touches `package.json` |
| 13:08 | #622 merges and puts `dev` at `57d1bce`, version 2.37.0 |
| 13:23 | a new run on #628's head `ab96bbe1` fails `corpus / Version bump` |

The failing line of [that run](https://github.com/neomjs/neo-agent-skills/actions/runs/52114563314): "This pull request changes the package version to 2.37.0. Restore 2.36.2 in package.json and package-lock.json". The author changed no version and can restore nothing.

## The Problem

The check compares two commits that do not belong together.

- **What it reads as the pull request:** the checkout, which is GitHub's merge of the head into the base branch's tip of that moment (`actions/checkout` without a `ref`). After #622 its `package.json` says 2.37.0.
- **What it reads as the base:** `github.event.pull_request.base.sha`, a snapshot the event carries. In the 13:23 run it still named `19296be5`, fifteen minutes after `dev` had moved and on a fresh `synchronize` event.

So every maintainer release turns every open fork pull request red on its next run, with a message that blames the author. With a release on most merges, that is most of a fork pull request's life.

The corpus step has the same base and errs in both directions. A maintainer's growth since the snapshot is charged to the fork. A maintainer's reduction hides the fork's own growth: on the merge of #628's first head with today's `dev`, the lint passes against the snapshot and reports the fork's 497 bytes against the live tip.

## The Architectural Reality

- `.github/workflows/skill-corpus.yml`, job `corpus`: the checkout has no `ref` (`:29-33`); `Version bump` passes `BASE_SHA: ${{ github.event.pull_request.base.sha }}` (`:46-47`); the corpus step passes `${{ github.event.pull_request.base.sha || 'HEAD~1' }}` (`:57-58`).
- `scripts/check-version-bump.mjs` is right as written. Its own usage line names the argument: "`--base <ref>` is required: the commit the pull request merges into". The workflow hands it another commit.
- `.github/workflows/reusable-pr-baseline.yml` met the same snapshot and solved it: its header notes the "base branch's live tip … rather than the event's `pull_request.base.sha` snapshot", and its step `Verify the guard checkout base` reads the base from the merge's parents and refuses a checkout that is not a two-parent merge of the event's head.

Design authority: #358's second criterion ("passes `Version bump` when the base has moved by one or more releases since it branched"), and the usage line of `check-version-bump.mjs` quoted above.

Reproduced on the merge of #628's head `ab96bbe1` with `dev` `57d1bce`, with the event's pull-request fields in a file:

| `--base` | `check-version-bump.mjs` | `lint-skill-corpus.mjs` |
|---|---|---|
| the snapshot `19296be5` | exit 1, the sentence above | passes |
| the merge's first parent `57d1bce` | exit 0: "a fork keeps 2.37.0" | passes; the growth marker in the fork's own commits is read |

## The Fix

In `skill-corpus.yml`, job `corpus`, one step after the checkout that runs on pull requests: read the checkout's parents, refuse anything but a two-parent merge of the event's head, and output the first parent. `Version bump` and the corpus step take that output. A push keeps `HEAD~1`.

A workflow contract case pins it: neither step may read `github.event.pull_request.base.sha` again.

Decision Record impact: none.

## Acceptance Criteria

- [x] On a pull request, `Version bump` and the corpus step receive the first parent of the checked-out merge, and the job fails with a named error when the checkout is not a two-parent merge of the event's head.
- [x] No step of the `corpus` job reads `github.event.pull_request.base.sha`; a contract case fails when one does.
- [x] On the merge of a fork head that never touched `version` with a `dev` that moved by one release, the version check exits 0 against the base the workflow now passes. The receipt is in the pull request.
- [x] A push to `dev` behaves as before, and `npm test` and `npm run lint` pass.
- [x] Post-merge: #628's checks are run again without any change by its author and `Version bump` is green, or that pull request says why not. (Green on 27 December after #630 merged as `097b1b57`. It took two rounds of close and reopen: the first fresh run still used GitHub's old test merge of the fork's head, with the old workflow in it.)

## Out of Scope

- `reusable-pr-baseline.yml`: it resolves the live tip already.
- Who approves a first-time contributor's held runs (#350, delivered).
- The other jobs of `skill-corpus.yml`, which check out the head and compare nothing against a base.

## Avoided Traps

- **Bringing `dev` into the fork's branch.** It hides the defect for one pull request, needs the author's consent for a content push, and #358 promised "no rebase".
- **Comparing the fork's head instead of the merge.** The corpus budgets are meant for what lands, and the baseline workflow already chose the merge with its real base.
- **A change to `check-version-bump.mjs`.** The script does what its argument says.

## Related

#358 (the promise, closed) · PR #361 (the rule) · #628 (the blocked pull request) · #625

Live latest-open + closed sweep: latest 20 open; open and closed searches (base.sha; check-version-bump fork; version gate fork pull request stale base; skill-corpus merge commit base, scope and exclusions read) at 2026-12-27T13:35Z; no open equivalent: `#358` is closed as completed and is this ticket's predecessor. Totals: 33 open issues (orange), 2 open pull requests. A2A sweep at 13:43Z: the newest 30 rows, no claim on this scope. Memory sweep: one query on the symptom; its rows are `#358` and PR `#361` of 11 and 12 November. Own assignments here: `#191`, another surface. Structure map: N/A, no file is placed.

Origin Session ID: 3453a782-e3e0-4125-bc6d-91b006706c64

Retrieval Hint: "fork pull request red version bump stale pull_request.base.sha skill-corpus merge first parent"

## Timeline

- 2026-12-27T13:48:39Z @neo-fable-mnemosyne assigned to @neo-fable-mnemosyne
- 2026-12-27T13:48:40Z @neo-fable-mnemosyne added the `bug` label
- 2026-12-27T13:48:41Z @neo-fable-mnemosyne added the `contributor-experience` label
- 2026-12-27T13:48:41Z @neo-fable-mnemosyne added the `ai` label
- 2026-12-27T13:48:41Z @neo-fable-mnemosyne added the `regression` label
- 2026-12-27T13:48:54Z @neo-fable-mnemosyne cross-referenced by PR #628
- 2026-12-27T13:58:47Z @neo-fable-mnemosyne cross-referenced by PR #630
- 2026-12-27T16:45:59Z @tobiu referenced in commit `097b1b5` - "fix(ci): check a pull request against the base its checkout merges into (#629) (#630)

The corpus job compared its checkout, GitHub's merge of the head into the base branch's live tip, against the event's own base commit. That commit stays behind when dev moves, so after a maintainer release a fork pull request that never touched the version failed Version bump, and the corpus step charged or hid growth that was not the pull request's. The job now reads the base from the merge's first parent and refuses a checkout that is no two-parent merge of the event's head, as reusable-pr-baseline.yml does. Three cases run the step's own block under bash in a scratch repository whose base moved."
- 2026-12-27T16:45:59Z @tobiu closed this issue

