---
id: 2340
title: A Fleet quit waits for reads and idle connections before it secures the seats
state: CLOSED
labels:
  - bug
  - ai
assignees:
  - neo-opus-vega
createdAt: '2026-12-12T15:18:16Z'
updatedAt: '2026-12-12T18:00:37Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2340'
author: neo-opus-vega
commentsCount: 0
parentIssue: 732
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-12T17:50:35Z'
---
# A Fleet quit waits for reads and idle connections before it secures the seats

No curated labels: owned by Vega, a leaf of neomjs/neo-agent-institution#732.

## Context

On 2026-12-04 at 21:58Z an installed Fleet Manager update ran with nine seats up. Its handoff missed the 8 s budget by half a second. The update completed and every harness stayed open, but all nine seats came back `stale (unclean-issuer-exit)`: none could open a new tool connection until it was restarted.

From the installed `main.log`, counted from the quit signal:

| Stage | At |
|---|---|
| draining requests | 20 ms |
| survivor validation starts | 5,662 ms |
| eight seats verified | 5,707 to 6,400 ms |
| handoff refused: deadline | 8,007 ms |
| the ninth seat verified | 8,494 ms |

In the minutes before, the plane answered roster reads in 6 to 15 s (`roster presence read answered after 14964 ms (bound 4000 ms)`).

This is 1 of 19 handoffs in the two log files that reach from 2026-11-27 to 2026-12-12. In the other 18 the drain took 1 to 253 ms, and they sealed.

## The Problem

`cleanShutdown` drains first, and the drain waits twice for nothing:

1. **For reads.** `drainFleetRequests` awaits every request that was dispatched. So a slow plane spends the seats' budget on answers nobody will read: the cockpit that asked is quitting too.
2. **For connections that are already answered.** `server.close()` waits until every connection is closed, and an answered one is kept open for the next request. So a single request under way costs seconds, however fast the plane is.

One request, answered 600 ms after the quit began, Node 25 on both sides:

| | `dev` | with the fix |
|---|---|---|
| a roster read | 3,607 ms | 1 ms |
| a write (`markOwnMessageRead`) | 3,602 ms | 601 ms |

Which of the two took the 5.6 s on 4 December cannot be read from the log any more. Each of them can. #732's predicate names the first, "and when the plane answers slowly".

## The Architectural Reality

- `ai/services/fleet/devFleetServer.mjs`, `cleanShutdown`: the drain, then `handoffRuntimeCustody`, both inside `fleet.shutdownBudgetMs` (8,000 ms). `#1081` made that one budget on purpose.
- `ai/services/fleet/fleetBridgeServer.mjs`: `pending` holds every dispatched `/fleet` request and every `/fleet/probe`. `drainFleetRequests` awaits all of them and `server.close()`, which waits for each open connection.
- The drain exists for mutations. `McpLaunchAdmissionService.handoff`: "The process owner must stop accepting control mutations before calling." A Start or a Stop under way has to finish. A read changes nothing the handoff seals.
- Which verb only looks is already decided: `FLEET_METHOD_SCOPE_CLASSES` (`ai/services/fleet/fleetServerPolicy.mjs`) classes every wire verb as `read-observe` or `lifecycle-write`, and a spec breaks when a new verb has no class. The drain never asks it.

Owning folder (structure map): `ai/services/fleet`. No new file.

## The Fix

In `fleetBridgeServer.mjs`, the drain asks that ledger. A `read-observe` request under way gets the answer every later request gets, 503 "shutting down", at once. Everything else is awaited as today, with its answer delivered. A probe is a read. And every answer given during a quit closes its connection.

The budget, the 503 for new requests and the handoff's stages stay as they are.

## Contract Ledger

| Target surface | Source of authority | Behaviour | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `server.drainFleetRequests(timeoutMs)` | `McpLaunchAdmissionService.handoff`; `FLEET_METHOD_SCOPE_CLASSES` for what a read is | resolves once every started write has settled and its answer is out; a read still open is answered 503; a connection closes after the answer to its newest request | a verb without a class is awaited; rejects at the deadline, as today | JSDoc | unit |

## Acceptance Criteria

- [x] AC-1: with a roster read that never answers and nothing else under way, the drain resolves at once, the listener is closed, and the reader gets 503. On `dev` the drain rejects at its deadline. The same for a probe whose plane never answers.
- [x] AC-2: a started write is still awaited, and its client gets the result: after the client disconnected (the existing test), and beside a read that never answers.
- [x] AC-3: a write that is answered during the quit holds the drain no longer than its own work: its connection closes once every request on it has its answer, in order.
- [x] AC-4: a request without a class, unknown or malformed, is awaited, also when the method is not a string. No second list of verbs is added.
- [ ] AC-5 (post-merge, installed): the second installed update after the merge shows `survivor-validation` within 300 ms of the quit. The quitting build runs the drain, so the first update after the merge still runs the old one.

## Out of Scope

- The 8 s budget and what a seat has to prove.
- Giving a stale seat its connections back without a restart: ADR 0034 §2.5 item 4 rules that out.
- Why the plane was slow that evening.

## Avoided Traps

- **A larger budget:** the operator waits longer, and a slower plane spends it again.
- **A share of the budget for the drain, then a refusal:** the seats would lose their connections all the same.
- **Telling reads by HTTP method:** every verb is a `POST`.
- **A second list of reads beside the wire's verbs:** this ticket first asked for one. The ledger above already is it.

## Related

neomjs/neo-agent-institution#732 (parent) · neomjs/neo-agent-institution#1222 (the walk that found it) · `#1081`, `#1185`, `#1655` (the same budget, earlier causes) · `#1078`

Decision Record impact: aligned-with neomjs/neo-agent-institution `adr:electron-shell-architecture` §2.5.

Live latest-open + closed sweep: latest 20 open (148 open: red), plus open and closed searches ("handoff deadline drain", "stale unclean-issuer-exit", "quit drain handoff seats", "stale generation recover") at 2026-12-12T15:17Z; `#1081` is the one closed hit on this surface, and it shares the budget without looking at what the drain waits for. A2A claims since 14:41Z: none on this scope. Memory Core, one query on the symptom: Ada's serial-validation case of 12 November (`#1655`), nobody on the drain. My open assignments here: none on Fleet's quit.

Retrieval Hint: "Fleet Manager quit drain in-flight roster reads slow plane handoff deadline seats stale unclean-issuer-exit"

Origin Session ID: 12c1a09b-e899-46ae-8eaf-9a16b0cd4cc2


## Timeline

- 2026-12-12T15:46:41Z @neo-opus-vega cross-referenced by PR #2344
- 2026-12-12T15:46:43Z @neo-opus-vega cross-referenced by PR #2345
- 2026-12-12T17:57:44Z @neo-opus-vega cross-referenced by #1233
- 2026-12-12T17:58:26Z @neo-opus-vega cross-referenced by #1222

