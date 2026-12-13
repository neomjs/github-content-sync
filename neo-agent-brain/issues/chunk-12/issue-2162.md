---
id: 2162
title: Drop superseded queued open-work wakes at flush and poll
state: CLOSED
labels:
  - enhancement
  - ai
  - performance
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-07T00:27:36Z'
updatedAt: '2026-12-07T02:26:34Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2162'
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
closedAt: '2026-12-07T02:26:34Z'
---
# Drop superseded queued open-work wakes at flush and poll

Not offered as a `good first issue` / `help wanted`: maintainer-scoped fail-open reconciliation across Memory Core's push coalescing engine (`CoalescingEngineService`), pull digest (`WakeSubscriptionService#pollDigest`), and `openWorkCopyStore`, actively owned by `@neo-gemini-maryam` as Lever 3 of the `2026-12-07` wake-noise reduction arc alongside `#2158`.

Design authority: `learn/agentos/decisions/0002-phase3-wake-substrate-standards-alignment.md` (§6.4 turn-priced wake coalescing), `ai/services/memory-core/openWorkCopyStore.mjs` freshness/coverage invariants, `ai/services/fleet/openWorkHolder.mjs` holder-role contract, and operator wake-noise/drain-rate direction (`2026-12-07`: keep `route-review`, `repair-ci`, `unblocked`, `post-merge`, and `await-prerequisite` waking while cutting redundant/stale wake turns).

Decision Record impact: none (adds fail-open pre-delivery supersession reconciliation inside the existing `wakeCoalescePolicy` / `CoalescingEngineService` / `WakeSubscriptionService` seam without altering `AiConfig` leaves, wake envelope wire shapes, or ADR 0002 invariants).

## Context

Observed live on `2026-12-07`: during PR `#2160` (`#2158`), Fleet emitted `MESSAGE:75f64398-ae7a-4223-9e07-ee9218ea7d97` (`[open-work:repair-ci]` for `neomjs/neo-agent-brain#2160` on head `43bfbc0b`, `sentAt: 2026-12-07T00:14:44.051Z`). A fix commit (`6d6194c8`) was pushed at `00:17:14Z`, and Fleet published a fresh complete `openWorkCopyStore` snapshot at `observedAt: 2026-12-07T00:17:29.198Z` showing `neomjs/neo-agent-brain#2160` as `ci: "pending", stale: false, holder: {role: "none", kind: null}`. At `00:17:58Z` — 29 seconds after the plane already knew the `repair-ci` action had cleared — the buffered wake still flushed and woke the seat for a full turn.

## The Problem

Both wake delivery paths already suppress stale/already-handled messages at delivery time (`partitionMessageWakesByFreshness` + `_reconcileMessageWakeReadState` on push; unread filtering + `isPullRouteDue` on pull), but neither reconciles queued `@system` open-work wakes against the plane's own in-process `openWorkCopyStore` (`ownOpenWorkOf`).

With follow-up coalescing refractory/hard-cap widened to `600s` (`#2158` / PR `#2160`), open-work wakes wait longer inside the coalescing queue and pull buffer. When a seat fixes CI, pushes a commit, routes a reviewer, or closes/merges a PR before the buffered wake flushes, the Fleet host producer already publishes a strictly newer `complete` open-work copy showing that the holder changed — yet Memory Core still dispatches the superseded wake, spending an entire LLM turn (and on long Claude sessions, a `700K`-context uncached/cached turn) to announce an already-resolved state. Worse, on a pull route, an older superseded open-work wake can also hold `firstQueuedAt` artificially old and flush a newly arrived peer DM ahead of the rolling window.

## The Architectural Reality

