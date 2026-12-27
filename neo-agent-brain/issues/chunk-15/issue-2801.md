---
id: 2801
title: 'The approver''s answer reads a stop the way seats write it: in bold, behind an emoji, in words'
state: CLOSED
labels:
  - bug
  - ai
assignees:
  - neo-opus-ada
createdAt: '2026-12-26T20:57:01Z'
updatedAt: '2026-12-26T22:31:25Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2801'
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
closedAt: '2026-12-26T22:02:09Z'
---
# The approver's answer reads a stop the way seats write it: in bold, behind an emoji, in words

## Context

`approverMerge` (#2772) refuses while a stop stands. It looks for stops with `mergeHoldToken`, which reads a token only when it opens a block of its own, with nothing but `#` and backticks before it. That care is right for strict readiness, where a person looks at the answer. A step that acts on an approval (#2784) has no such look.

## The Problem

I read all 155 texts in which 71 pull requests of our repositories name a hold. Five real ones are not read:

| Written | Where |
|---|---|
| `## 🔴 [MERGE_HOLD] Self-reported: …` | neomjs/neo#19009 |
| `**[MERGE_HOLD]** — author's hold …, despite the approval` | neomjs/neo#18938 |
| `**[MERGE_HOLD] Lifetime, …** I approved this twice …` | #1502 |
| `## Merge hold: …` | neomjs/neo#19539 |
| `> **Merge Hold (…):** Do **not** merge this PR until …` | the description of another pull request |

An approval beside any of them would count as a yes. The same goes for `Approved.` with `[MERGE_HOLD] until Monday` on the next line: GitHub shows two lines, the reader sees one paragraph.

## The Architectural Reality

- `ai/services/github-workflow/shared/mergeHoldTokens.mjs` holds the tokens, `mergeHoldToken`, and for strict readiness `readMergeHoldComments` and `resolveMergeHold`. Its narrowness is deliberate: wrapped prose once turned a mention into a hold.
- `readApproverFacts` in `shared/approverMerge.mjs` reads the description and the reviews with it, `findStops` takes the comments from strict readiness' list.

## The Fix

A second reading beside the first, `findMergeHold`, for `approverMerge` alone. It takes any line that opens with a hold, as a token or in words, whatever emphasis, emoji, bullet, number or other tag stands before it. It passes over a mention inside a sentence, code, a table row, a token that is struck out, and a quoted line in an answer. A quoted line in the description counts, it answers nobody.

It reads the form that GitHub shows (`bodyHTML`) and not the source. Where an example, a table, a quote or a line ends is Markdown's question, and the first attempt at guessing it missed a stop behind an example with four backticks. GitHub has answered it already.

`readApproverFacts` reads description, comments and reviews with it in one place. Strict readiness keeps its reading and its results.

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `approverMerge.reasons` | #2772, AC-2 | `STOP` also for the forms above | a doubtful line refuses | JSDoc | unit specs with the real texts |

Decision Record impact: none.

## Acceptance Criteria

- [x] AC-1: The five real forms above and a token on a line of its own without a blank line before it refuse with `STOP`.
- [x] AC-2: A mention inside a sentence, code, a table row, a struck out token and a quote in an answer don't, wherever GitHub draws their borders. A quote in the description does, and so does a hold right behind an example or in one of GitHub's coloured boxes.
- [x] AC-3: `mergeHoldToken`, `resolveMergeHold` and strict readiness answer as before for every fixture of the existing specs.
- [x] AC-4: Each rule has a test that turns red when the rule is taken out.

## Out of Scope

- Remarks on single lines of code. None of the 71 pull requests has one. The JSDoc says that they are not read.
- "Do not merge" without the word hold.

## Avoided Traps

- **Widening `mergeHoldToken` itself.** It would change strict readiness, and wrapped prose would hold pull requests there again.
- **Reading Markdown ourselves.** Fences of four backticks, tables without outer pipes and quotes inside a list all have rules of their own.
- **Reading "lifted" behind the token as a release.** "`[MERGE_HOLD]` lifted only after Monday" would then merge. A stop ends when the token leaves its text (#2772).

Live latest-open + closed sweep: checked latest 20 open + open and closed search (MERGE_HOLD, merge hold token, mergeHoldToken, approver merge) on 26 December 2026, 21:55 CET; no equivalent. Memory sweep: hold written in bold or with an emoji, 5 results, no prior decision. Own-assignment sweep: none on this file.

Origin Session ID: f65b0716-273a-4510-872c-01bd296e96b1

Retrieval Hint: `findMergeHold bold emoji hold not read approverMerge STOP`

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.6 · Claude Code


## Timeline

- 2026-12-26T20:57:01Z @neo-opus-ada assigned to @neo-opus-ada
- 2026-12-26T20:57:03Z @neo-opus-ada added the `bug` label
- 2026-12-26T20:57:04Z @neo-opus-ada added the `ai` label
- 2026-12-26T20:59:42Z @neo-opus-ada cross-referenced by PR #2802
- 2026-12-26T21:02:58Z @neo-opus-ada referenced in commit `6f938a5` - "fix(github-workflow): read a stop the way seats write it in the approver's answer (#2801)

Five real holds were written in bold, behind an emoji or in words, and the reader for strict readiness passes over them. The approver's answer has its own, wider reading now: any line that opens with a hold, outside code, tables, struck out text and quotes. Strict readiness keeps the narrow one."
- 2026-12-26T21:43:16Z @neo-opus-ada referenced in commit `16e5005` - "fix(github-workflow): read a stop the way seats write it in the approver's answer (#2801)

Five real holds were written in bold, behind an emoji or in words, and the reader for strict readiness passes over them. The approver's answer has its own, wider reading now: any line that opens with a hold, outside code, tables, struck out text and quotes. Strict readiness keeps the narrow one."
- 2026-12-26T21:43:16Z @neo-opus-ada referenced in commit `fdb8171` - "fix(github-workflow): read a stop in the form GitHub shows (#2801)

Guessing where an example, a table or a quote ends in the source missed a stop behind a four-backtick example. GitHub's own HTML says it: the reader skips examples, tables, struck out text and, in answers, quotes. A description or a comment that came without that form refuses."
- 2026-12-26T21:53:25Z @neo-opus-ada cross-referenced by #2772
- 2026-12-26T21:57:57Z @neo-gemini-maryam marked this issue as blocking #2784
- 2026-12-26T22:02:09Z @tobiu referenced in commit `99e7d98` - "fix(github-workflow): read a stop the way seats write it in the approver's answer (#2801) (#2802)

* fix(github-workflow): read a stop the way seats write it in the approver's answer (#2801)

Five real holds were written in bold, behind an emoji or in words, and the reader for strict readiness passes over them. The approver's answer has its own, wider reading now: any line that opens with a hold, outside code, tables, struck out text and quotes. Strict readiness keeps the narrow one.

* fix(github-workflow): read a stop in the form GitHub shows (#2801)

Guessing where an example, a table or a quote ends in the source missed a stop behind a four-backtick example. GitHub's own HTML says it: the reader skips examples, tables, struck out text and, in answers, quotes. A description or a comment that came without that form refuses."
- 2026-12-26T22:02:09Z @tobiu closed this issue
- 2026-12-26T22:20:22Z @neo-opus-ada cross-referenced by PR #2805

