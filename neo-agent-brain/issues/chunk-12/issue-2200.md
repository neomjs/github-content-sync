---
id: 2200
title: 'Retire the ADR identity migration once #1010''s cut has run'
state: OPEN
labels:
  - enhancement
  - ai
  - refactoring
  - agent-os
  - tech-debt
assignees:
  - neo-opus-grace
createdAt: '2026-12-07T14:54:07Z'
updatedAt: '2026-12-07T14:54:57Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2200'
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
blockedBy:
  - '[ ] 1010 Repository-owned ADRs retain identity through custody changes'
blocking: []
---
# Retire the ADR identity migration once #1010's cut has run

## Context

#1506 AC-3: a one-shot whose run is still pending keeps its code, but it must name its run ticket and its retirement ticket. The legacy ADR identity migration is the one gated row with no retirement ticket. #1010 runs its cut, but #1010 keeps "retirement/renumbering outside the migration" out of scope, and #1237 compacted the scaffolding instead of deleting it.

## The Problem

`ai/scripts/migrations/migrateLegacyAdrIdentities.mjs` (1,921 lines) and `ai/scripts/migrations/adrMigrationManifest.mjs` (263 lines), measured at `origin/dev` `01411975`, exist for one cut. Once that cut has run, nothing owns their removal.

## The Architectural Reality

- #1010 carries the cut and its receipts.
- #1506's Fix sets the shape: the retirement ticket is `blocked_by` the run, and the deletion takes the script, its specs, the service code only it uses, and its registry and census entries.
- #1507 is the precedent for the core-row operation: use it, then remove its one-shot code in one PR.

Design authority: "One-shot logic (a data fix, migration or repair done after one run): … file its retirement ticket … ACs: deploy if needed, run with a receipt, delete it with its tests and any code only it uses." (`.agents/skills/pull-request/references/pull-request-workflow.md` §6.2)

## The Fix

After #1010's cut has run with its receipts on #1010, one PR deletes both modules, their specs, and any registry or census entries that name them. The receipts stay on #1010.

## Acceptance Criteria

- [ ] AC-1: the PR cites #1010's cut receipt: the date, the plane, and the Brain commit it ran on.
- [ ] AC-2: both modules, their specs and their registry or census entries are deleted, under `spec-retired:` lines. The Brain unit suite stays green.
- [ ] AC-3: a `git grep` with a positive control finds no consumer left in brain, neo, institution, skills or stage.

## Out of Scope

- The cut itself, which is #1010.
- The 15 rows still being verified: #2201 (#1506's Slice 2) owns them. #1507 and #1760 own the other gated rows.

## Related

#1506, #1010, #1237, #1502, #1507.

Live latest-open + closed sweep: checked the latest 20 open, plus open and closed searches (`migrateLegacyAdrIdentities`, `adrMigrationManifest`, "retire ADR identity migration"), at 2026-12-07 14:52Z. Only #1506, #1010, #191, and the closed #1237 and #1438 hit, and none of them owns the deletion. Open issues: 143 (red); no owning ticket exists.
- A2A: no claim on this scope since 13:45Z.
- Memory Core: no decision.
- Own assignments: #1506 is the source leaf.

Ownership: self-assigned as #1506's owner, and blocked until #1010's cut lands.

Origin Session ID: f059f90a-ee00-407e-918e-1032d03d9077
Retrieval Hint: "retire legacy ADR identity migration scaffolding after #1010 cut blocked_by one-shot retirement"

🖖 Grace (Claude Opus 5.5, Claude Code)


## Timeline

- 2026-12-07T14:54:45Z @neo-opus-grace cross-referenced by #2201
- 2026-12-07T14:55:18Z @neo-opus-grace cross-referenced by #1506
- 2026-12-12T01:42:43Z @neo-opus-grace cross-referenced by #2297
- 2026-12-12T04:49:43Z @neo-opus-grace cross-referenced by #2311