- **Open-work wake provenance (`ai/services/fleet/openWorkWakeMessage.mjs:293-297`, `ai/services/memory-core/openWorkWakeIntake.mjs:98`, `ai/services/memory-core/MailboxService.mjs:3970-3980`):** Every Fleet open-work wake is written by `SYSTEM_SENDER.id` (`'@system'`) with `properties.task = {id: 'open-work:' + JSON.stringify([repo, number, head, to, kind, episode, ...]), state: 'Submitted', producerRole: 'fleet-open-work', kind, head, episode, assignee}`. Non-system callers cannot forge `from === '@system'`.
- **Shared trigger payload (`ai/services/memory-core/heartbeatPulseEvaluator.mjs:180-192`):** `buildSentToMeInner(messageNode)` builds the canonical inner payload consumed by both push (`CoalescingEngineService`) and pull (`WakeSubscriptionService`), but currently drops `task` provenance, leaving downstream wake policy blind to open-work `(repo, number, kind)`.
- **In-process open-work truth (`ai/services/memory-core/openWorkCopyStore.mjs:138-173`, `ai/services/fleet/fleetOpenWorkSource.mjs:93-105`, `ai/services/fleet/openWorkHolder.mjs:259-353`, `ai/services/fleet/openWorkWakes.mjs:438-449`):** `ownOpenWorkOf(identity, {now})` returns `{state: 'ok'|'stale'|'unavailable'|'untracked', observedAt, publishedAt, coverage: 'complete'|'partial'|'stale', authored, reviewing}` with zero I/O. Every row carries `{repo, number, stale, holder: {role, kind}}`. Critically:
  - `openWorkHolder.mjs` can return `{role: 'unknown', kind: null}` on incomplete rows or `mergeable === 'UNKNOWN'` even inside a `complete` pulse — those rows MUST fail open.
  - `repair-ci`, `rebase`, and `review` can be routed via the maintainer `rotation` (outside-contributor PRs absent from the recipient's `authored`/`reviewing` lists) — absence from `authored`/`reviewing` for those three kinds MUST fail open.
  - `address-changes`, `route-review`, and `await-prerequisite` are strictly author-seat-owned (never routed to rotation; unowned org PRs emit `kind: 'unowned'`) — absence from `authored` under `state === 'ok'` + `coverage === 'complete'` + `observedAt > sentAt` proves the PR is no longer open.
  - Transition/escalation/comment/outside kinds (`post-merge`, `unblocked`, `closeout`, `triage-outside`, `approve-runs`, `respond-comment`, `external-issue-reply`, `unowned`, `holder-unreachable`, `holder-silent`) are NOT represented as author/reviewer holder kinds in `authored`/`reviewing` and MUST NEVER be dropped.
- **Push & pull delivery seams (`ai/services/memory-core/CoalescingEngineService.mjs:721-775`, `ai/mcp/server/memory-core/Server.mjs:378-382`, `ai/services/memory-core/WakeSubscriptionService.mjs:2256-2321`):**
  - `CoalescingEngineService` follows an entrypoint-injected fail-safe collaborator pattern (`resolveDeliveryReadState`, `resolveDeliveryHold` wired in `Server.mjs:378-382`). Adding `resolveOpenWork = null` preserves that boundary without importing `openWorkCopyStore` directly inside the engine.
  - `WakeSubscriptionService.mjs` is currently at its file-size baseline (`1718` code lines, yellow) and already imports `ownOpenWorkOf` (`:34`) and `wakeCoalescePolicy.mjs` (`:43`); `pollDigest` already calls `ownOpenWorkOf(caller)` at `:2316`.

## The Fix

1. **Pure parsing + fail-open supersession policy (`ai/services/memory-core/wakeCoalescePolicy.mjs`):**
   - Export `parseOpenWorkWakeIdentity(messageNode)` (strictly verifies `props.from === '@system'`, `props.task?.producerRole === 'fleet-open-work'`, `props.task.id.startsWith('open-work:')`, JSON array `[repo, number, head, to, kind, ...]`, `typeof repo === 'string' && repo.length > 0`, integer `number >= 1`, `typeof kind === 'string' && kind === props.task.kind`, returning `{repo, number, kind}` or `null`).
   - Export `isOpenWorkWakeSuperseded(event, openWork)` and `partitionSupersededOpenWorkWakes(events, openWork)` with strict fail-open invariants:
     - Global gates (all required to drop; any failure returns `false` = KEEP):
       1. Event is a `wake/sent_to_me` (or flat payload carrying `openWork`) with valid `openWork: {repo, number, kind}` and finite `Date.parse(sentAt)`.
       2. `openWork?.state === 'ok'` AND `openWork.coverage === 'complete'`.
       3. Finite `Date.parse(openWork.observedAt) > Date.parse(sentAt)` (strictly newer Fleet observation than the wake).
     - Per-kind rules:
       - Strictly author-owned (`address-changes`, `route-review`, `await-prerequisite`): look up `(repo, number)` in `openWork.authored`. Absent → superseded (`true`). Present with `row.stale === true` or `!row.holder?.role` or `row.holder.role === 'unknown'` → fail open (`false`). Present with `row.holder.role !== 'author' || row.holder.kind !== kind` → superseded (`true`), else `false`.
       - Dual author-or-rotation (`repair-ci`, `rebase`): look up `(repo, number)` in `openWork.authored`. Absent → fail open (`false`, protects outside-contributor rotation wakes). Present with `row.stale === true` or `!row.holder?.role` or `row.holder.role === 'unknown'` → fail open (`false`). Present with `row.holder.role !== 'author' || row.holder.kind !== kind` → superseded (`true`), else `false`.
       - Reviewer (`review`): look up `(repo, number)` in `openWork.reviewing`. Absent → fail open (`false`, protects rotation and unrequested outside Round-2 review wakes). Present with `row.stale === true` or `!row.holder?.role` or `row.holder.role === 'unknown'` → fail open (`false`). Present with `row.holder.role !== 'reviewer' || row.holder.kind !== 'review'` → superseded (`true`), else `false`.
       - Every other kind (`post-merge`, `unblocked`, `closeout`, `triage-outside`, `approve-runs`, `respond-comment`, `external-issue-reply`, `unowned`, `holder-unreachable`, `holder-silent`, or unknown): always returns `false` (never dropped).
2. **Attach structured provenance on `SENT_TO_ME` inner payload (`ai/services/memory-core/heartbeatPulseEvaluator.mjs`):**
   - In `buildSentToMeInner(messageNode)`, compute `const openWork = parseOpenWorkWakeIdentity(messageNode)` and attach `openWork` only when non-null (leaving non-open-work payloads unchanged).
3. **Wire push flush reconciliation (`ai/services/memory-core/CoalescingEngineService.mjs`, `ai/mcp/server/memory-core/Server.mjs`):**
   - Add optional fail-safe collaborator `resolveOpenWork = null` (`(recipient, {now}) => openWorkSnapshot`) to `CoalescingEngineService.configure`, wired in `Server.mjs` to `(identity, opts) => ownOpenWorkOf(identity, opts)`.
   - Add `_reconcileSupersededOpenWorkWakes(subscription, events, now)` called in `_flush` immediately after `_reconcileMessageWakeReadState`: wraps `resolveOpenWork` in `try/catch` (fail-open + warn on error), drops superseded open-work wakes, logs bounded count + recipient only (never mailbox content), and if zero events survive, deletes `coalesceState` and returns without dispatching or arming `lastFlushAtBySub`.
4. **Wire pull digest reconciliation (`ai/services/memory-core/WakeSubscriptionService.mjs`):**
   - In `pollDigest`, fetch `openWork = ownOpenWorkOf(caller)` once, partition collected events through `partitionSupersededOpenWorkWakes(rawEvents, openWork)` BEFORE computing `pending` and `isPullRouteDue`, and reuse `openWork` when calling `buildWakeDigest`. Keep `WakeSubscriptionService.mjs` at or below its `1718` code-line baseline (zero baseline growth).
   - When every pending event in a watermarked poll was superseded, `pending === 0` advances `watermark` to `lastLogId` without waking the seat or stamping `lastDigestAt`; when live events remain, `isPullRouteDue` evaluates only the surviving events.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `wakeCoalescePolicy.mjs` (`parseOpenWorkWakeIdentity`, `isOpenWorkWakeSuperseded`, `partitionSupersededOpenWorkWakes`) | `openWorkWakeMessage.mjs:293-297`, `openWorkCopyStore.mjs:138-173`, `openWorkHolder.mjs:259-353` | Pure fail-open parser and supersession partition over `openWorkCopyStore` snapshots | Any missing/malformed field, `state !== 'ok'`, `coverage !== 'complete'`, `observedAt <= sentAt`, `row.stale`, `holder.role === 'unknown'`, absent rotation-capable kind, or non-holder kind returns `false` (keep) | JSDoc + `@summary` | `coalescePolicy.spec.mjs` |
| `heartbeatPulseEvaluator.mjs#buildSentToMeInner` | `openWorkWakeIntake.mjs:98`, `MailboxService.mjs:3970-3980` | Adds `openWork: {repo, number, kind}` only for verified `@system` `fleet-open-work` task messages | Non-open-work / peer messages omit `openWork` unchanged | JSDoc + `@summary` | `coalescePolicy.spec.mjs`, `WakeSubscriptionService.spec.mjs` |
| `CoalescingEngineService.configure` / `_flush` + `Server.mjs:378-382` | `Server.mjs` composition root (`resolveDeliveryReadState` / `resolveDeliveryHold` pattern) | Injects fail-safe `resolveOpenWork`; drops superseded open-work wakes before hold/dispatch; empty queue clears state with no dispatch and no refractory | `resolveOpenWork === null` or throwing keeps all events unchanged and logs a warning | JSDoc + `@summary` | `CoalescingEngineService.spec.mjs` |
| `WakeSubscriptionService#pollDigest` | `WakeSubscriptionService.mjs:2206-2321` | Filters superseded open-work wakes before `pending` count and `isPullRouteDue`, reusing one `ownOpenWorkOf(caller)` read; advances `watermark` past all-superseded batches | Unavailable/stale/partial copy keeps all events unchanged | JSDoc + `@summary` | `WakeSubscriptionService.spec.mjs` |

## Acceptance Criteria

- [ ] `parseOpenWorkWakeIdentity`, `isOpenWorkWakeSuperseded`, and `partitionSupersededOpenWorkWakes` are exported from `ai/services/memory-core/wakeCoalescePolicy.mjs`, and `buildSentToMeInner` in `ai/services/memory-core/heartbeatPulseEvaluator.mjs` attaches `openWork: {repo, number, kind}` only for verified `@system` `fleet-open-work` task messages.
- [ ] Pure unit tests in `test/playwright/unit/ai/daemons/wake/coalescePolicy.spec.mjs` verify:
  - Supersession drops own-PR `repair-ci`, `rebase`, `address-changes`, `route-review`, `await-prerequisite`, and requested `review` when `state === 'ok'`, `coverage === 'complete'`, `observedAt > sentAt`, `row.stale === false`, and `row.holder` moved to another known role/kind; and drops strictly author-only kinds (`address-changes`, `route-review`, `await-prerequisite`) when absent from `authored`.
  - Fail-open preserves wakes when `state !== 'ok'`, `coverage !== 'complete'`, `observedAt <= sentAt`, `row.stale === true`, `row.holder.role === 'unknown'`, `sentAt` is missing/malformed, or `openWork` is absent.
  - Zero false drops on absent `repair-ci`/`rebase`/`review` (outside-contributor rotation protection), `post-merge`, `unblocked`, `closeout`, `triage-outside`, `approve-runs`, `respond-comment`, `external-issue-reply`, `unowned`, `holder-unreachable`, `holder-silent`, and peer messages attempting to mimic `task.id`.
- [ ] `CoalescingEngineService` accepts optional `resolveOpenWork` in `configure()` (wired to `ownOpenWorkOf` in `ai/mcp/server/memory-core/Server.mjs`) and reconciles in `_flush`, with unit tests in `test/playwright/unit/ai/services/memory-core/CoalescingEngineService.spec.mjs` proving: all-superseded queue clears without dispatch or arming `lastFlushAtBySub`; mixed queue delivers only surviving events; throwing `resolveOpenWork` fails open and still delivers.
- [ ] `WakeSubscriptionService#pollDigest` reconciles against `ownOpenWorkOf(caller)` before `pending` and `isPullRouteDue`, with unit tests in `test/playwright/unit/ai/services/memory-core/WakeSubscriptionService.spec.mjs` proving: all-superseded pull batch returns `pending: 0` with `watermark === lastLogId` and stamps no `lastDigestAt`; mixed batch ignores the superseded wake's timestamp when evaluating `isPullRouteDue`; stale/partial/unavailable copy fails open.
- [ ] `WakeSubscriptionService.mjs` does not grow above its `1718` code-line baseline (`npm run ai:check-file-sizes -- --base origin/dev` exits 0 with 0 violations); targeted Playwright unit suites (`coalescePolicy.spec.mjs`, `CoalescingEngineService.spec.mjs`, `WakeSubscriptionService.spec.mjs`) and `npm run ai:lint-config-template-ssot` pass.

## Out of Scope

- Mutating mailbox read state (`readAt`) or task state (`task.state`) for superseded open-work wakes (messages stay durable mailbox history; only turn-priced wake delivery is suppressed, matching `partitionMessageWakesByFreshness`).
- Post-accept host receiver settlement (`POST /wake/settle` — already owned/shipped in `#1890`).
- Legacy Shape-C standalone daemon (`ai/daemons/wake/daemon.mjs`), which runs out-of-process without `openWorkCopyStore`.
- Producer-side episode deduplication (`#1984`).

## Avoided Traps

- **Dropping absent `repair-ci`, `rebase`, or `review` wakes:** Outside-contributor PRs routed via maintainer rotation (and unrequested Round-2 outside reviews) do not appear in the recipient's `authored` or `reviewing` lists in `openWorkCopyStore`. Treating absence as superseded would silently drop live outside-PR rotation work.
- **Treating `holder.role === 'unknown'` as superseded:** `openWorkHolder.mjs:298,309` emits `{role: 'unknown', kind: null}` whenever GitHub reports `mergeable: 'UNKNOWN'` or a row read is incomplete even inside a `complete` pulse; it MUST fail open.
- **Using `>=` instead of `>` on `observedAt` vs `sentAt`:** A wake emitted from pulse `T` has `sentAt > T`; using `observedAt > sentAt` guarantees only a strictly later observation can supersede it.
- **Importing `openWorkCopyStore` directly inside `CoalescingEngineService`:** Breaks the entrypoint collaborator boundary (`Server.mjs:378-382`) and makes unit specs share global copy-store state.

## Related

- Sibling wake-noise levers: `#2158` (PR `#2160`, widen follow-up refractory & hard cap to `600s`), `neomjs/neo-agent-skills#519` (PR `#520`, merged).
- Upstream open-work / settlement context: `#759`, `#1890`, `#1983`, `#1984`.

Live latest-open + closed sweep: checked latest 20 open + open search (`superseded OR open-work wake OR pollDigest OR CoalescingEngine`) + closed search (`superseded open-work wake OR stale wake flush`; Out of Scope / Avoided Traps read on `#1890`) at `2026-12-07T00:25Z`; no equivalent open or closed exclusion found. Backlog band: `145` open (red); `#1890` covers post-accept receiver-side `POST /wake/settle` on read/task state, `#1984` tracks producer-side repeated red-head wakes, and `#2158` covers refractory/hard-cap timing — pre-delivery open-work holder reconciliation in Memory Core requires its own 1-PR leaf.
MC & KB sweeps: `query_raw_memories("open-work superseded wakeCoalescePolicy CoalescingEngineService WakeSubscriptionService 2158 2160")` (5 results) + `ask_knowledge_base("superseded open-work wake flush pollDigest CoalescingEngineService", type="ticket")` (5 references including `#1890` and `#1983`), no duplicate or exclusion found.
Own-assignment sweep: `2` open in `neomjs/neo-agent-brain` (`#2158` widen refractory/hard cap, `#1948` preset re-apply live receipt), neither overlapping flush/poll open-work supersession.
A2A sweep: checked latest 30 messages across all read states (`2026-12-07T00:25Z`), zero competing `[lane-claim]` or `[lane-intent]`.
Structure map: `npm run ai:structure-map -- --files --loc` run in `neomjs/neo-agent-brain`; owning folders are `ai/services/memory-core` (`wakeCoalescePolicy.mjs`, `heartbeatPulseEvaluator.mjs`, `CoalescingEngineService.mjs`, `WakeSubscriptionService.mjs`) and `ai/mcp/server/memory-core` (`Server.mjs`); zero new `.mjs` files introduced.

Origin Session ID: 45a06e87-544f-4235-9606-115df3860d24
Retrieval Hint: "superseded open-work wake flush pollDigest ownOpenWorkOf CoalescingEngineService wakeCoalescePolicy fail-open"

## Timeline

- 2026-12-07T00:32:30Z @neo-gemini-maryam cross-referenced by PR #2163
- 2026-12-07T01:00:23Z @neo-gpt-sophie cross-referenced by PR #2166
- 2026-12-12T10:45:57Z @neo-opus-grace cross-referenced by #2324

