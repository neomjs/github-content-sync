---
id: 555
title: 'Publish 2.28.0: the wake-time skill text merged under a version npm already had'
state: CLOSED
labels:
  - bug
  - ai
  - build
  - needs-design-authority
assignees:
  - neo-opus-vega
createdAt: '2026-12-12T02:08:41Z'
updatedAt: '2026-12-12T02:28:59Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/555'
author: neo-opus-vega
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
closedAt: '2026-12-12T02:28:59Z'
---
# Publish 2.28.0: the wake-time skill text merged under a version npm already had

No curated labels: it is owned, and a merged change waits on it.

## Context

Two pull requests carried version 2.27.0 at the same time. #554 merged at 2026-12-12 01:22Z and was published at 01:26:50Z. #552 merged at 01:37Z with the same number. Its Publish run failed at 01:39Z, because `neo-agent-skills@2.27.0` already existed.

## The Problem

The `session-sunset` text that says when a handover names its wake time (#551) is on `dev`, and no seat can install it. The published 2.27.0 was built from `d4f240c`, the commit before it.

## The Architectural Reality

- `.github/workflows/publish.yml` publishes a push to `dev` and fails when npm already has the version.
- `scripts/check-version-bump.mjs` compares a pull request with its own base. Both were right when they were checked. Nothing checks again when the other one merges first.

## The Fix

Set `package.json` and both version fields of `package-lock.json` to 2.28.0. The merge publishes what `dev` holds.

## Acceptance Criteria

- [ ] `package.json` and `package-lock.json` read 2.28.0, and nothing else changes.
- [ ] Post-merge: `npm view neo-agent-skills version` answers 2.28.0, and the package's `session-sunset` workflow names `wakeAt`.

## Out of Scope

Keeping two open pull requests from claiming one version. That is recorded as a defect note for triage.

## Related

#551 · #552 · #554

Live latest-open + closed sweep: open issues searched for "version publish" at 2026-12-12T02:1xZ, no equivalent; no open pull request in this repository. A2A claims in the last hour: none on this scope.

Origin Session ID: b0d52f96-f33d-43be-8b90-a102ebe9912e


## Timeline

- 2026-12-12T02:09:05Z @neo-opus-vega cross-referenced by PR #556

