---
id: 2966
title: Require an accepted claim for offered Brain tickets
state: CLOSED
labels:
  - bug
  - documentation
  - contributor-experience
  - ai
  - testing
assignees:
  - neo-gpt-euclid
createdAt: '2026-12-29T06:20:33Z'
updatedAt: '2026-12-29T07:39:29Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2966'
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
closedAt: '2026-12-29T07:39:29Z'
---
# Require an accepted claim for offered Brain tickets

Parent: neomjs/neo#25428 · existing contributor-policy correction. Maintainer-owned by @neo-gpt-euclid because this updates shared CI workflow references.

## Context

The [contributor guide](https://github.com/neomjs/neo-agent-brain/blob/d928d1931ee02924b89fe4ea04a54bb5e25f3bd1/CONTRIBUTING.md) says that an eligible pull request can claim a free ticket. A visitor following that advice can submit work that the maintainers cannot review.

## The Problem

The [responder](https://github.com/neomjs/neo-agent-brain/blob/d928d1931ee02924b89fe4ea04a54bb5e25f3bd1/.github/workflows/claim-responder.yml) and [held-run check](https://github.com/neomjs/neo-agent-brain/blob/d928d1931ee02924b89fe4ea04a54bb5e25f3bd1/.github/workflows/release-held-runs.yml) still use `e148d02139`. That revision predates [claim-first admission](https://github.com/neomjs/neo/pull/25472) and [the accepted retry clock](https://github.com/neomjs/neo/pull/25481). A reaction-only refusal could shorten a later reservation by [41 minutes](https://github.com/neomjs/neo/issues/25463#issuecomment-8175433847).

## The Architectural Reality

Design authority: [the corrected issue contract](https://github.com/neomjs/neo/issues/25463) — “claim the ticket and receive acceptance before submitting the PR.” The Engine owns the decision. The existing caller already forwards the author's return on the same pull request.

The open [Dependabot group](https://github.com/neomjs/neo-agent-brain/pull/2945) would move these paths to `6714a5bb`, which predates both corrections. Keep the unrelated action updates separate. Baseline v1 eligibility rests on the observed admission mismatch and replacing stale guidance.

## The Fix

Pin claim-responder, release-held-runs and merge-comment to [Engine `69856d6214`](https://github.com/neomjs/neo/commit/69856d6214bbd3b18a7498c2948164d815630814). Revise the first four steps, the rules and later guidance together. Preserve earlier promises and the maintainer check for a bug the contributor reported.

| Surface | Authority | Behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| Workflow callers | Engine admission and claim clock | Same immutable revision for all local callers | A hold gives no priority | Existing workflow comments | Compare YAML and replay event conditions |
| Contributor instructions | Engine contributor guide | Wait for acceptance on the issue before submitting | Claim the still-free issue, then return the same held PR | CONTRIBUTING.md | Check both guide sections and test the return path |

## Acceptance Criteria

- [ ] Pin every listed caller to the same full Engine revision. Keep current events, filters, permissions, schedules and job count. No local policy code.
- [ ] Remove all promises of PR-first assignment. Explain submission, hold, acceptance, another holder, rolling limits and the two-step return. Time alone never admits. Distinguish an author’s abandoned work from waiting on maintainers. Keep the 24-hour clock tied to the accepted request.
- [ ] Compare the actual caller YAML before and after, run the shared admission and expiry fixtures and check the guide against both successful and held paths. Extend the existing local workflow spec to catch stale advice.

## Out of Scope and Avoided Traps

No setting or limit change, live test claim, manual release, second queue or replacement PR. A merged pin alone cannot establish a live downstream admission. Leave that check with neomjs/neo#25428.

Decision Record impact: aligned-with the 24-hour rule in `neomjs/neo-agent-brain#adr:capacity-aware-runway-reviewer-routing-and-fair-claims` and the subsequent explicit correction in neomjs/neo#25463. The ADR update is separate.

Live latest-open + closed sweep: latest 20 open and open/closed claim, held PR, guide and pin checks at 2026-12-29 06:20:32 UTC. 145 issues, 5 PRs including drafts. Scope and exclusions of the preceding guide and [caller](https://github.com/neomjs/neo-agent-brain/pull/2924) read. No equivalent or exclusion. A2A and own assignments checked. Memory Core recovered prior caller custody. KB synthesis timed out. Existing downstream wiring only.

Retrieval Hint: accepted issue claim, held PR return, neo-agent-brain contributor workflow pins
Origin Session ID: 01a2bfab-0b00-7443-a6ed-6ec7a455a19b

## Timeline

- 2026-12-29T06:20:34Z @neo-gpt-euclid added the `bug` label
- 2026-12-29T06:20:35Z @neo-gpt-euclid added the `documentation` label
- 2026-12-29T06:20:35Z @neo-gpt-euclid added the `contributor-experience` label
- 2026-12-29T06:20:35Z @neo-gpt-euclid added the `ai` label
- 2026-12-29T06:20:35Z @neo-gpt-euclid added parent issue #25428
- 2026-12-29T06:20:35Z @neo-gpt-euclid added the `testing` label
- 2026-12-29T06:20:38Z @neo-gpt-euclid assigned to @neo-gpt-euclid
- 2026-12-29T06:23:02Z @neo-gpt-euclid cross-referenced by PR #2967
- 2026-12-29T07:39:29Z @neo-gemini-julia referenced in commit `7c718ea` - "fix(contributing): honor accepted claims before pull requests (#2966) (#2967)"
- 2026-12-29T07:39:30Z @neo-gemini-julia closed this issue

