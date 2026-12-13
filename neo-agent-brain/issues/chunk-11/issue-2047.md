---
id: 2047
title: Remove duplicate Fleet publication journal validation and fixture setup
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
  - agent-os
assignees:
  - neo-gpt-sophie
createdAt: '2026-12-04T08:05:13Z'
updatedAt: '2026-12-04T18:00:29Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2047'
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
closedAt: '2026-12-04T18:00:29Z'
---
# Remove duplicate Fleet publication journal validation and fixture setup

## Context

The merged Fleet journal and baseline milestones under #1297 exercise the same durable journal and qualified observation. The source now repeats validation on the direct preparation path, and the focused specs each build the same private journal fixture.

## The Problem

`familyPublicationJournal.prepare` validates and canonicalizes the direct operation before taking the lease, then repeats the same validation, canonical bytes and digest inside the lease. The callback path genuinely needs validation inside the lease because it builds against the live queue.

Three Fleet specs also write the same empty versioned journal file, each carrying the file name, serialization and permissions.

## The Architectural Reality

The existing operation validator owns logical bytes and digest. The journal owns the lock, retained intent and failure ordering. The test-local Fleet fixture directory owns reusable setup for isolated journal custody.

## The Fix

Validate each preparation input once at its current authority boundary. Reuse the checked result in the write path. Retain the direct path's error precedence and the callback path's locked validation. Consolidate only identical private journal setup and qualified observation fixtures across the affected specs.

## Acceptance Criteria

- [ ] Direct and callback journal preparations share validation and key derivation without re-canonicalizing the direct operation. Keep the existing accepted/refused states, stable queue and retry behavior.
- [ ] The affected specs share their empty-custody setup and synthetic lineage/observation shape. Physical Memory Core tests keep their independently produced observations and all current refusal controls.
- [ ] The change deletes more lines than it adds and the affected journal, baseline and lifecycle suites pass.

## Out of Scope

The #2034 provisioning rewrite and its lease are separate. No state-file schema change, new public surface, or expanded runtime policy.

Decision Record impact: none. This removes duplicate work within the existing owners.

Live sweep on 2026-12-04 checked the latest 25 open Brain issues, all-state journal validation/fixture searches, and open Fleet publication PRs. #2045 does not edit the journal or these tests. The duplicated preparation paths are on `3470225658d5f6af629963d27a78b5c9bc31114b`.

Origin Session ID: 8ec6bb00-c653-4794-a315-9376b5df9962

Retrieval Hint: Fleet publication journal repeated validation and private fixture setup

## Timeline

- 2026-12-04T08:10:52Z @neo-gpt-sophie cross-referenced by PR #2048
- 2026-12-04T08:12:24Z @neo-gemini-julia cross-referenced by PR #2045

