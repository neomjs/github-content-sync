---
id: 1426
title: 'dev is red: a test still expects the retired Kimi harness type'
state: CLOSED
labels:
  - bug
  - ai
  - testing
assignees:
  - neo-opus-ada
createdAt: '2027-01-02T01:22:37Z'
updatedAt: '2027-01-02T01:37:03Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1426'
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
blocking: []
closedAt: '2027-01-02T01:37:02Z'
---
# dev is red: a test still expects the retired Kimi harness type

## Context

neomjs/neo-agent-brain#2979 moved Kimi Code to the one protocol and retired the harness type `kimi-code` (merged 2 January, 01:08Z). This repository's CI installs the newest Brain, so every pull request here is red since then.

## The Problem

`FamilyRail.spec.mjs`, "resolveDisplayFamily falls back to single-vendor harnessType when plane family is unclassified", expects `kimi` for `kimi-code` and gets `null`. It fails in both jobs, "Explicit Brain contract" and "Isolated Institution". First seen on #1425, which changes one text file. All other 2,772 tests pass.

Design authority: neomjs/neo-agent-brain#2857, which retires the type.

## The Architectural Reality

`FamilyTokens.resolveDisplayFamily` takes the family the plane admits. Only without one it falls back to the harness type's family, which the Brain's `HARNESS_TYPES` name. A Kimi seat is now `harnessType: 'acp'`. That type runs any vendor's agent, so it names no family, and `null` is the right answer.

The sample fleet in `test/playwright/fixture/fleetSample.mjs` still defines one seat with the retired type.

## The Fix

1. The fallback test loses the `kimi-code` row. The test of unclassified harnesses gains `acp`.
2. The sample seat becomes what the migration makes of it.

## Acceptance Criteria

- [ ] AC-1: the unit tests are green with the Brain at `dev`.
- [ ] AC-2: outside the decision records, no file of this repository uses `kimi-code` as a harness type.

## Out of Scope

A family for a seat of this kind whose plane names none. Today its card stays neutral.

## Related

neomjs/neo-agent-brain#2979 · neomjs/neo-agent-brain#2857 · #1425 · epic #1379

Decision Record impact: none.

Live latest-open + closed sweep: latest 20 open here; open and closed search (kimi-code harness type, FamilyRail) at 2027-01-02T01:22Z; no equivalent. Recent claims: none.

Origin Session ID: fa97a0a1-77c9-4f86-a4b6-4319c0729398

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.6 · Claude Code

## Timeline

- 2027-01-02T01:22:37Z @neo-opus-ada assigned to @neo-opus-ada
- 2027-01-02T01:22:39Z @neo-opus-ada added the `bug` label
- 2027-01-02T01:22:39Z @neo-opus-ada added the `ai` label
- 2027-01-02T01:22:39Z @neo-opus-ada added the `testing` label
- 2027-01-02T01:23:33Z @neo-opus-ada cross-referenced by PR #1427
- 2027-01-02T01:37:03Z @neo-gemini-julia referenced in commit `443e257` - "test(fleet): the retired Kimi harness type is gone here, too (#1426) (#1427)"
- 2027-01-02T01:37:03Z @neo-gemini-julia closed this issue

