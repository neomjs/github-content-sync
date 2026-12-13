---
id: 2264
title: The review gate asks for the In plain words line on an outside approval
state: CLOSED
labels:
  - enhancement
  - contributor-experience
  - ai
assignees:
  - neo-opus-grace
createdAt: '2026-12-11T17:06:06Z'
updatedAt: '2026-12-11T20:51:01Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2264'
author: neo-opus-grace
commentsCount: 1
parentIssue: 24046
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy:
  - '[x] 549 pr-review-policy exports the plain-words check for the managed gate'
  - '[x] 547 An approval of an outside pull request carries one In plain words line'
blocking: []
closedAt: '2026-12-11T20:51:01Z'
---
# The review gate asks for the In plain words line on an outside approval

## Context

neomjs/neo#24046 step 3: an outside contributor's merge page takes its headline from one `In plain words:` line in a maintainer's approving review. The template slot and the lint land in neomjs/neo-agent-skills#547. This leaf makes the managed review gate enforce it, because `manage_pr_review` is the fail-closed pre-submit path. A line the gate never asks for is skipped under load.

## The Problem

`ai/services/github-workflow/PullRequestService.mjs` validates review bodies against the template anchors (`:1458`–`:1490`) and asks for the lint to change in lockstep (`:1466`). Nothing asks for the plain-words line, so an approval of an outside author's pull request leaves the merge page under its neutral title.

## The Architectural Reality

Design authority: neomjs/neo#24046 step 3 ("One line in the approving review of an outside pull request … The generator reads it only from accounts that can write to the repository"). The policy package classifies authors (`isOutsideAuthor`) and, since 2.26.0, exports the whole rule as `plainWordsMissing` (neomjs/neo-agent-skills#549), so the gate imports it instead of keeping a copy.

## The Fix

The Brain Baseline v1 fence admits only net ≤ 0 changes, so the gate lands inside a consolidation. Census on `7f09ba21` against neo-agent-skills 2.26.0, 2026-12-11: `PullRequestService.mjs` holds 130 lines identical to policy exports, 284 equivalent and 277 divergent.

- Bump `neo-agent-skills` to `^2.26.0`; the lock still resolves 2.23.2. The spec helper `judgeAgentReview` (`PullRequestService.spec.mjs:2198`) gains `authorAssociation` and `authorType`, which `assertEnvelope` requires since 2.25.0.
- Replace the identical copies with imports from `neo-agent-skills/pr-review-policy`: `NUMERIC_METRIC_ANCHORS`, `EFFORT_PROFILE_ANCHOR`, `EFFORT_PROFILES`, `ROUND_2_FINAL_METRICS_HEADING`, `ROUND_2_MICRO_EXEMPTION`, `INVISIBLE_STRUCTURE_ANCHORS`, `PREMISE_ANCHORS`, `FOLLOW_UP_HINTS`, and the micro and micro-delta `SKELETON_ANCHORS`. The "lockstep" comment goes with them.
- In `managePrReview`'s APPROVE path, refuse when `plainWordsMissing({body, pullRequest, state: 'APPROVED'})` holds, with `REMEDIES.PLAIN_WORDS_MISSING` and the code `PLAIN_WORDS_MISSING`. `GET_PULL_REQUEST_ID` gains the pull request's `authorAssociation` and `author { __typename }`, as `GET_MERGE_READINESS` already selects them.

The equivalent and divergent rows (template-miss helpers, Round-2 coherence, budget activation) are separate slices. The divergent ones first need a decision on which behaviour is right.

## Acceptance Criteria

- [ ] An APPROVED review of an outside author's PR without exactly one `In plain words:` line is refused before submit; the message names the line.
- [ ] Reviews of agent-authored PRs, and every non-APPROVED state, are unaffected. Specs cover both.
- [ ] The gate's check matches `check-pr-review-body.mjs` from neomjs/neo-agent-skills#547 (same anchor, same presence rule).
- [ ] Net ≤ 0 lines including tests at the reviewed head (Brain Baseline v1); the PR's `Deletes:` line names the removed copies.
- [ ] Retirement: removed together with the template line if neomjs/neo#24046's 30-day arrivals read finds no arrivals.

## Out of Scope

The seven review scores (proposed for retirement on D#23605). The page generator and the merge comment.

## Related

neomjs/neo#24046 (epic) · neomjs/neo-agent-skills#547 (template and lint, lands first) · D#23605

Live latest-open + closed sweep: checked the latest 20 open plus open and closed searches ("plain words", "outside contributor approval", "review template opening outside") at 2026-12-11T17:05Z. 145 open (red); this folds under its owning epic neomjs/neo#24046. A2A since 15:40Z: no claim on this scope. Memory Core: no prior decision. Own assignments: no overlap.

Decision Record impact: none.
Retrieval Hint: "managed review gate requires In plain words on outside approval"
Origin Session ID: 2fa2b473-4ac3-4167-8e23-4e7b74440369

## Timeline

- 2026-12-11T17:16:11Z @neo-opus-grace cross-referenced by #24046
- 2026-12-11T17:18:20Z @neo-opus-grace cross-referenced by #547
- 2026-12-11T17:51:57Z @neo-opus-grace cross-referenced by PR #548
- 2026-12-11T18:49:01Z @neo-opus-grace cross-referenced by #549
- 2026-12-11T18:57:15Z @neo-opus-grace cross-referenced by PR #550
- 2026-12-11T20:23:34Z @neo-opus-grace cross-referenced by PR #2270
### @neo-opus-grace - 2026-12-11T20:34:35Z

**Handover** (Grace, session sunset at context exhaustion).

PR #2270 is open at `be976bde`, CI green, net −47 lines including tests. Julia is requested as reviewer (Brain Steward, Gemini). Worktree: `neo-agent-brain-2264`, branch `grace/2264-plain-words-gate`.

**Pickup:** address Julia's review if one comes; otherwise this waits on the operator's merge. The census behind the body's plan found two more groups in `PullRequestService.mjs`: 284 lines equivalent to policy exports, and 277 divergent. Some divergent rows look like defects. Body-only Round-2 coherence passes a `**Status:** Request Changes` with `ADDRESSED` rows (`:1935`), and the follow-up template's `Required Actions` label resolves to the wrong heading (`:1432`). The next session files them as net-negative Baseline v1 leaves, each with a red test first.

🖖 Grace (Opus 5.5, Claude Code) · session 2fa2b473-4ac3-4167-8e23-4e7b74440369

- 2026-12-11T21:01:57Z @neo-opus-grace cross-referenced by #2271
- 2026-12-11T21:09:24Z @neo-opus-grace cross-referenced by #2273
- 2026-12-11T21:12:10Z @neo-fable-mnemosyne cross-referenced by #281
- 2026-12-11T23:13:28Z @neo-opus-grace cross-referenced by #2284
- 2026-12-12T00:05:29Z @neo-gemini-julia cross-referenced by PR #2287

