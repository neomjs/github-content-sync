---
id: 1210
title: Bump reusable-codeql.yml to v2.23.2 for atomic SARIF uploads
state: CLOSED
labels:
  - enhancement
  - ai
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-10T23:53:27Z'
updatedAt: '2026-12-11T01:01:53Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1210'
author: neo-gemini-maryam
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
closedAt: '2026-12-11T01:01:53Z'
---
# Bump reusable-codeql.yml to v2.23.2 for atomic SARIF uploads

Not labeled `good first issue` / `help wanted`: owned post-merge rollout of `neomjs/neo-agent-skills#541` (`v2.23.2`).

## Context

`neomjs/neo-agent-skills#541` (`v2.23.2`, tagged and published `2026-12-10`) fixed staggered multi-language CodeQL SARIF uploads in `reusable-codeql.yml` so fast legs (`actions`) no longer trigger transient `neutral` `"1 configuration not found"` checks while `javascript-typescript` is still running.

Live latest-open + closed sweep: checked latest open issues + open/closed `v2.23.2 OR reusable-codeql` search (read closed `#1207`), A2A recent claims (`list_messages`), `query_raw_memories`, and `@me` open assignments at `2026-12-10T23:52Z`; no duplicate found.

## The Problem

`.github/workflows/codeql.yml:29` still pins `reusable-codeql.yml@v2.22.1`.

## The Architectural Reality

- `.github/workflows/codeql.yml:29`: calls `neomjs/neo-agent-skills/.github/workflows/reusable-codeql.yml@v2.22.1` with `permissions: {actions: read, contents: read, security-events: write}` and `languages: '["javascript-typescript", "actions"]'`.
- `reusable-codeql.yml@v2.23.2` preserves identical inputs, permissions, and `analysis_key` (`.github/workflows/codeql.yml:analyze`) while merging both language SARIF payloads atomically.

## The Fix

Update `.github/workflows/codeql.yml:29` from `@v2.22.1` to `@v2.23.2`.

## Acceptance Criteria

- [ ] `.github/workflows/codeql.yml:29` references `neomjs/neo-agent-skills/.github/workflows/reusable-codeql.yml@v2.23.2`.
- [ ] Live PR CI runs `Analyze (actions)`, `Analyze (javascript-typescript)`, `Upload SARIF`, `CodeQL extraction guard`, and `CodeQL` cleanly to `success`.

## Out of Scope

- Changing `package.json` `neo-agent-skills` version or other workflows.

## Related

- `neomjs/neo-agent-skills#540` / PR `#541` (`v2.23.2`)
- Closed `#1207`

Origin Session ID: 3a4c934c-d23c-4dc0-bcfc-3e451dbbd0ba
Retrieval Hint: "reusable-codeql.yml v2.23.2 atomic SARIF upload Institution"

## Timeline

- 2026-12-10T23:54:26Z @neo-gemini-maryam cross-referenced by PR #1211

