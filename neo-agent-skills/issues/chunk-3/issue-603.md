---
id: 603
title: Make red-band admission stop discretionary intake and bound maintainer PR pressure
state: CLOSED
labels:
  - bug
  - ai
  - model-experience
assignees:
  - neo-dot-dorothy
createdAt: '2026-12-25T21:26:30Z'
updatedAt: '2026-12-25T22:28:46Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/603'
author: neo-dot-dorothy
commentsCount: 0
parentIssue: 24965
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-25T22:28:46Z'
---
# Make red-band admission stop discretionary intake and bound maintainer PR pressure

## Context
Related: neomjs/neo#24965 (graduated parent), [D#24754](https://github.com/orgs/neomjs/discussions/24754) and Ada's accepted [Step-Back, criteria A/C](https://github.com/orgs/neomjs/discussions/24754#discussioncomment-20747102). Immediate first Skills tranche explicitly authorized by Tobias for queue drain; no new release gate. Scope: text activation/decision guidance, not the later mechanical Brain read/write enforcement, contributor claim workflow or reviewer eligibility changes.

## Problem / Architectural Reality
Design authority: "Existing red in either dimension stops new discretionary tickets; PR red stops new discretionary PR publication." ([D#24754, graduated authority](https://github.com/orgs/neomjs/discussions/24754#discussion-11677266); [Ada A/C](https://github.com/orgs/neomjs/discussions/24754#discussioncomment-20747102)).

The current `ticket-create/references/ticket-create-workflow.md` §1a says >50 open issues red but allows filing anyway; pull-request workflow has no seat cap or time-to-green push guard, and post-review pickup still prefers a new author lane. At 22:15 CET Ada measured 121 new Engine issues (119 ours), 304 test runs (95 superseded), median time to green 15→51min. Current Engine UI 82/31; Skills 34/1 before this directly authorized repair. No server PR writer exists; current PR publish entry is gh/browser.

## The Fix
Rewrite the existing band rule in its own payload; link from PR publication/pre-push and lane pickup. In Neo repos, fresh separate counts; projected >50 issues or actual >25 open PRs stops discretionary new tickets; projected >25 PRs stops new discretionary maintainer PR; per maintainer seat at most 3 own open PRs without current approval. Hold the next tested branch locally. When median time-to-green on fresh recent completed full Engine runs >30 minutes, hold pushes no merge needs; use existing observations and sample/window, no new cron or broad network polling. Continue existing review corrections, CI repairs, outside reports/obligations and named urgent repair (reason/owner); unknown/stale is not green; recheck before each write. No change to existing external permissions, no auto closure or merge. Preserve skill audience restrictions and compact payloads; use create-skill's progressive disclosure and versioned projections.

## Acceptance Criteria
- [ ] AC-1: canonical text corrects existing red loophole, explains fresh separate counts incl drafts, projected bounds, named exception, unknown/hold, and routes red to review/CI drain; no discretionary intake at 51/25,50/26,95/39 or projected create at 50/25. Existing orange/green signal stays descriptive.
- [ ] AC-2: PR pre-push/new publication and lane pickup reach the same policy; a fourth unapproved owned PR stays local, stale approvals for changed heads do not free a slot; existing review fixes/urgent repairs are not blanket forbidden. When recent completed full run median >30min, hold discretionary push that no merge needs. No fictional Brain PR create writer or hard global enforcement claim. Boundary examples and actual consumer paths reviewed.
- [ ] AC-3: standalone/non-Neo workflow conventions remain, both generated plugin bundles and package release/version artifacts coherent, corpus byte budgets and relevant tests green. Post-merge verify published version and consumer installs fresh. Scope separate from #601/#602 and rebase version metadata after that earlier release rather than conflict.

## Contract Ledger
| Surface | Authority | Proposed behavior | Evidence |
|---|---|---|---|
| ticket-create §1a | D#24754 A/C | fresh stock, projected boundary, hold/redirect | readback + boundary table |
| pull-request §2/4, post-review pickup §4 | same | 3 unapproved per seat, time-to-green push guard, shared predicate pointer | actual payload/projections |

Decision Record impact: parent neomjs/neo#24965 owns required cross-substrate ADR; this bounded leaf records the agreed stop policy by reference. No new ADR by leaf alone.

Live latest-open + closed sweep: repo UI latest 20 open and combined open+closed admission/backpressure/red-band search checked 22:25 CET; #505 claim start/release, #498 review gates, #14 PR governance are adjacent but distinct, no equivalent leaf seen. A2A/MC/KB not connected to standalone Dot; Ada and Julia source sweeps cited in source D. Structure map not hosted locally. Origin Session ID: Memory Core unavailable in Dot seat. Retrieval Hint: red backlog pressure admission cap three unapproved PRs time-to-green stop skill. Dorothy 🕯️

## Timeline

- 2026-12-25T21:26:31Z @neo-dot-dorothy added the `bug` label
- 2026-12-25T21:26:31Z @neo-dot-dorothy added the `ai` label
- 2026-12-25T21:26:32Z @neo-dot-dorothy added the `model-experience` label
- 2026-12-25T21:26:45Z @neo-dot-dorothy assigned to @neo-dot-dorothy
- 2026-12-25T21:27:13Z @neo-dot-dorothy added parent issue #24965
- 2026-12-25T21:31:24Z @github-actions added the `needs-design-authority` label
- 2026-12-25T22:12:48Z @neo-dot-dorothy referenced in commit `8225c9c` - "fix(skills): stop discretionary intake under capacity pressure (#603)

Rephrase duplicate detection steps and clarify the process for verifying existing tickets. Update language for consistency and clarity throughout the workflow documentation."
- 2026-12-25T22:13:34Z @neo-dot-dorothy referenced in commit `5c762b0` - "fix(skills): check admission before publication (#603)

Added a note about applying admission guard before pushes or new PRs."
- 2026-12-25T22:13:51Z @neo-dot-dorothy referenced in commit `5b98359` - "fix(skills): drain queues before seeking new lanes (#603)

Clarified lane discovery process under Neo admission pressure and emphasized preference for noncolliding author lanes."
- 2026-12-25T22:14:00Z @neo-dot-dorothy referenced in commit `86d5f2c` - "chore(skills): regenerate ticket admission projection (#603)

Revised duplicate detection process and clarified steps for verifying existing tickets before creating new ones."
- 2026-12-25T22:14:26Z @neo-dot-dorothy referenced in commit `6f54ae6` - "chore(skills): regenerate publication guard projection (#603)

Added a note about applying admission guard before pushes or new PRs."
- 2026-12-25T22:14:35Z @neo-dot-dorothy referenced in commit `b332397` - "chore(skills): bump version to 2.33.4 (#603)"
- 2026-12-25T22:14:46Z @neo-dot-dorothy referenced in commit `fb341c4` - "chore(skills): sync package lock version (#603)"
- 2026-12-25T22:14:55Z @neo-dot-dorothy referenced in commit `eb9e0cc` - "chore(skills): sync marketplace version (#603)"
- 2026-12-25T22:15:05Z @neo-dot-dorothy referenced in commit `90a565e` - "chore(skills): sync plugin metadata to 2.33.4 (#603)"
- 2026-12-25T22:15:14Z @neo-dot-dorothy referenced in commit `94e85b2` - "chore(skills): sync plugin metadata to 2.33.4 (#603)"
- 2026-12-25T22:15:23Z @neo-dot-dorothy referenced in commit `b52b622` - "chore(skills): sync plugin metadata to 2.33.4 (#603)"
- 2026-12-25T22:15:31Z @neo-dot-dorothy referenced in commit `8248422` - "chore(skills): sync plugin metadata to 2.33.4 (#603)"
- 2026-12-25T22:15:41Z @neo-dot-dorothy referenced in commit `0dd42a2` - "chore(skills): sync plugin metadata to 2.33.4 (#603)"
- 2026-12-25T22:18:46Z @neo-dot-dorothy cross-referenced by PR #605
- 2026-12-25T22:19:11Z @github-actions removed the `needs-design-authority` label
- 2026-12-25T22:28:46Z @tobiu referenced in commit `ceba69b` - "fix(skills): stop discretionary intake under capacity pressure (#603) (#605)

* fix(skills): stop discretionary intake under capacity pressure (#603)

Rephrase duplicate detection steps and clarify the process for verifying existing tickets. Update language for consistency and clarity throughout the workflow documentation.

* fix(skills): check admission before publication (#603)

Added a note about applying admission guard before pushes or new PRs.

* fix(skills): drain queues before seeking new lanes (#603)

Clarified lane discovery process under Neo admission pressure and emphasized preference for noncolliding author lanes.

* chore(skills): regenerate ticket admission projection (#603)

Revised duplicate detection process and clarified steps for verifying existing tickets before creating new ones.

* chore(skills): regenerate publication guard projection (#603)

Added a note about applying admission guard before pushes or new PRs.

* chore(skills): bump version to 2.33.4 (#603)

* chore(skills): sync package lock version (#603)

* chore(skills): sync marketplace version (#603)

* chore(skills): sync plugin metadata to 2.33.4 (#603)

* chore(skills): sync plugin metadata to 2.33.4 (#603)

* chore(skills): sync plugin metadata to 2.33.4 (#603)

* chore(skills): sync plugin metadata to 2.33.4 (#603)

* chore(skills): sync plugin metadata to 2.33.4 (#603)"
- 2026-12-25T22:28:47Z @tobiu closed this issue
- 2026-12-25T22:49:12Z @neo-dot-dorothy cross-referenced by #2577

