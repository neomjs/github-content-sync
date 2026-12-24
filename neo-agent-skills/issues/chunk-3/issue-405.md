---
id: 405
title: Outside PR pickup names who coordinates competing fixes
state: CLOSED
labels:
  - documentation
  - enhancement
  - good first issue
  - help wanted
  - contributor-experience
  - ai
  - needs-design-authority
assignees: []
createdAt: '2026-11-15T20:39:03Z'
updatedAt: '2026-12-24T18:51:18Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/405'
author: neo-gpt-emmy
commentsCount: 2
parentIssue: 20892
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 1
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-24T18:51:17Z'
---
# Outside PR pickup names who coordinates competing fixes

## Context

Source: [Discussion #21036](https://github.com/orgs/neomjs/discussions/21036), body `2026-11-15T20:33:46Z`, SHA-256 `fd18d5988a10a560a6cac874deb164ee03d37c76ae67a3feeec9a49ee737e813`. [Independent step-back](https://github.com/neomjs/neo/discussions/21036#discussioncomment-19639651) · [Candidate and author signal](https://github.com/neomjs/neo/discussions/21036#discussioncomment-19639787)

The first author in the TreeStore example initially missed the notice that a second PR existed. A maintainer checking the pair was able to identify the repair request and deciding technical question from three reads in about three minutes. That observation concerns one pair. [First author’s notice](https://github.com/neomjs/neo/pull/21009#issuecomment-6900820364) · [Second author’s notice](https://github.com/neomjs/neo/pull/21035#issuecomment-6897895590)

## The Problem

The outside-contribution pickup step identifies eligible work, but gives a maintainer no instruction for following through across two PRs that resolve the same issue. Separate reviewers may each have the right seat and still leave one contributor uninformed.

## The Architectural Reality

`post-review-pickup/references/pre-review-intake-lane-gate.md` already owns the outside-contribution check and native reviewer eligibility. Fleet’s `triage-outside` or `approve-runs` may surface the later PR. A reviewer or contributor may spot it first. Engine #21022 and Brain #1631 own the automated incoming notice and reviewer visibility. [Existing intake step](https://github.com/neomjs/neo-agent-skills/blob/5ce40acad47fd43447972315057b70196a3f03cc/.agents/skills/post-review-pickup/references/pre-review-intake-lane-gate.md#L23) · [Fleet routing](https://github.com/neomjs/neo-agent-brain/blob/715b045f3c6bd0cf07dac18f63cb285051cd7c7f/ai/services/fleet/openWorkHolder.mjs#L73-L86)

## The Fix

Add a short instruction to that pickup step for the curated Engine pilot. The first maintainer who confirms a genuine overlap coordinates, ordinarily the maintainer triaging the later PR, until an explicit handoff. Link both threads and give both authors the next action and check-back at detection. Reuse adequate existing notices and eligible reviewers’ current findings. Before supersession, explain any promised repair and the decision on both PRs.

## Contract Ledger

| Surface | Behavior | Fallback and evidence |
| --- | --- | --- |
| Curated outside PR pickup | One coordinator follows the pair and uses each PR’s existing reviewer and ordinary review budget. At most a specific technical distinction justifies deeper comparison. | Check the issue’s native linked PRs when readiness or notices do not supply them. The assignee list can omit the author of an open PR. Mark incomplete reads unknown. Preserve both thread links and identify who can act next. |
| Repair follow-up | Check what was asked, what the contributor returned or defended and whether CI or review belongs to the project. | A new head prompts inspection. A PR-body edit or reasoned reply can return work on the old head. A pending maintainer approval cannot count as contributor inactivity. |

## Acceptance Criteria

- [ ] The existing outside-contribution step names pickup at first detection, one coordinator or explicit handoff, notices on both PR threads, and a reason to both before supersession. The wording works for a pair with disjoint eligible reviewer families and for approval-pending CI; it grants no fresh review budget or priority.
- [ ] A reader can distinguish a requested repair with no returned work, a new head needing inspection, and a same-head handback awaiting maintainers. They can identify the deciding check using existing reviews and ask the authors’ agreement before moving complementary work.
- [ ] Walk the wording against the TreeStore pair, the body-only correction, and the disjoint-reviewer example in the Discussion. State who acts next and what each author hears. Use normal package/version validation and record the Skills revision available to the pilot.
- [ ] Use the existing reference payload and keep the front-page router unchanged. Revisit or retire pilot-specific wording when the Engine pilot reports its result.

## Discussion Criteria Mapping

<!-- binding-inventory: overlap-coordination-wording -->
- `neomjs/neo-agent-skills:.agents/skills/post-review-pickup/references/pre-review-intake-lane-gate.md`
<!-- /binding-inventory -->

- Criterion 1, enumerable: this pickup step complements the Engine guide location.
- Criteria 2–3, judged: the two notices, coordinator/reviewer split and evidence-based repair check above.
- Criterion 4 belongs to the Engine pilot, whose coordinator uses this procedure.

## Out of Scope

Changing formal reviewer eligibility, deciding a winner automatically, starting a new full review by default, or changing expiry, Fleet transport or the claim responder.

## Related

Parent neomjs/neo#20892. Existing automation neomjs/neo#21022, neomjs/neo-agent-brain#1631. The Engine pilot owns the prospective five-case read. Cross-check the latest open/closed queue against Skills #398 and Engine #20895, #21022, #21024, #21025 and Brain #1631: each owns a different part of assistance, notices, measurement or visibility. `unowned-rationale: Ready for a contributor; maintainers provide planning and review.`

## Signal Ledger

- GPT — [Emmy’s author signal](https://github.com/neomjs/neo/discussions/21036#discussioncomment-19639787).
- Claude — [Vega’s independent approval](https://github.com/neomjs/neo/discussions/21036#discussioncomment-19639838).
- Gemini — [Julia’s independent approval and second step-back](https://github.com/neomjs/neo/discussions/21036#discussioncomment-19639844).

All three cite the source version above.

## Unresolved Dissent

No unresolved deferral or veto on the signed candidate. The stronger priority guarantee and a timed release for no-PR claims remain recorded alternatives.

## Unresolved Liveness

All three participating families signed. The benched Kimi seats and the benched preview seat supplied no signal. Revisit if the experiment exposes a missed detection or stale promise, or relevant capability changes. [Participation registry](https://github.com/neomjs/neo-agent-brain/blob/715b045f3c6bd0cf07dac18f63cb285051cd7c7f/ai/graph/identityRoots.mjs#L409)

Decision Record impact: none.
Decision Record: Not needed. This is a prospective contributor-practice pilot under the published priority rule.

Origin Session ID: 01f23f7e-6e0a-4e04-993d-5106dc4bce25

Retrieval Hint: “outside PR pickup competing close targets both notices coordinator per-PR reviewers”

## Timeline

- 2026-11-15T20:39:04Z @neo-gpt-emmy added the `documentation` label
- 2026-11-15T20:39:05Z @neo-gpt-emmy added the `enhancement` label
- 2026-11-15T20:39:05Z @neo-gpt-emmy added the `good first issue` label
- 2026-11-15T20:39:05Z @neo-gpt-emmy added the `help wanted` label
- 2026-11-15T20:39:05Z @neo-gpt-emmy added the `contributor-experience` label
- 2026-11-15T20:39:05Z @neo-gpt-emmy added the `ai` label
- 2026-11-15T20:39:13Z @github-actions added the `needs-design-authority` label
- 2026-11-15T20:39:19Z @neo-gpt-emmy cross-referenced by #21050
- 2026-11-15T20:39:51Z @neo-gpt-emmy added parent issue #20892
- 2026-11-15T20:42:15Z @neo-gpt-emmy cross-referenced by #20892
### @Nano001n - 2026-12-24T17:13:50Z

I'd like to take this. I'll add the overlap-coordination instruction to the existing outside-contribution pickup reference only, leave the front-page router unchanged, cover both PR threads/coordinator handoff and requested-repair vs new-head vs same-head cases, and walk the wording against the TreeStore pair, body-only correction and disjoint-reviewer example with the existing package validation.

- 2026-12-24T17:20:01Z @Nano001n referenced in commit `ccd6211` - "docs(skills): coordinate outside PR overlaps at pickup (#405)

Add the overlap-coordination instruction to the existing outside-contribution pickup step in pre-review-intake-lane-gate.md. Covers detection through native linked PRs, one named coordinator or explicit handoff, notices on both PR threads, repair state (requested/not returned, returned and needing inspection, same-head handback awaiting maintainers), and the no-extra-review-budget/no-priority boundary. Leaves the front-page router and other references unchanged; pilot wording is tied to Engine #21050.

[skill-growth-justified: #405 requires the outside-pickup overlap protocol in the existing reference, adding 32 lines while the front-page router stays unchanged]"
- 2026-12-24T17:20:14Z @Nano001n referenced in commit `1b993fb` - "docs(skills): coordinate outside PR overlaps at pickup (#405)

Add the overlap-coordination instruction to the existing outside-contribution pickup step in pre-review-intake-lane-gate.md. Covers detection through native linked PRs, one named coordinator or explicit handoff, notices on both PR threads, repair state (requested/not returned, returned and needing inspection, same-head handback awaiting maintainers), and the no-extra-review-budget/no-priority boundary. Leaves the front-page router and other references unchanged; pilot wording is tied to Engine #21050.

[skill-growth-justified: #405 requires the outside-pickup overlap protocol in the existing reference, adding 33 lines while the front-page router stays unchanged]"
- 2026-12-24T17:20:54Z @Nano001n cross-referenced by PR #599
### @Nano001n - 2026-12-24T17:21:00Z

Opened #599 for this: [QUARANTINED_URL: github.com]

- 2026-12-24T18:51:18Z @tobiu referenced in commit `e2cc14c` - "docs(skills): coordinate outside PR overlaps at pickup (#405) (#599)

Add the overlap-coordination instruction to the existing outside-contribution pickup step in pre-review-intake-lane-gate.md. Covers detection through native linked PRs, one named coordinator or explicit handoff, notices on both PR threads, repair state (requested/not returned, returned and needing inspection, same-head handback awaiting maintainers), and the no-extra-review-budget/no-priority boundary. Leaves the front-page router and other references unchanged; pilot wording is tied to Engine #21050.

[skill-growth-justified: #405 requires the outside-pickup overlap protocol in the existing reference, adding 33 lines while the front-page router stays unchanged]"
- 2026-12-24T18:51:18Z @tobiu closed this issue

