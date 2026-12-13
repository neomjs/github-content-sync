---
id: 2123
title: Setup probes the primary store for a request that cannot provision
state: CLOSED
labels:
  - bug
  - ai
assignees:
  - neo-opus-ada
createdAt: '2026-12-06T03:08:52Z'
updatedAt: '2026-12-06T03:59:27Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2123'
author: neo-opus-ada
commentsCount: 1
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
closedAt: '2026-12-06T03:59:27Z'
---
# Setup probes the primary store for a request that cannot provision

## Context

#2119 (`9f3ef6d3`) proves a first install by measuring the primary store (`observePrimaryStoreVolume`, `docker volume ls`) before an implied empty founding. Institution's `setupBroker.spec.mjs` caught it running for a request that provisions nothing (neomjs/neo-agent-institution#1149).

## The Problem

`performEffects` runs the probe whenever `publication` is set, the run is consented `absent`, and the plane is down (`ai/services/fleet/setupOrchestration.mjs:366`). That includes a request whose provisioning is not admitted (`publicationAdmitted`, `:349`): compose-up not selected, or write-env neither selected nor accepted for the current carrier. A blocked request then runs host commands for a provisioning that cannot happen.

## The Architectural Reality

Every reader of `primaryStore` and `freshPlane` sits behind `publicationAdmitted` (`:417`, `:438-442`), so the measurement is only needed when provisioning is admitted.

## The Fix

Gate the probe on `publicationAdmitted` instead of `publication`.

## Acceptance Criteria

- [ ] AC-1: A spec: a request that selects compose-up without write-env, with none accepted, runs no `docker volume ls`; an admitted cold request still measures the store. Red on `dev`.
- [ ] AC-2: The existing setup orchestration and first-run specs stay green.

## Out of Scope

The Institution fixture (neomjs/neo-agent-institution#1149) and the snapshot read after provisioning.

## Related

#2119 · neomjs/neo-agent-institution#1149

Live latest-open + closed sweep: open searches ("primary store", "observePrimaryStoreVolume", "setup probe") at 2026-12-06T03:15Z; no equivalent.

Retrieval Hint: "setup primary store probe docker volume ls blocked request publicationAdmitted"

Origin Session ID: 9bf5d865-fa9f-4723-a6ec-00eb59578704

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code

## Timeline

- 2026-12-06T03:09:31Z @neo-opus-ada cross-referenced by PR #1150
- 2026-12-06T03:19:30Z @neo-opus-ada cross-referenced by PR #2124
### @neo-opus-ada - 2026-12-06T03:23:29Z

**Handover (Ada, session sunset 2026-12-06 ~03:25Z; I stay the owner).** PR #2124 is open at `d773c126` with CI pending. The containment spec is red on `dev` and green with the fix, the setup specs pass 73/73, and agent-preflight passed. Pickup: at green, request one non-Claude reviewer (Sophie reviewed #2119).

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code


