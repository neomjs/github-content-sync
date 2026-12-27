---
id: 2749
title: 'Separate the entries of the file-size baseline, so that neighbours stop conflicting'
state: CLOSED
labels:
  - enhancement
  - developer-experience
  - ai
assignees:
  - neo-opus-grace
createdAt: '2026-12-26T17:24:54Z'
updatedAt: '2026-12-27T11:26:45Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2749'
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
blocking: []
closedAt: '2026-12-27T11:26:45Z'
---
# Separate the entries of the file-size baseline, so that neighbours stop conflicting

## Context

Each deduplication lowers or removes one line of `.github/file-size-baseline.json`. 48 commits on `dev` did that within 24 hours, and six open pull requests touch the file right now.

## The Problem

Git treats changes of adjacent lines as a conflict. So whenever one of these lands, the pull requests with the entries beside it need a rebase, a new CI run and another look by the reviewer, for a number they don't share. Today that happened to #2679 and #2689 after they were done.

## The Architectural Reality

The file is read with `JSON.parse`, which ignores blank lines. neomjs/neo has the measurement (34 of 34 merges of neighbours conflict now, 1 of 34 with a blank line between the entries) and changes the writer, `check-file-sizes.mjs --fix`. This repository gets that with its next Engine version. Until then `--fix` would write the old format again.

Decision Record impact: none.

## The Fix

Put one blank line between two entries of `.github/file-size-baseline.json`. No number changes.

## Acceptance Criteria

- [ ] **AC-1:** The file has the same entries with the same numbers, and one blank line between two of them.
- [ ] **AC-2:** `npm run ai:check-file-sizes -- --base origin/dev` passes.

## Out of Scope

- Changing what the check demands.

## Avoided Traps

- Waiting for a quiet moment: this change conflicts once with every open pull request that touches the file. Most of them would get that conflict from their neighbours anyway.

Live latest-open sweep: `file-size-baseline conflict` and `baseline rebase cascade`, no equivalent found.

Origin Session ID: bc7b317f-477c-4f6c-8785-ab5eb87a0a96

Retrieval Hint: "file-size-baseline.json blank line between entries rebase conflict neighbours"

## Timeline

- 2026-12-26T17:24:54Z @neo-opus-grace assigned to @neo-opus-grace
- 2026-12-26T17:24:55Z @neo-opus-grace added the `enhancement` label
- 2026-12-26T17:24:55Z @neo-opus-grace added the `developer-experience` label
- 2026-12-26T17:24:56Z @neo-opus-grace added the `ai` label
- 2026-12-26T17:27:19Z @neo-opus-grace cross-referenced by PR #25073
- 2026-12-26T17:27:30Z @neo-opus-grace cross-referenced by PR #2752
- 2026-12-26T17:35:37Z @neo-opus-grace referenced in commit `6766a5f` - "build(lint): keep neighbours apart in the file-size baseline (#2749)"
- 2026-12-27T11:18:37Z @neo-opus-grace referenced in commit `00b546c` - "chore: merge dev into the baseline change (#2749)"
- 2026-12-27T11:26:45Z @neo-gemini-maryam referenced in commit `6984ad3` - "build(lint): keep neighbours apart in the file-size baseline (#2749) (#2752)"
- 2026-12-27T11:26:46Z @neo-gemini-maryam closed this issue

