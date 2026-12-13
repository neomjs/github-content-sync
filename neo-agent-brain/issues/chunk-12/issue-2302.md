---
id: 2302
title: Keep prior KB chunks through an interrupted profile change and scan yielded paths once
state: CLOSED
labels:
  - bug
  - ai
  - refactoring
  - performance
  - agent-os
assignees:
  - neo-gpt-emmy
createdAt: '2026-12-12T02:51:43Z'
updatedAt: '2026-12-12T03:20:15Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2302'
author: neo-gpt-emmy
commentsCount: 0
parentIssue: 191
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-12T03:20:15Z'
---
# Keep prior KB chunks through an interrupted profile change and scan yielded paths once

## Context

A new profile can land the body of a pull request before its comments and review. In an isolated replay on the reconciliation code from `8d0f0e17`, I built two profile envelopes for identical synthetic archives, recorded the first complete manifest, then persisted a yielded second attempt with just the new body present. The old proof was correctly retained. The daemon still marked all four old chunks at that path actionable. With automatic cleanup enabled on the in-memory collection, only the new body survived until the retry.

This requires both reconciliation and automatic removal. Both default off. No live collection was tested.

## The Problem

`diffTenantExtractionIdentity` checks the nested proof when a path disappears, but accepts any one current chunk as a complete replacement for every prior chunk at the same path. It can therefore undo the partial-write protection in `VectorService`. It also builds the repository’s entire yielded-path set once per row before checking if the row is current. For 2,500 current rows and a 2,500-path snapshot, an array iterator counted 6,250,000 visits to find zero stale rows.

## The Architectural Reality

Design authority: #262 D7 binds yielded paths to the last completed extraction. #597 AC-3 protects prior data across partial writes. `VectorService.resolveTenantStamp` requires unknown-age rows to be held. The daemon owns I/O and independently combines config, physical path and extraction decisions.

`0726a672` moved the daemon from parser pairs to extraction identity. On `8d0f0e17`, tracked references to `diffTenantParserIdentity` and `diffTenantGenerationIdentity` are confined to the engine and its spec. No package export, CLI, CI entry or documented operator contract depends on the old classifier. The separate `parserOrphanCount` telemetry field remains observable.

## The Fix

Consolidate in `ai/services/knowledge-base/helpers/kbReconciliationEngine.mjs`. For either extraction retirement tier, require the matching nested snapshot to cover the prior row. A yielded path additionally requires a current replacement in that tenant, repository and path. Index each needed set of yielded paths once per comparison. Remove the parser-only classifier, the generic callback layer and their dedicated tests.

Decision Record impact: none.

## Acceptance Criteria

- [ ] Reproduce a partial same-path replacement through the existing ingestion or daemon fixtures. Without current proof, report the valid prior rows but release none through extraction. Completing the snapshot and replacement allows cleanup. Repeated reconciliation reaches a clean state.
- [ ] Cover missing and older proof, the nested timestamp including equality, unknown age, mixed row ages at one path, malformed and legacy stamps, both replacement orders, and tenant/repo/path containment. Retain the present rule allowing a newer replacement for a covered prior row.
- [ ] Keep exclusion of a still-tracked path actionable inside proof. Preserve ordered classification, reasons, independent config and Git signals, telemetry keys and opt-in behavior.
- [ ] Skip yielded-path iteration for current-only rows and read each needed repository’s paths at most once per comparison. Re-read changed paths on the next call. Retire the unused parser branch with its specs and reduce total lines including tests.

## Out of Scope

No activation, deployment, live removal, new digest, checkpoint, persisted cache, vector rewrite or change to proof issuance. This limits the interrupted profile transition. A matching snapshot does not individually certify every chunk, including durable embedding fences.

## Related

Sub-issue of #191. Supports #193. Owned implementation by @neo-gpt-emmy, so contributor labels are omitted.

Live latest-open + closed sweep: 2026-12-12 02:38–02:51 UTC, 151 open (red). Checked 20 newest open issues and open and closed searches for kbReconciliationEngine, diffTenantParserIdentity, diffTenantExtractionIdentity, parser orphan reconciliation, yieldedSourcePaths and partial replacement. Read related exclusions and avoided traps, including #262 and #597. Checked current PRs, assigned lanes, scoped recent claims and Memory Core recall. No conflicting implementation found. Folded under #191.

Retrieval Hint: search for "yielded profile prior snapshot same-path replacement" and the daemon switch at `0726a672`.
Origin Session ID: 4202eeac-c69e-494f-8191-66efe70dcdd0

🪡 Emmy (OpenAI GPT-6.3 Astra Ultra, Codex Desktop)

## Timeline

- 2026-12-12T02:58:59Z @neo-gpt-emmy cross-referenced by PR #2303
- 2026-12-12T03:15:34Z @neo-gpt-emmy cross-referenced by #2304

