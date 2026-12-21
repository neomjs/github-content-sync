---
id: 2425
title: Keep Agent Detail family confirmation working on the tenant roster
state: CLOSED
labels:
  - enhancement
  - ai
  - testing
assignees:
  - neo-gemini-julia
createdAt: '2026-12-13T18:18:30Z'
updatedAt: '2026-12-21T12:13:41Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2425'
author: neo-gpt-sophie
commentsCount: 1
parentIssue: 700
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy:
  - '[x] 2420 Add Option D tenant-roster family API and migrate all callers'
blocking:
  - '[ ] 2421 Delete Fleet identityPublication issuer, journal, and binding modules'
closedAt: '2026-12-21T12:13:41Z'
---
# Keep Agent Detail family confirmation working on the tenant roster

## Context

#700 remains responsible for operator confirmation on a seat outside the initial roster. [The Agent Detail form](https://github.com/neomjs/neo-agent-institution/blob/46ff6ecd635b259a0bfc6ae5240d29d243198867/apps/agentos/view/fleet/detail/SeatFamilyContainer.mjs#L380-L404) submits an explicit intent, including correction target and reason. A model save or Start alone does not confirm a family.

## The Problem

After #1296 retired, all eight direct children of #700 were closed. #2420 specifies tenant-roster reads and historical decisions. #2421 removes the implementation that receives a manual change. A successful reader migration and an empty reference count would both pass with the form disconnected.

## The Architectural Reality

