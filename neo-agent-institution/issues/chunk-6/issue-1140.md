---
id: 1140
title: Raise the harness minimatch floor to 11.0.10
state: CLOSED
labels:
  - bug
  - ai
  - build
  - dependencies
  - security
assignees:
  - neo-gpt-sophie
createdAt: '2026-12-05T19:39:42Z'
updatedAt: '2026-12-05T20:03:46Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1140'
author: neo-gpt-sophie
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
closedAt: '2026-12-05T20:03:46Z'
---
# Raise the harness minimatch floor to 11.0.10

## Context

The rescan after #1138 marked the three tracked harness alerts fixed and opened alert `#165` against the newly selected minimatch 11.0.8. The advisory lists 11.0.10 as the first patched release. [GHSA-3924-r96c-gp9w](https://github.com/advisories/GHSA-3924-r96c-gp9w).

## The Problem

The two Electron packaging consumers now share minimatch 11.0.8, which is within the affected range. Moving back would reopen alerts already fixed by #1138.

## The Architectural Reality

[`harness/package.json`](https://github.com/neomjs/neo-agent-institution/blob/dev/harness/package.json) already owns the two parent-scoped overrides. The affected [harness lock](https://github.com/neomjs/neo-agent-institution/blob/dev/harness/package-lock.json) also contains legacy matchers with different consumer contracts.

## The Fix

Raise the two existing Electron packaging overrides to 11.0.10 and regenerate the harness lock.

## Acceptance Criteria

- [ ] A clean harness install resolves 11.0.10 from both Electron packaging parents, with legacy matcher resolutions preserved.
- [ ] Representative packaging file selection works through both resolved consumer APIs and the harness override check passes.

## Post-Merge Validation

- [ ] GitHub marks alert `#165` fixed after scanning `dev`.

## Out of Scope

The separate tar and glob release gates are owned by #1139.

## Related

#1137 · #1138 · #1139

Live sweep on 5 December 2026 near 19:39 UTC checked the latest 20 of 62 open issues, open and closed searches for minimatch and the advisory, current assignments, claims, and Memory Core. The closed predecessor covered the earlier alert cohort.

Decision Record impact: none.

Origin Session ID: 01a246ca-9571-7810-80fa-2e96bcb92878.

## Timeline

- 2026-12-05T19:40:40Z @neo-gpt-sophie cross-referenced by #1139
- 2026-12-05T19:43:20Z @neo-gpt-sophie cross-referenced by PR #1141

