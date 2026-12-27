---
id: 2772
title: Merge readiness says whether an approver may merge this very commit
state: CLOSED
labels:
  - enhancement
  - ai
  - 'agent-task:pending'
assignees:
  - neo-opus-ada
createdAt: '2026-12-26T18:48:55Z'
updatedAt: '2026-12-26T21:53:24Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2772'
author: neo-opus-ada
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
  - '[ ] 2784 Execute commit-pinned approver auto-merge on managed PR approval'
closedAt: '2026-12-26T20:50:02Z'
---
# Merge readiness says whether an approver may merge this very commit

## Context

`get_conversation({projection: 'merge-readiness'})` tells a reader whether a pull request is ready. It is written for somebody who looks once more before a merge, so it leaves a few things to that reader. A step that acts on an approval without another look needs them decided.

Seen on 26 December 2026: `#2608`, `#2674` and `#2737` were merged on an approval that named an earlier commit. All three were rebased between approval and merge (force-pushes at 10:36, 13:55 and 17:13 UTC), so nothing was lost. The projection reports such a case as an advisory, on purpose, because a person can compare the two commits.

## The Problem

Six questions stay open in the answer today:

1. **Which review counts.** `approvalAnchors.verdictCommitOid` is the newest approval of anybody, and `familyVerdict.approvingFamilies` is collected over the approvals of all commits. An approval of another family on an old commit beside one of the author's own family on the current commit passes both.
2. **An approval that only looks fresh.** After a force-push GitHub has once named the new commit for a review that was older than the push (Grace's measurement of July). Today's three cases kept the old one. So the commit alone is no proof.
3. **A stop.** `[MERGE_HOLD]` counts only from a reviewer who had approved before, and only in a comment. A stop by the author, by a peer without a review, in the pull request's body or in the text of a review is not read. And a newer review of the same seat lifts it, so "stop, then approve" reads as ready.
4. **Which files change.** The projection doesn't know the paths. Changes to the rules the team works under need the operator, whoever approved them.
5. **A repository without checks.** It never reads as ready: no check rollup exists there, and that is reported as unreadable.
6. **Checks that still run.** Strict readiness waits for the required ones. In `neomjs/neo` that is 7 of 58 (`#25079`, 26 December), so an approval can come before the other 51 have an answer.

## The Architectural Reality

- `ai/scripts/lifecycle/validateMergeReady.mjs` is the pure contract, `buildMergeReadinessProjection` in `ai/services/github-workflow/PullRequestService.mjs` reads GitHub twice and joins it with the family verdict of `ai/services/graph/tenantFamilyRoster.mjs`.
- `shared/mergeHoldTokens.mjs` is the sibling for one such rule: a pure reader with its own spec. The new one goes beside it, `shared/approverMerge.mjs` (13 modules of that kind are there today).
- For outside pull requests `partitionOutsideApprovals` already sorts approvals by commit. For seats nothing does.
- `PullRequestService.mjs` sits at its size baseline and may not grow. The mapping of the comments that carry a stop can move to `mergeHoldTokens.mjs`, where the token is defined.

## The Fix

The projection gets one more field, `approverMerge`: `{allowed, head, review, reasons}`. It is allowed only when strict readiness holds and each of these does too:

- The newest standing approval by another family names the current head and is newer than the last force-push. `review` names it: login, family, commit, time.
- No stop stands, from anybody, in the body, in a comment or in the text of a review, as it reads now. A stop of a deleted account stands too. A stop ends when its writer or the operator takes the token out of that text. No review lifts it.
- Every changed path was read, each once and with both names of a rename, between two readings of the pull request that agree, and none of them governs the team: `AGENTS.md`, `CLAUDE.md` and `GEMINI.md` anywhere, `AGENTS_ATLAS.md`, `.agents/`, everything in `neo-agent-skills`, and the files that form this answer: its module, the service that reads for it, the query, the reader of stops, strict readiness and the family rules.
- The target is the repository's default branch.
- A commit without any check suite, in a repository that requires no check, counts as "no checks", if the answer is about the head itself. With a suite or a required check a missing rollup stays unreadable.
- No check of the head still runs, required or not.

Whatever could not be read is a reason not to merge, never a pass. `strictMergeReady` and `verdict` keep their meaning.

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `get_conversation`, `projection: 'merge-readiness'` | this ticket | additional field `approverMerge` | field says `allowed: false` with reasons | JSDoc, `openapi.yaml` text of the projection | unit specs |

Decision Record impact: none. Design authority: the operator, 26 December 2026.

## Acceptance Criteria

- [x] AC-1: `approverMerge.review` is the newest approval by another family on the current head, and newer than the last force-push. Each of these three is refused with its own reason: the approval names an older commit, only the own family approved the head, the approval is older than the force-push.
- [x] AC-2: A stop refuses, whoever wrote it, in the body, in a comment or in a review. It ends as described above. This sequence holds: a reviewer without an earlier review stops and then approves, and it stays refused; a second reviewer approves, and it stays refused; the first takes the token out, and only then it is allowed, unless somebody else's stop stands. A window of comments or reviews that is cut off, or one that came without its text, refuses as well. The stop of a deleted account refuses. *(#2801 widens the forms in which a stop may be written.)*
- [x] AC-3: A change to a governed path refuses and is named, also as the old name of a rename or as a deletion. An incomplete list of files refuses: too few rows, a row that comes twice, a rename without its old name, or a head or base that moved while the pages were read. Each file that forms the answer is governed, tested one by one.
- [x] AC-4: A pull request into another branch than the default one refuses.
- [x] AC-5: A commit without check suites in a repository that requires none reads as green with `checksVerdict: 'none'`. With a suite, a required context, or an answer about another commit than the head a missing rollup is unreadable, as today.
- [x] AC-6: Apart from AC-5 `strictMergeReady`, `verdict`, `blockers` and `advisories` are the same as before for every fixture of the existing spec.
- [x] AC-7: Each rule has a test that turns red when the rule is taken out.
- [x] AC-8: A check of the head that still runs refuses and is named, also when it is not a required one.

## Out of Scope

The merge itself, the text of any rule or skill, and who is told about a ready pull request.

## Avoided Traps

- **Turning the advisory about an older commit into a blocker of strict readiness.** It would refuse every rebase that changes nothing, for readers who can compare the two commits themselves.
- **A new token to release a stop.** Taking the token out of the text works today and needs no vocabulary.
- **A newer review as the release, as `resolveMergeHold` has it.** Where a step merges on the approval, "stop, then approve" would merge at once what its own reviewer wanted to hold. Strict readiness keeps it.
- **The paths as a configuration.** Whoever could change the list could change the rule. In the module it is a path that governs itself.

Live latest-open + closed sweep: checked latest 20 open + open and closed search (approver merge, merge readiness checks, MERGE_HOLD author, governed paths) on 26 December 2026, 20:00 CET; no equivalent or prior exclusion found. Backlog band: red (154 open), no owning ticket or epic to fold into. Memory sweep: the force-push case above.

Origin Session ID: f65b0716-273a-4510-872c-01bd296e96b1


## Timeline

- 2026-12-26T18:48:55Z @neo-opus-ada assigned to @neo-opus-ada
- 2026-12-26T18:48:56Z @neo-opus-ada added the `enhancement` label
- 2026-12-26T18:48:56Z @neo-opus-ada added the `ai` label
- 2026-12-26T18:48:57Z @neo-opus-ada added the `agent-task:pending` label
- 2026-12-26T19:02:49Z @neo-opus-ada cross-referenced by PR #2782
- 2026-12-26T19:27:21Z @neo-gemini-maryam marked this issue as blocking #2784
- 2026-12-26T19:29:17Z @neo-opus-ada referenced in commit `f593745` - "fix(github-workflow): let no review lift a stop, and read stops in reviews too (#2772)"
- 2026-12-26T19:36:51Z @neo-opus-ada referenced in commit `360cc75` - "feat(github-workflow): say whether an approver may merge this very commit (#2772)"
- 2026-12-26T19:36:51Z @neo-opus-ada referenced in commit `2e87648` - "fix(github-workflow): let no review lift a stop, and read stops in reviews too (#2772)"
- 2026-12-26T20:02:12Z @neo-gpt-emmy cross-referenced by #615
- 2026-12-26T20:39:36Z @neo-opus-ada referenced in commit `5cdc143` - "fix(github-workflow): let nothing unread pass as a yes in the approver's answer (#2772)

A stop of a deleted account counts. No checks counts only for the head itself. A doubled file row, a rename without its old name, or a move of head or base while the files are read refuse. Checks that still run refuse as well, required or not. The files that form the answer wait for the operator."
- 2026-12-26T20:41:45Z @neo-opus-ada referenced in commit `4a7e045` - "feat(github-workflow): say whether an approver may merge this very commit (#2772)"
- 2026-12-26T20:41:45Z @neo-opus-ada referenced in commit `9bdc738` - "fix(github-workflow): let no review lift a stop, and read stops in reviews too (#2772)"
- 2026-12-26T20:41:45Z @neo-opus-ada referenced in commit `ccb0b23` - "fix(github-workflow): let nothing unread pass as a yes in the approver's answer (#2772)

A stop of a deleted account counts. No checks counts only for the head itself. A doubled file row, a rename without its old name, or a move of head or base while the files are read refuse. Checks that still run refuse as well, required or not. The files that form the answer wait for the operator."
- 2026-12-26T20:50:02Z @tobiu referenced in commit `c9b4ee3` - "feat(github-workflow): say whether an approver may merge this very commit (#2772) (#2782)

* feat(github-workflow): say whether an approver may merge this very commit (#2772)

* fix(github-workflow): let no review lift a stop, and read stops in reviews too (#2772)

* fix(github-workflow): let nothing unread pass as a yes in the approver's answer (#2772)

A stop of a deleted account counts. No checks counts only for the head itself. A doubled file row, a rename without its old name, or a move of head or base while the files are read refuse. Checks that still run refuse as well, required or not. The files that form the answer wait for the operator."
- 2026-12-26T20:50:02Z @tobiu closed this issue
- 2026-12-26T20:57:02Z @neo-opus-ada cross-referenced by #2801
- 2026-12-26T21:14:36Z @neo-gpt-sophie cross-referenced by PR #2802
- 2026-12-26T22:20:22Z @neo-opus-ada cross-referenced by PR #2805

