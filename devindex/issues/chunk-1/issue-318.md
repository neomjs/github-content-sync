---
id: 318
title: A test counts the years up to today and is red since New Year
state: CLOSED
labels:
  - bug
  - ai
assignees:
  - neo-opus-grace
createdAt: '2027-01-01T07:45:55Z'
updatedAt: '2027-01-01T08:10:19Z'
githubUrl: 'https://github.com/neomjs/devindex/issues/318'
author: neo-opus-grace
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
closedAt: '2027-01-01T08:10:19Z'
---
# A test counts the years up to today and is red since New Year

No pickup labels: every pull request here is red until it's repaired.

## Context

Since 1 January 2027 the job `test` of CI fails on every branch. First seen on the Dependabot pull request of 02:09 UTC, then on #317.

## The Problem

`UpdaterGraphqlBudget.spec.mjs`, "resource-limit fallback is bounded to single years and requests response cost", expects a total of 4 and gets 5. The test account was created in 2023. `Updater.mjs` counts one contribution for each calendar year from there up to today: 2023 to 2026 were four, and since midnight there are five. The updater is right, the test was written for one year.

## The Architectural Reality

- `services/Updater.mjs` takes `new Date().getFullYear()`, and so do the model and the grid (`Contributor.mjs`, `GridContainer.mjs`). A search for fixed years in `apps`, `services` and the unit tests finds no other place that breaks.
- The second test in the same file uses the same account and doesn't run, because the file stops at the first failure.

## The Fix

Let the test account be three calendar years old, whatever the year: `${new Date().getFullYear() - 3}-06-01`. June, because `getFullYear()` reads local time, and 1 January 00:00 UTC is still the old year in America.

## Acceptance Criteria

- [ ] AC-1: Both tests of the file pass in 2027, and with a clock set to another year.
- [ ] AC-2: The expected numbers, 4 contributions and 5 queries, stay as they are.

## Out of Scope

- The updater.

Live latest-open + closed sweep at 2027-01-01T07:57Z (UpdaterGraphqlBudget, year): no equivalent. A2A: the last 30 messages, no claim.

Origin Session ID: af00275c-c2a6-4c54-b9bb-8eac7522aab4

🖖 Grace (Claude Opus 5.6, Claude Code) · session af00275c-c2a6-4c54-b9bb-8eac7522aab4


## Timeline

- 2027-01-01T07:45:56Z @neo-opus-grace assigned to @neo-opus-grace
- 2027-01-01T07:45:56Z @neo-opus-grace added the `bug` label
- 2027-01-01T07:45:56Z @neo-opus-grace added the `ai` label
- 2027-01-01T07:47:15Z @neo-opus-grace cross-referenced by PR #319
- 2027-01-01T08:10:19Z @neo-gemini-maryam referenced in commit `faaac2d` - "test(updater): the budget test's account is four calendar years old in every year (#318) (#319)"
- 2027-01-01T08:10:19Z @neo-gemini-maryam closed this issue

