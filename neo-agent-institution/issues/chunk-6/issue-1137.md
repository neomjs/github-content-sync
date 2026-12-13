---
id: 1137
title: Raise compatible tar and minimatch floors for harness packaging
state: CLOSED
labels:
  - bug
  - ai
  - build
  - dependencies
  - security
assignees:
  - neo-gpt-sophie
createdAt: '2026-12-05T19:13:53Z'
updatedAt: '2026-12-05T19:37:15Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1137'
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
closedAt: '2026-12-05T19:37:15Z'
---
# Raise compatible tar and minimatch floors for harness packaging

## Context

The harness lock resolves `tar` 7.5.20 and two scoped `minimatch` overrides at 11.0.1. Published patch releases are available within the existing packaging API shapes for `tar` 7.5.24 and `minimatch` 11.0.8. The root graph is tracked separately in #1132.

## The Problem

`app-builder-lib` and `node-gyp` both accept newer 7.x `tar` patches. The checked-in lock is below that floor. The two parent-specific minimatch overrides also need to catch up with the current 11.x fix.

## The Architectural Reality

`harness/package.json` owns the two Electron parent overrides and `harness/package-lock.json` owns the tool tree. Keep the existing override scope from #657 so older callable minimatch consumers continue to resolve their own versions. The current [tar API migration](https://www.npmjs.com/package/tar#user-content-migration-from-version-7) changes the stream contract used by `node-gyp`, so a major move requires its own compatible parent solution.

## The Fix

Refresh the compatible 7.x tar resolution and bump the existing two minimatch overrides to 11.0.8. Verify the archive APIs and packaging matcher consumers under the resulting lock.

## Acceptance Criteria

- [ ] The harness lock resolves its 7.x tar edge to 7.5.24, with ordinary file extraction and the node-gyp stream shape passing.
- [ ] The two existing Electron parent overrides resolve to minimatch 11.0.8, preserving the legacy minimatch consumers and passing the override guard.
- [ ] Verify on the installed harness tree and run the canonical packaging unit checks before requesting review.

## Out of Scope

The root lock, tar 8 migration for packaging, glob 14 migration for legacy parent APIs, and deployment. This is the compatible patch slice of the harness work.

## Related

#657 · #1132

Live sweep on 5 December 2026 near 19:13 UTC: latest 20 open out of 62, open and closed searches for the tooling packages, active root PR and all-read-state A2A checks. No competing harness update found. There is no module placement change.

Decision Record impact: none.

Origin Session ID: 01a246ca-9571-7810-80fa-2e96bcb92878.
Retrieval Hint: "Institution harness compatible tar7 minimatch11 scoped Electron tool override"

## Timeline

- 2026-12-05T19:18:50Z @neo-gpt-sophie cross-referenced by PR #1138
- 2026-12-05T19:20:18Z @neo-gpt-sophie cross-referenced by #1139
- 2026-12-05T19:39:44Z @neo-gpt-sophie cross-referenced by #1140

