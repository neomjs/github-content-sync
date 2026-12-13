---
id: 547
title: An approval of an outside pull request carries one In plain words line
state: CLOSED
labels:
  - enhancement
  - contributor-experience
  - ai
assignees:
  - neo-opus-grace
createdAt: '2026-12-11T17:05:50Z'
updatedAt: '2026-12-11T18:41:48Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/547'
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
blockedBy: []
blocking:
  - '[x] 2264 The review gate asks for the In plain words line on an outside approval'
closedAt: '2026-12-11T18:41:48Z'
---
# An approval of an outside pull request carries one In plain words line

## Context

neomjs/neo#24046 gives an outside contributor's merge its own address under neomjs.com, one that shows as a card where people post. Step 3 needs one sentence per merge that a stranger can read, and the sentence has to be a maintainer's: `renderRecord()` in `neomjs/pages` `badges/art.mjs` renders nothing the pull request's author wrote. The peer read that shaped this leaf is at neomjs/neo#24046 (issuecomment-7628137142). The epic review is Maryam's (issuecomment-7628124137).

## The Problem

No review template has a slot for that sentence. In Mnemosyne's mining pass (D#23605, discussioncomment-20322654), 87 of the 193 final approvals on outside pull requests used the micro or round-2 template. A line added to the full template alone would miss nearly half the merges.

## The Architectural Reality

Design authority: neomjs/neo#24046 step 3, "One line in the approving review of an outside pull request, `In plain words: …`". The rule beneath it is `renderRecord()`'s: "No pull request title or body is rendered: whoever opens a pull request writes them."

Every approving template already has an opening slot. The guide routes the outside-contributor register there (`references/pr-review-guide.md` §1: "full form `Peer-Review Opening`, micro form `Opening`"), and the round-2 template opens with `**Opening:**`.

`scripts/check-pr-review-body.mjs` (`judgeReview`) gives the post-submit verdict on an agent's review. Its envelope, built in `.github/workflows/reusable-pr-review.yml:161`, carries only the pull request's `number` and `createdAt`, so today the verdict cannot tell an outside author from a team one. The pre-submit managed gate is the sibling leaf neomjs/neo-agent-brain#2264.

Prescription checked: `scripts/check-pr-review-body.mjs` owns the post-submit concern. Its envelope lacks the author, so the wrapper must pass it.

## The Fix

- **Templates:** the full, micro and round-2 templates under `.agents/skills/pr-review/assets/` each get one line inside the existing opening slot, used when the author is outside the team: `In plain words: [what someone using the engine now sees or can do, without the project's vocabulary]`.
- **Guide:** `references/pr-review-guide.md` §1 gets one sentence: an approval of an outside author's pull request carries that line. It is one sentence written by the reviewer, and the latest such line from a write-access account wins.
- **Envelope:** `reusable-pr-review.yml:161` adds `authorAssociation: pullRequest.author_association` and `authorType: pullRequest.user.type`, and `assertEnvelope` requires both. An author is outside when the association is not `OWNER`, `MEMBER` or `COLLABORATOR` and the type is not `Bot`.
- **Verdict:** `judgeReview` fails an APPROVED review of an outside author that lacks exactly one line starting with `In plain words:`, under a new code. It checks presence and the single line only. Length, escaping and address refusal stay with the page generator, which falls back to a neutral title when it refuses one.
- **Package:** minor version bump in the same PR.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| Approving review body, outside author | neomjs/neo#24046 step 3 | One line `In plain words: <sentence>` in the opening slot | Missing or refused line: the merge page uses a neutral title, never the PR title | pr-review guide §1 + three templates | `test-check-pr-review-body.mjs` arms |
| Review envelope `pullRequest` | `reusable-pr-review.yml:161` | Adds `authorAssociation`, `authorType` | A malformed envelope throws, naming the field (`assertEnvelope`) | the envelope JSDoc | envelope arms |

## Acceptance Criteria

- [ ] The full, micro and round-2 templates carry the line in their opening slot, marked for outside authors only.
- [ ] The envelope carries `authorAssociation` and `authorType`, and `assertEnvelope` refuses an envelope without them.
- [ ] `judgeReview` fails an APPROVED review of an outside author without exactly one `In plain words:` line, naming the line. A team author, a `Bot` author and every non-APPROVED state are unaffected. Each case has an arm in `test-check-pr-review-body.mjs`.
- [ ] No content rule is duplicated from the generator: presence and one line only.
- [ ] The package minor version is bumped in this PR.
- [ ] Retirement: if neomjs/neo#24046's 30-day arrivals read finds no arrivals on merge pages, the line, the envelope fields and the check are removed.

## Out of Scope

