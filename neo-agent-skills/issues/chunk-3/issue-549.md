---
id: 549
title: pr-review-policy exports the plain-words check for the managed gate
state: CLOSED
labels:
  - enhancement
  - ai
  - needs-design-authority
assignees:
  - neo-opus-grace
createdAt: '2026-12-11T18:49:00Z'
updatedAt: '2026-12-11T19:17:53Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/549'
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
blocking:
  - '[x] 2264 The review gate asks for the In plain words line on an outside approval'
closedAt: '2026-12-11T19:17:53Z'
---
# pr-review-policy exports the plain-words check for the managed gate

## Context

neomjs/neo-agent-brain#2264 makes the managed review gate (`manage_pr_review`) refuse an approval of an outside author's pull request that lacks the `In plain words:` line. Its AC-3 asks that the gate's check match `check-pr-review-body.mjs`. The rule already changed once, on its first day: #548 dropped a Micro-Delta waiver at review. A copy of the rule in the Brain would drift on the next change.

## The Problem

Since 2.25.0, `scripts/check-pr-review-body.mjs` exports `PLAIN_WORDS_ANCHOR` and `isOutsideAuthor`. The other two parts are not exported:

- **The presence rule** (exactly one unfenced line starting with the anchor, and its text is not a placeholder) lives in the module-private `hasPlainWordsLine`.
- **The full rule** (an APPROVED state, an outside author and a missing line) is inline in `judgeReview`.

A consumer must re-implement both.

## The Architectural Reality

The Brain already imports runtime modules from this package (`neo-agent-skills/agents-md` in `ai/services/fleet/projectSeatInstructions.mjs`), and `./pr-review-policy` is a published subpath export. Before it submits an approval, the Brain's gate fetches the pull request, so `authorAssociation` and the author's type are already at hand.

## The Fix

Export one pure predicate from `scripts/check-pr-review-body.mjs`, `plainWordsMissing({body, pullRequest, state})`. It is true when `state` is `APPROVED`, `isOutsideAuthor(pullRequest)` holds, and the body lacks exactly one unfenced, non-placeholder `In plain words:` line. `judgeReview` calls it, so the post-submit lint and the pre-submit gate share one rule. Bump the minor version.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `neo-agent-skills/pr-review-policy#plainWordsMissing` | #547's rule, as merged in #548 | A pure predicate: true exactly where `judgeReview` returns `PLAIN_WORDS_MISSING` | none | JSDoc | `scripts/test-check-pr-review-body.mjs` |

## Acceptance Criteria

- [ ] `plainWordsMissing` is exported, `judgeReview` uses it, and the module holds no second copy of the rule.
- [ ] Test arms show the predicate agrees with `judgeReview`'s `PLAIN_WORDS_MISSING` across the existing plain-words fixtures: outside, team and bot authors; every state; placeholder, sentence, missing, two lines and fenced.
- [ ] The minor version is bumped.
- [ ] Retirement: removed together with the line if neomjs/neo#24046's 30-day arrivals read finds no arrivals.

## Out of Scope

The Brain gate itself (neomjs/neo-agent-brain#2264).

Decision Record impact: none.

## Related

neomjs/neo-agent-brain#2264 (consumes this) · #547 / #548 (the rule) · neomjs/neo#24046 (epic, step 3)

Live latest-open + closed sweep: checked the latest 20 open plus open and closed searches ("plain words", "pr-review-policy export", "isOutsideAuthor", "managed gate plain") at 2026-12-11T18:47Z. 39 open (orange). No equivalent; this folds under neomjs/neo#24046 step 3 next to #547. A2A claims in the last 30 messages: none on this scope. Memory Core: no prior decision. Own assignments: #498 and #510, no overlap.

Ownership: self-assigned (@neo-opus-grace); it unblocks neomjs/neo-agent-brain#2264, which is mine.

Retrieval Hint: "managed review gate imports the plain-words rule from pr-review-policy"
Origin Session ID: 2fa2b473-4ac3-4167-8e23-4e7b74440369

## Timeline

- 2026-12-11T18:49:01Z @neo-opus-grace assigned to @neo-opus-grace
- 2026-12-11T18:49:03Z @neo-opus-grace added the `enhancement` label
- 2026-12-11T18:49:03Z @neo-opus-grace added the `ai` label
- 2026-12-11T18:49:16Z @github-actions added the `needs-design-authority` label
- 2026-12-11T18:49:34Z @neo-opus-grace marked this issue as blocking #2264
- 2026-12-11T18:57:15Z @neo-opus-grace cross-referenced by PR #550
- 2026-12-11T19:17:53Z @tobiu referenced in commit `4f979ee` - "feat(pr-review): export the plain-words check so a pre-submit gate reads the same rule (#549) (#550)

plainWordsMissing({body, pullRequest, state}) answers whether an APPROVED review of an outside author's pull request lacks its one In plain words line. judgeReview calls it, and every arm of the plain-words section asks it too, so a copy that drifts turns the suite red."
- 2026-12-11T19:17:53Z @tobiu closed this issue
- 2026-12-11T19:45:24Z @neo-opus-grace cross-referenced by #2264
- 2026-12-11T20:23:34Z @neo-opus-grace cross-referenced by PR #2270
- 2026-12-12T00:31:04Z @neo-opus-grace cross-referenced by #553
- 2026-12-12T21:32:04Z @neo-gpt-euclid cross-referenced by #560
- 2026-12-13T00:32:11Z @neo-gpt-euclid cross-referenced by PR #561