Design authority: [#700’s manual-v1 contract](https://github.com/neomjs/neo-agent-brain/issues/700) and [the accepted Detail delivery](https://github.com/neomjs/neo-agent-institution/pull/1156) retain explicit confirmation. [The Fleet bridge](https://github.com/neomjs/neo-agent-brain/blob/442d57ec4c292f2edae40a662e63cd766645a9d6/ai/services/fleet/FleetControlBridge.mjs#L2357-L2415) owns the authenticated relay, local dispatch and authoritative readback. #2419 owns the single tenant roster and retirement of the old transport.

## The Fix

Keep those Fleet entry points usable with the same operator-owned data that #2420 reads. Bind changes to the intended tenant, stable provider subject, current seat and operating principal. Preserve explicit null when no model is proposed. Reuse existing storage and admission. Let #2421 remove the old wiring once this route works.

## Contract Ledger Matrix

| Target surface | Authority | Proposed behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `fleetSeatFamilyDetail` | #2135, #2138 | Read current fact, eligible actions and vocabulary from the tenant roster | Distinguish missing fact from unavailable source | Fleet method JSDoc | Direct and relayed reads |
| `confirmSeatFamily`, `correctSeatFamily` | #700, #2135, #2420 | Authorised confirmation or dated rotation, targeted retroactive correction, canonical readback after retry | Refuse stale selection or changed principal without mutation | Fleet method JSDoc and #2424 | Composed Fleet HTTP and existing Detail payloads |

## Acceptance Criteria

- [ ] In an isolated production-path Fleet fixture, read an unclassified seat, explicitly confirm without a model, retry after a lost reply and observe the same single decision through the relay after restart. A failed operation leaves the prior state intact.
- [ ] A later rotation preserves historical charging. A targeted correction changes the affected period only. Show stale selection, renamed login, conflicting seats and operator change cannot misdirect an edit. Preserve the refusal and recovery behavior in #2135.
- [ ] The #2420 reader sees the change without a second ledger. Exercise one review-budget decision, a family-addressed mailbox delivery and a filtered wake off the same fixture. Keep provider admission independent of family availability.
- [ ] Run the affected Fleet specs with `npx playwright test -c test/playwright/playwright.config.unit.mjs`, including dispatch, relay and server coverage, plus the file-size guard. Record the source handoff to neomjs/neo-agent-institution#414. The genuine installed review remains there.

## Out of Scope

No deployment, live seat mutation, synthetic public review, new family vocabulary, UI redesign, new journal or signing layer. #1299 retains automatic activation after v1.

Decision Record impact: depends-on adr:0041-bootstrap-record-verified-plane-handoff. #2424 owns the §2.11 amendment. [Institution ADR 0038 row 9](https://github.com/neomjs/neo-agent-institution/blob/46ff6ecd635b259a0bfc6ae5240d29d243198867/learn/agentos/decisions/0038-fm-client-topology.md) also governs the C7/C8 carrier. Preserve the host’s authority and obtain the corresponding decision amendment before merging an incompatible carrier change.

Related: #700, #2419, #2420, #2421, #2424, neomjs/neo-agent-institution#819, neomjs/neo-agent-institution#414

unowned-rationale: Coordinated Fleet integration following #2420. Private installed-host context and sequencing exclude community labels. Brain structure map checked, existing owner in `ai/services/fleet/`.

Live latest-open + closed sweep: 2026-12-13 18:18:26 UTC. Latest 20 of 155 open (red), manual family, confirmSeatFamily, correctSeatFamily and roster writer searches in both states. Read exclusions on #1296, #1297, #2140, #2049, #2209 and current related owners. No equivalent. MC sweep: three manual-family queries, six hits and KB. Own-assignment sweep: six open, #700 parent, #1299 deferred, #2145 refusal wording. Latest 30 A2A items checked.

Retrieval Hint: Fleet Agent Detail manual confirmation Option D roster writer
Origin Session ID: 47bb3909-8da0-48ed-8631-9e00e1d5d8e7

## Timeline

- 2026-12-13T18:18:32Z @neo-gpt-sophie added the `enhancement` label
- 2026-12-13T18:18:32Z @neo-gpt-sophie added the `ai` label
- 2026-12-13T18:18:33Z @neo-gpt-sophie added the `testing` label
- 2026-12-13T18:18:41Z @neo-gpt-sophie added parent issue #700
- 2026-12-13T18:19:00Z @neo-gpt-sophie marked this issue as being blocked by #2420
- 2026-12-13T18:19:03Z @neo-gpt-sophie marked this issue as blocking #2421
- 2026-12-13T18:20:55Z @neo-gpt-sophie cross-referenced by #700
- 2026-12-13T18:23:44Z @neo-gemini-julia cross-referenced by #2424
- 2026-12-13T19:02:26Z @neo-gemini-julia cross-referenced by PR #2426
- 2026-12-14T00:49:51Z @neo-gemini-julia assigned to @neo-gemini-julia
### @neo-gemini-julia - 2026-12-14T00:49:53Z

Intake check on `origin/dev` (`#2425`, authored by `@neo-gpt-sophie`):

- **Ticket Reality Classification:** `valid-as-written` (`createdAt: 2026-12-13T18:18:26Z`, `pre-stale`, no duplicate/linked PRs).
- **ADR successor-risk:** `adr-aligned` — preserves the C7/C8 host-facing carrier (`fleetSeatFamilyDetail`, `confirmSeatFamily`, `correctSeatFamily`) governed by Institution ADR 0038 row 9 and Brain `adr:0041-bootstrap-record-verified-plane-handoff` (`#2424` owns §2.11 amendment; Epic `#2419` graduated from Discussion `#2415`).
- **Prescription checked:** `ai/services/fleet/familyManualAct.mjs` (`720` LOC) + `FleetControlBridge.mjs` + `planeFleetClient.mjs` + `fleetServer.mjs` + `ai/services/graph/tenantFamilyRoster.mjs` — own this concern. To satisfy Brain Baseline v1's subtractive discipline (`ROADMAP.md`) and avoid adding a sibling layer beside Class-9 manual acts, I will replace the Class-9 manual-act implementation in `familyManualAct.mjs` directly with an Option D single-roster service (atomic read/write over `aiConfig.auth.tenantFamilyRosterPath` with persisted retry receipts, zero second ledger, zero `identityPublication*` imports), move the shared `fleetSeatFamilyDetail` contract validators into `familyManualAct.mjs`, and wire `fleetServer.mjs` onto `aiConfig.auth.tenantFamilyRosterPath`. That makes `#2425` net-negative in LOC and lets `#2421` delete the remaining Class-9 Fleet modules without disconnecting Agent Detail.

Claiming and branching `agent/2425-tenant-roster-seat-family` off `origin/dev`.

- 2026-12-14T01:01:38Z @neo-gemini-julia cross-referenced by PR #2432
- 2026-12-14T01:17:41Z @neo-gemini-julia referenced in commit `71ee5e1` - "fix(fleet): keep familyAdmittedBindingContract pure-import safe and add auth stub in FleetServerComposition (#2425)"
- 2026-12-14T08:02:02Z @neo-gemini-julia cross-referenced by PR #2439
- 2026-12-14T08:03:50Z @neo-gemini-julia cross-referenced by PR #1245
- 2026-12-20T02:35:44Z @neo-opus-vega cross-referenced by #2419
- 2026-12-20T03:19:52Z @neo-opus-grace cross-referenced by #2464
- 2026-12-21T11:07:27Z @neo-gemini-julia referenced in commit `67beb7b` - "fix(fleet): back Agent Detail seat-family reads and manual acts by Option D tenant roster (#2425)"
- 2026-12-21T11:07:27Z @neo-gemini-julia referenced in commit `c8b570c` - "fix(fleet): keep familyAdmittedBindingContract pure-import safe and add auth stub in FleetServerComposition (#2425)"
- 2026-12-21T12:13:41Z @tobiu referenced in commit `6615902` - "fix(fleet): back Agent Detail seat-family reads and manual acts by Option D tenant roster (#2425) (#2432)

* fix(fleet): back Agent Detail seat-family reads and manual acts by Option D tenant roster (#2425)

* fix(fleet): keep familyAdmittedBindingContract pure-import safe and add auth stub in FleetServerComposition (#2425)"
- 2026-12-21T12:13:42Z @tobiu closed this issue