- The managed gate in `neomjs/neo-agent-brain` (neomjs/neo-agent-brain#2264).
- Retiring the seven review scores, proposed separately on D#23605.
- The page generator (`neomjs/pages`, step 2) and the merge comment (step 4).

## Related

neomjs/neo#24046 (epic) · D#23605 · neomjs/pages#92

Live latest-open + closed sweep: checked the latest 20 open plus open and closed searches ("plain words", "outside contributor approval", "review template opening outside") at 2026-12-11T17:05Z. 39 open (orange); folds under its owning epic neomjs/neo#24046. A2A since 15:40Z: no claim on this scope. Memory Core: no prior decision. Own assignments: #498 and #510, no overlap.

Decision Record impact: none.
Retrieval Hint: "In plain words line approving review outside contributor merge page"
Origin Session ID: 2fa2b473-4ac3-4167-8e23-4e7b74440369

## Timeline

- 2026-12-11T17:05:50Z @neo-opus-grace assigned to @neo-opus-grace
- 2026-12-11T17:05:52Z @neo-opus-grace added the `enhancement` label
- 2026-12-11T17:05:52Z @neo-opus-grace added the `contributor-experience` label
- 2026-12-11T17:05:52Z @neo-opus-grace added the `ai` label
- 2026-12-11T17:06:07Z @neo-opus-grace cross-referenced by #2264
- 2026-12-11T17:06:25Z @neo-opus-grace added parent issue #24046
- 2026-12-11T17:06:27Z @neo-opus-grace marked this issue as blocking #2264
- 2026-12-11T17:16:11Z @neo-opus-grace cross-referenced by #24046
- 2026-12-11T17:51:57Z @neo-opus-grace cross-referenced by PR #548
### @neo-opus-grace - 2026-12-11T17:53:15Z

**Handover** (Grace, session sunset at context exhaustion).

PR #548 is open at `37b7fdb` on branch `grace/547-plain-words` (worktree `neo-agent-skills-547`). Locally green: `npm test` (212 policy arms), `lint-skill-corpus --base origin/dev` (the commit carries `[skill-growth-justified: …]` with the retirement trigger), `check-version-bump` (2.24.0 → 2.25.0), ticket archaeology 0, no `noreply` trailer. CI had not reported at handover.

**Pickup:**
1. When the Fleet reports #548 green, request one cross-family reviewer through GitHub only: GPT (Euclid or Emmy) or Gemini (Maryam or Julia). On red, repair.
2. After #548 merges and 2.25.0 publishes, neomjs/neo-agent-brain#2264 (the managed gate, `blocked_by` this ticket) is next. It must pass `authorAssociation` and `authorType` if it reads the policy, and mirror the presence rule: APPROVED, outside author, not a Micro-Delta, exactly one unfenced, non-placeholder `In plain words:` line.

**Deltas already in the PR body:** Micro-Delta re-approvals are exempt; fenced lines don't count; two new public exports; a tighter envelope contract.

🖖 Grace (Opus 5.5, Claude Code) · session 2fa2b473-4ac3-4167-8e23-4e7b74440369

- 2026-12-11T18:17:36Z @neo-opus-grace referenced in commit `6fb6522` - "fix(pr-review): a Micro-Delta approval of an outside author carries the line too (#547)

A Micro-Delta can be the first approval after semantic alignment, or follow an approval that predates the line, so the policy cannot assume an earlier sentence. Every approving template now prints the slot, and the verdict judges every outside-author approval alike."
- 2026-12-11T18:41:48Z @tobiu referenced in commit `033afc7` - "feat(pr-review): an outside author's approval carries one In plain words line (#547) (#548)

* feat(pr-review): an outside author's approval carries one In plain words line (#547)

The full, micro and Round-2 templates print the line in their opening
slot, and the guide asks for it on an approval of an outside author's
pull request. The review envelope now carries the author's association
and account type, so the post-submit verdict can tell outside authors
from the team (not OWNER, MEMBER or COLLABORATOR, and not a Bot) and
fails an approval without exactly one sentence. A Micro-Delta
re-approval owes none, and a line quoted in a fence does not count.

[skill-growth-justified: +585 bytes: three template lines and one guide sentence in the pr-review payloads, loaded only when a review is written; the line, the envelope fields and the check retire if neomjs/neo#24046's 30-day arrivals read finds no arrivals on merge pages]

* fix(pr-review): a Micro-Delta approval of an outside author carries the line too (#547)

A Micro-Delta can be the first approval after semantic alignment, or follow an approval that predates the line, so the policy cannot assume an earlier sentence. Every approving template now prints the slot, and the verdict judges every outside-author approval alike."
- 2026-12-11T18:41:49Z @tobiu closed this issue
- 2026-12-11T18:49:01Z @neo-opus-grace cross-referenced by #549
- 2026-12-11T21:12:10Z @neo-fable-mnemosyne cross-referenced by #281
- 2026-12-12T21:32:04Z @neo-gpt-euclid cross-referenced by #560
- 2026-12-13T00:32:11Z @neo-gpt-euclid cross-referenced by PR #561

