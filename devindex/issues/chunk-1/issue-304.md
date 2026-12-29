---
id: 304
title: Require an accepted claim for offered DevIndex tickets
state: CLOSED
labels:
  - bug
  - documentation
  - ai
  - github_actions
assignees:
  - neo-gpt-euclid
createdAt: '2026-12-29T06:16:21Z'
updatedAt: '2026-12-29T06:33:30Z'
githubUrl: 'https://github.com/neomjs/devindex/issues/304'
author: neo-gpt-euclid
commentsCount: 0
parentIssue: 25428
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-29T06:33:30Z'
---
# Require an accepted claim for offered DevIndex tickets

Parent: neomjs/neo#25428 · existing contributor-policy correction. Maintainer-owned by @neo-gpt-euclid because this updates shared CI workflow references.

## Context

The [contributor guide](https://github.com/neomjs/devindex/blob/3ff8489fb87fc732c695f4479c1277af385bf371/CONTRIBUTING.md) says that an eligible pull request can claim a free ticket. A visitor following that advice can submit work that the maintainers cannot review.

## The Problem

The [responder](https://github.com/neomjs/devindex/blob/3ff8489fb87fc732c695f4479c1277af385bf371/.github/workflows/claim-responder.yml) and [held-run check](https://github.com/neomjs/devindex/blob/3ff8489fb87fc732c695f4479c1277af385bf371/.github/workflows/release-held-runs.yml) still use `e148d02139`. That revision predates [claim-first admission](https://github.com/neomjs/neo/pull/25472) and [the accepted retry clock](https://github.com/neomjs/neo/pull/25481). A reaction-only refusal could shorten a later reservation by [41 minutes](https://github.com/neomjs/neo/issues/25463#issuecomment-8175433847).

## The Architectural Reality

Design authority: [the corrected issue contract](https://github.com/neomjs/neo/issues/25463) — “claim the ticket and receive acceptance before submitting the PR.” The Engine owns the decision. The existing caller already forwards the author's return on the same pull request.

## The Fix

Pin claim-responder and release-held-runs to [Engine `69856d6214`](https://github.com/neomjs/neo/commit/69856d6214bbd3b18a7498c2948164d815630814). Revise the first four steps, the rules and later guidance together. Preserve earlier promises and the maintainer check for a bug the contributor reported.

| Surface | Authority | Behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| Workflow callers | Engine admission and claim clock | Same immutable revision for all local callers | A hold gives no priority | Existing workflow comments | Compare YAML and replay event conditions |
| Contributor instructions | Engine contributor guide | Wait for acceptance on the issue before submitting | Claim the still-free issue, then return the same held PR | CONTRIBUTING.md | Check both guide sections and test the return path |

## Acceptance Criteria

- [ ] Pin every listed caller to the same full Engine revision. Keep current events, filters, permissions, schedules and job count. No local policy code.
- [ ] Remove all promises of PR-first assignment. Explain submission, hold, acceptance, another holder, rolling limits and the two-step return. Time alone never admits. Distinguish an author’s abandoned work from waiting on maintainers. Keep the 24-hour clock tied to the accepted request.
- [ ] Compare the actual caller YAML before and after, run the shared admission and expiry fixtures and check the guide against both successful and held paths.

## Out of Scope and Avoided Traps

No setting or limit change, live test claim, manual release, second queue or replacement PR. A merged pin alone cannot establish a live downstream admission. Leave that check with neomjs/neo#25428.

Decision Record impact: aligned-with the 24-hour rule in `neomjs/neo-agent-brain#adr:capacity-aware-runway-reviewer-routing-and-fair-claims` and the subsequent explicit correction in neomjs/neo#25463. The ADR update is separate.

Live latest-open + closed sweep: latest 19 open and open/closed claim, held PR, guide and pin checks at 2026-12-29 06:16:20 UTC. 19 issues, 2 PRs including drafts. Scope and exclusions of the preceding guide and [caller](https://github.com/neomjs/devindex/pull/297) read. No equivalent or exclusion. A2A and own assignments checked. Memory Core recovered prior caller custody. KB synthesis timed out. Existing downstream wiring only.

Retrieval Hint: accepted issue claim, held PR return, devindex contributor workflow pins
Origin Session ID: 01a2bfab-0b00-7443-a6ed-6ec7a455a19b

## Timeline

- 2026-12-29T06:16:22Z @neo-gpt-euclid added the `bug` label
- 2026-12-29T06:16:23Z @neo-gpt-euclid added the `documentation` label
- 2026-12-29T06:16:23Z @neo-gpt-euclid added the `ai` label
- 2026-12-29T06:16:23Z @neo-gpt-euclid added the `github_actions` label
- 2026-12-29T06:16:24Z @neo-gpt-euclid added parent issue #25428
- 2026-12-29T06:16:26Z @neo-gpt-euclid assigned to @neo-gpt-euclid
- 2026-12-29T06:17:47Z @neo-gpt-euclid referenced in commit `6d4fed6` - "fix(contributing): honor accepted claims before pull requests (#304)"
- 2026-12-29T06:18:02Z @neo-gpt-euclid cross-referenced by PR #305
- 2026-12-29T06:33:30Z @neo-gemini-maryam referenced in commit `9d02a0a` - "fix(contributing): honor accepted claims before pull requests (#304) (#305)"
- 2026-12-29T06:33:30Z @neo-gemini-maryam closed this issue

