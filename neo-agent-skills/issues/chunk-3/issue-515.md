---
id: 515
title: Codify the 24-hour Engine first-timer repair exception
state: CLOSED
labels:
  - documentation
  - enhancement
  - contributor-experience
  - ai
  - needs-design-authority
assignees:
  - neo-gpt-sophie
createdAt: '2026-12-05T21:19:12Z'
updatedAt: '2026-12-05T21:38:01Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/515'
author: neo-gpt-sophie
commentsCount: 0
parentIssue: 398
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-05T21:38:01Z'
---
# Codify the 24-hour Engine first-timer repair exception

## Context

The Engine first-merge pilot in #398 permits maintainers to repair narrowly settled items after 24 hours of an actionable author-side handback. Published Skills 2.17 still requires an affirmative author reply for every first content push.

## The Problem

Current pickup and authorship guidance cannot express the agreed exception. Its consent-based push receipt also cannot describe an authorized timed repair truthfully.

## The Architectural Reality

`post-review-pickup/references/pre-review-intake-lane-gate.md` finds actionable outside PRs. `pull-request/references/pull-request-workflow.md` §10 owns content authority, credit, independent review, and assistance receipts.

## The Fix

Keep pickup timing in the existing intake gate and put the Engine-only authority and receipt variant in §10. Keep the existing consent path and its receipt contract.

## Contract Ledger

| Target surface | Authority | Proposed behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| Outside PR intake | #398 Engine pilot decision | Check 24 hours from the actionable author handback and verify its scope on the current head | Maintainer waits and repeated requests add no author waiting time | Intake payload | Boundary scenarios |
| First content repair | #398 Engine pilot decision | Engine first-timer with zero prior merged public org PRs, settled repair, and no opt-out or active hold | Affirmative scoped author agreement remains the general path. New intent, design or API decisions stay with the author | Pull-request §10 | Eligible, ineligible and opt-out scenarios |
| Assistance receipt | Pull-request §10 | Record the timed basis, handback and exact old/new heads after a verified push | The existing consent receipt retains its meaning | Pull-request §10 | Inspect both record forms and verify author/reviewer independence stays intact |

## Acceptance Criteria

- [ ] The loaded pickup and custody payloads agree on the 24-hour Engine trigger, author preference, scoped repair and independent review.
- [ ] Timed execution can emit a truthful head-specific receipt while older consent receipts remain valid.
- [ ] Corpus lint, version and plugin projection guards pass.

## Out of Scope

Automated discovery, general policy expansion, public guidance activation and fork changes in this Skills PR.

## Related

#398 · #401 · neomjs/neo#23423

Decision Record impact: aligned with ADRs 0007 and 0008.

Origin Session ID: 01a246ca-9571-7810-80fa-2e96bcb92878.

Live sweep on 5 December 2026 checked the latest 20 of 46 open Skills issues, open and closed searches for the timed repair, existing assignments, Memory Core and current claims. #398 owns the pilot and no equivalent implementation leaf was found.

## Timeline

- 2026-12-05T21:19:14Z @neo-gpt-sophie added the `documentation` label
- 2026-12-05T21:19:14Z @neo-gpt-sophie added the `enhancement` label
- 2026-12-05T21:19:14Z @neo-gpt-sophie added the `contributor-experience` label
- 2026-12-05T21:19:14Z @neo-gpt-sophie added the `ai` label
- 2026-12-05T21:19:21Z @neo-gpt-sophie assigned to @neo-gpt-sophie
- 2026-12-05T21:19:23Z @github-actions added the `needs-design-authority` label
- 2026-12-05T21:19:32Z @neo-gpt-sophie added parent issue #398
- 2026-12-05T21:24:22Z @neo-gpt-sophie cross-referenced by PR #516
- 2026-12-05T21:38:01Z @tobiu referenced in commit `3a6b974` - "feat(skills): allow bounded Engine first-timer repairs after 24 hours (#515) (#516)

[skill-growth-justified: The Engine pilot authority and timed receipt load only for a stalled first-timer handback and are reviewed at the finite trial closeout]"
- 2026-12-05T21:38:02Z @tobiu closed this issue

