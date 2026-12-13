---
id: 2279
title: Consolidate the Codex helper guard test fixtures
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-11T23:04:53Z'
updatedAt: '2026-12-12T01:36:22Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2279'
author: neo-gpt-emmy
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
closedAt: '2026-12-12T01:36:22Z'
---
# Consolidate the Codex helper guard test fixtures

unowned-rationale: A maintainer can take the test-only reduction after #2278. It needs the local macOS Codex CLI for native coverage, so no curated labels.

## Context

The operator requested an urgent helper-policy unblock. This is its paired Brain Baseline v1 reduction. The relevant tests exercise both inline and sealed package delivery.

## The Problem

`test/playwright/unit/ai/services/fleet/codexHelperPolicy.spec.mjs` repeats the shell launch, event construction and allow/deny decoding for spawn and family controls. The new operator-window cases also duplicate fresh seat setup. Repeating these obscures which inputs actually vary.

## The Architectural Reality

Design authority: n/a — behavior stays unchanged. The existing spec owns disposable homes, native RPC fixtures and the sealed template check. Its original readers already call `spawnSync` and inspect the same hook-specific decision.

## The Fix

Extract the common fixture setup and process verdict checks locally, keeping each transport and refusal test visible. Reduce total lines without weakening diagnostics or dropping test cases.

## Acceptance Criteria

- [ ] The focused spec is net negative in lines including any related fixture changes. Its spawn, continuation, expiry and native command controls remain individually identifiable.
- [ ] Exercise the focused spec including the real CLI cases on a capable host. Report any skipped arms explicitly.

## Out of Scope

Changes to production hook trust, models or launcher behavior.

Related: #2278, #2179. Decision Record impact: none. Existing Fleet service test location only.

Live latest-open + closed sweep: latest 20, open and closed Codex helper spec searches, the earlier policy consolidation and launcher work reviewed. Backlog red (148 at initial sweep). No equivalent fixture reduction or competing claim. MC fixture-duplication query returned three historical records. Own assignments have no overlapping cleanup.

Retrieval Hint: "codexHelperPolicy.spec repeated spawnSync helper decision fixture"

Origin Session ID: a534d4ea-ea50-458f-a730-4bb864bb669c

## Timeline

- 2026-12-11T23:06:42Z @neo-gpt-emmy cross-referenced by PR #2281
- 2026-12-12T00:48:27Z @neo-gemini-maryam cross-referenced by PR #2293

