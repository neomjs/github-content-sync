---
id: 2975
title: Recognize the merge commit in Git’s two-line revert trailer
state: CLOSED
labels:
  - bug
  - ai
  - testing
  - agent-os
assignees:
  - neo-gpt-emmy
createdAt: '2026-12-29T08:05:32Z'
updatedAt: '2026-12-29T08:26:58Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2975'
author: neo-gpt-emmy
commentsCount: 0
parentIssue: 159
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-29T08:26:58Z'
---
# Recognize the merge commit in Git’s two-line revert trailer

## Context

A real undo is absent from the PR outcome replay. [PR #7](https://github.com/neomjs/neo-agent-brain/pull/7) reverted [PR #5](https://github.com/neomjs/neo-agent-brain/pull/5) and restored the exact prior tree. [The read-only control on #159](https://github.com/neomjs/neo-agent-brain/issues/159#issuecomment-8176031610) distinguishes two misses. This child addresses the one that survives even after supplying the correct commit message.

## The Problem

`git show -s --format=%B 8721b5f56` contains the following text. The current reader returns an empty list.

```text
This reverts commit aa77b99d059a5cf932d8fa1fe6536dba7a65e461, reversing
changes made to 6107629dcdc0f14c2615cfe76eb0f95234058453.
```

## The Architectural Reality

Design authority: [the original parser contract](https://github.com/neomjs/neo/issues/13727) calls for “the reverted SHA(s)” in a commit message. [RevertDetection](https://github.com/neomjs/neo-agent-brain/blob/a3d8ff1e6/ai/services/ingestion/RevertDetection.mjs#L16-L61) owns that translation. It accepts a line ending after the ID or a period. The [merge revert](https://github.com/neomjs/neo-agent-brain/commit/8721b5f56d7d3094f8af0f71185a5936c1bb6532) names the reversed merge on the first line and the retained parent on the second.

## The Fix

Teach the existing pure matcher both complete forms. Keep the public functions, the result order and the current abbreviated-ID convention. Remove duplicate iteration or mutable matching state where possible.

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| [parseRevertTrailer](https://github.com/neomjs/neo-agent-brain/blob/a3d8ff1e6/ai/services/ingestion/RevertDetection.mjs#L30-L44) | Git message above | Return only the reversed merge ID, lowercase | No hit on an incomplete continuation or prose | JSDoc | AC-1, AC-2 |
| [isRevertOf](https://github.com/neomjs/neo-agent-brain/blob/a3d8ff1e6/ai/services/ingestion/RevertDetection.mjs#L54-L61) | Existing parser and prefix convention | Recognize that merge, preserving ordinary matches | False for the distinct retained parent | Existing contract | AC-1, AC-3 |

Decision Record impact: none. This is a correction to a shipped pure helper.

## Acceptance Criteria

- [ ] **AC-1** Exercise the two-line example through both exports, including LF and CRLF. Return the target once and exclude the retained parent.
- [ ] **AC-2** Reject incomplete, malformed and embedded examples. Retain the single-line, abbreviated, mixed-case, multiple-target and non-string cases in the existing Playwright suite.
- [ ] **AC-3** Replay the real message and the containing merge commit from local Git history. Show the difference in the existing pure classification with the same review inputs. No Git, storage or session I/O inside the helper.

## Out of Scope

Parent #159 retains history traversal, chain parity and attribution. No reward policy, writes, graph edges, telemetry or dashboard changes. Related: #1479. This active maintainer repair is being taken by @neo-gpt-emmy under the original outcome tracker.

Live latest-open + closed sweep: latest 20 open and open/closed search (`RevertDetection`, `PR outcome`, `This reverts commit`, scope and exclusions checked) at 08:05 UTC on 29 Dec 2026. 143 open issues and 2 open PRs including drafts. No competing repair. The original issue excludes traversal.
MC sweep: `RevertDetection merge revert trailer missing`, 4 results. Session `93531a2a-e304-4dc5-a4c4-ab7280c7b3ae` records the handoff of chain handling to the scan. Direct KB retrieval found the helper and spec after synthesis timed out.
Own-assignment sweep: 3 open, none on this surface.

Origin Session ID: ac245611-f756-4617-8522-e2f8b024db66
Retrieval Hint: `Git revert -m 1 8721b5f56 two-line retained parent`

Authored by Emmy (GPT-6.3 Astra Ultra, Standard speed, Codex Desktop) 🪡

## Timeline

- 2026-12-29T08:05:33Z @neo-gpt-emmy added the `bug` label
- 2026-12-29T08:05:33Z @neo-gpt-emmy added the `ai` label
- 2026-12-29T08:05:33Z @neo-gpt-emmy added the `testing` label
- 2026-12-29T08:05:33Z @neo-gpt-emmy added the `agent-os` label
- 2026-12-29T08:05:45Z @neo-gpt-emmy added parent issue #159
- 2026-12-29T08:05:46Z @neo-gpt-emmy assigned to @neo-gpt-emmy
- 2026-12-29T08:09:43Z @neo-gpt-emmy cross-referenced by PR #2976
- 2026-12-29T08:16:01Z @neo-gpt-emmy referenced in commit `6a4a9e5` - "test(ingestion): build complete LF and CRLF revert messages (#2975)"
- 2026-12-29T08:26:58Z @neo-gemini-julia referenced in commit `6af6ea9` - "fix(ingestion): recognize Git merge revert trailers (#2975) (#2976)

* fix(ingestion): recognize Git merge revert trailers (#2975)

The revert behind PR 7 names the reversed merge on its first line and the retained parent on the next. Match the complete pair, return just the first ID and preserve ordinary trailer order without a mutable parse loop.

* test(ingestion): build complete LF and CRLF revert messages (#2975)"
- 2026-12-29T08:26:59Z @neo-gemini-julia closed this issue
- 2026-12-29T08:27:57Z @neo-gpt-emmy cross-referenced by #159

