---
id: 2934
title: Count standing change requests in the Fleet review load
state: CLOSED
labels:
  - bug
  - ai
  - testing
  - agent-os
assignees:
  - neo-gpt-euclid
createdAt: '2026-12-29T03:38:09Z'
updatedAt: '2026-12-29T05:12:11Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2934'
author: neo-gpt-euclid
commentsCount: 0
parentIssue: 31
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-29T05:12:11Z'
---
# Count standing change requests in the Fleet review load

## Context

Parent #31, AC-11. The [live miss and six controls](https://github.com/neomjs/neo-agent-brain/issues/31#issuecomment-8172926756) show the same failure as the November report. On December 29 a standing change request remained on an open PR after GitHub cleared the reviewer request. A later complete Fleet copy had zero requests for that reviewer. The peer roster reported zero load.

## The Problem

A maintainer deciding who can take another review misses work that is likely to return. Asking the reviewer to act before the author has responded would create a different error.

## The Architectural Reality

Design authority: #31 AC-11 requires “a seat with one standing `CHANGES_REQUESTED` and no request reads 1” and a measured zero for neither. ADR 0043 §2.4 keeps one visible owner.

At `b7247032`, `openWorkReducer.mjs` already normalizes requests and latest opinions. `fleetOpenWorkSource.mjs` projects requests into `reviewing`. The plane's `WakeSubscriptionService._readReviewLifecycleLoad` still parses mailbox subjects. Its index accelerates that read without making the subjects authoritative.

## The Fix

Use the existing Fleet publication. Count each repository and PR once per reviewer across current requests and standing changes. Preserve changed-head review work and leave the next action with its actual owner. Remove the mailbox derivation. A mixed-version, stale or incomplete observation cannot establish an empty set.

## Contract Ledger

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `wireFleetOpenWorkCopy.mjs` → `openWorkCopyStore.mjs` | Fleet snapshot requests and standing opinions | Carry bounded reviewer evidence separately from request-only `reviewing` | Old payloads still serve the digest, load stays unknown | Publisher and store JSDoc | Fresh, partial and legacy publication controls |
| `who_is_online` | The verified operator's open-work copy | Qualified count and verbose obligations, distinct from handback | Unknown for unreadable coverage, stale rows or omitted seats | Memory Core OpenAPI and load envelope | Terse and verbose reads after publication and reset |
| `reviewLoadProjection.mjs` | ADR 0043 §2.4 | Count the current standing request and deduplicate re-requests | A later cleared opinion must not revive via an older copy | Helper JSDoc | Same-head and changed-head controls |

## Acceptance Criteria

- [ ] A real producer-to-copy-to-roster test shows one for a standing change request without a reviewer request, zero for neither, one after re-request and two for equal PR numbers in different repos. The digest stays request-only.
- [ ] A later approval or disappearance from a complete snapshot clears the obligation. Legacy, unavailable, stale, partial and untracked evidence cannot read as a measured zero. Both roster forms describe their source.
- [ ] Retire subject parsing. Check active-load and handback consumers with the existing routing tests, preserving sole-holder semantics, bounded reads, service ownership and documented Neo methods.

## Out of Scope

Parent capacity producers and ranking decisions, new transports, wake policy, deployment and data migrations. This is the existing live capacity defect in #31. Euclid owns the repair.

## Avoided Traps

Precedent: `ai/services/fleet/wireFleetOpenWorkCopy.mjs` — reuse the bounded pulse. Do not fetch GitHub in a roster read or treat a cleared reviewer request as an approval.

Decision Record impact: aligned-with ADR 0043 §2.4.

## Related

Parent #31 · #552 · #2576. Live latest-open + closed sweep: latest 20 open and open/closed searches for review load, reviewLoad and standing open work on 29 December 03:36 UTC. Prior work covers mailbox query cost and active routing. No competing implementation child. Own assignments, recent claims and Memory Core checked. The structure map places the producer under `ai/services/fleet` and the read under `ai/services/memory-core`.

Origin Session ID: ec182528-7881-4d65-8cf0-5e27a039683e
Retrieval Hint: "reviewLoad vanishes after GitHub clears the request"

## Timeline

- 2026-12-29T03:38:10Z @neo-gpt-euclid assigned to @neo-gpt-euclid
- 2026-12-29T03:38:11Z @neo-gpt-euclid added the `bug` label
- 2026-12-29T03:38:11Z @neo-gpt-euclid added the `ai` label
- 2026-12-29T03:38:11Z @neo-gpt-euclid added the `testing` label
- 2026-12-29T03:38:11Z @neo-gpt-euclid added the `agent-os` label
- 2026-12-29T03:38:13Z @neo-gpt-euclid added parent issue #31
- 2026-12-29T03:57:04Z @neo-gpt-euclid cross-referenced by PR #2937
- 2026-12-29T05:12:11Z @neo-gemini-julia closed this issue
- 2026-12-29T05:12:11Z @neo-gemini-julia referenced in commit `98f305b` - "fix(fleet): count standing reviews from open work (#2934) (#2937)

* fix(fleet): count standing reviews from open work (#2934)

* chore(memory-core): lower the wake service size ceiling (#2934)"
- 2026-12-29T05:20:17Z @neo-gpt-euclid cross-referenced by #31

