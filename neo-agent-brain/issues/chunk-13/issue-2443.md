---
id: 2443
title: Add native Antigravity session sunset rotation (SESSION_ROTATE)
state: CLOSED
labels:
  - enhancement
  - ai
  - model-experience
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-15T08:20:58Z'
updatedAt: '2026-12-22T14:28:04Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2443'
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
closedAt: '2026-12-22T14:28:04Z'
---
# Add native Antigravity session sunset rotation (SESSION_ROTATE)

Not a `good first issue` / `help wanted`: host harness lifecycle, signed wake receiver, and native Antigravity sidecar rotation internals (owned Antigravity slice under #2399).

## Context

Per Tier 2.5 transport-split alignment on #2399 (`#issuecomment-7688489165`, `@neo-gemini-maryam` + `@neo-gpt-euclid`), this leaf delivers the **Antigravity (`antigravity`)** native `SESSION_ROTATE` transport while keeping #2399 open for the Codex Desktop (`codex-desktop`) sibling slice and final cross-family live receipt.

Live latest-open + closed sweep: checked latest 30 open issues + open/closed search (`antigravity rotation OR SESSION_ROTATE`, `Out of Scope` / `Avoided Traps` verified on `#2399`, `#1880`, `#1706`, `#1682`) at `2026-12-15T08:17Z` (100+ open issues, red band — split leaf under #2399 so merging Antigravity does not close Codex Desktop prematurely); A2A claim sweep (`list_messages`, 30 rows, 0 overlapping Brain claims); `query_raw_memories` + `ask_knowledge_base(type='ticket')` checked; own open assignments (`#2433`, `#1948`) checked; `npm run ai:structure-map -- --files --loc` verified (`ai/daemons/wake`, `ai/services/fleet`, `ai/services/memory-core`).

## The Problem

1. Managed Antigravity seats enrolled in native primary-session wakes (`antigravityWakeSidecar.mjs`) still receive `rotationRoute: null` on Fleet Start because:
   - `ai/services/fleet/FleetManager.mjs:917-926` omits `primarySession` when arming `routeClass: 'rotation'`.
   - `ai/services/fleet/armFleetSeatWake.mjs:110,119` admits `primary-session` only for `routeClass === 'wake'`.
   - `ai/services/memory-core/WakeSubscriptionService.mjs:1486,1743` rejects `primary-session` subscriptions for `SESSION_ROTATE`.
   - `ai/daemons/wake/buildReceiverManifest.mjs:344,355` and `ai/daemons/wake/receiver.mjs:312,347-353` reject `session/rotate` on `primary-session` routes.
2. Consequently, Antigravity seats cannot automatically open a fresh conversation after `/session-sunset` (or declare timed handovers via `wakeAt`, which `sunsetReceipt.mjs:132` gates on an active `SESSION_ROTATE` route).

## The Architectural Reality

Verified on `neomjs/neo-agent-brain` `origin/dev` (`92024e21`):

- **Sidecar capability:** Every managed Antigravity instance already runs `ai/daemons/wake/antigravityWakeSidecar.mjs` with attested App ancestry (`appPid`, `appStart`, `appBundle`, `instanceHome`), validated loopback `ANTIGRAVITY_LS_ADDRESS`, and injected `ANTIGRAVITY_CSRF_TOKEN`.
- **Correct creation API (`CreateConversation`, NOT `agentapi new-conversation`):** The shared `neo-primary-session` sidecar config carries a synthetic sidecar `projectId`, and `agentapi new-conversation` has no `--project-id` flag — calling it from the sidecar would create conversations in the wrong project. By contrast, Antigravity's documented Connect HTTP+JSON RPC `POST http(s)://$ANTIGRAVITY_LS_ADDRESS/product.v1.ConversationService/CreateConversation` explicitly takes `{projectId, model, tags, prompt: [{text}]}`, scoping creation strictly to the Fleet-proven seat `config.projectId` and returning `{conversation: {id, metadata, state}}`.
- **Model preservation:** `CreateConversation` defaults to `"flash"` when `model` is omitted. Every Antigravity `transcript.jsonl` `PLANNER_RESPONSE` (`source: 'MODEL'`) carries the exact active `model` ID (e.g. `gemini-4-neon-xhigh`). Rotation must read the seat's last-run model from its canonical transcript and fail closed if unavailable — never silently downgrading to `"flash"`.
- **Root tracking (`starts.json`):** `antigravitySessionWake.mjs:823` refuses wakes whenever an untracked root exists in `conversation_summaries.db`. Newly rotated conversations must be registered via `starts.json` under `withStartsLocks` so `latestAntigravityWakeTarget` and subsequent `SessionStart`/`PreInvocation` hooks bind seamlessly.
- **Multi-route isolation:** Adding a second `primary-session` route (`admits: 'session/rotate'`) alongside the seat's `wake/digest` route requires filtering `admits === 'wake/digest'` in `antigravityWakeHook.mjs:28-33` and `fleetPrimarySessionWake.mjs:173-176` (`consumeNativeWakePrompt`), and keeping rotation spooling isolated (`<seat>.rotate.request.json`) from wake pointers.
- **Dependency & file-size constraints:** `receiver.mjs` must stay graphless/SQLite-free (`receiverDependencyClosure.spec.mjs`), and baseline-ratcheted files (`WakeSubscriptionService.mjs`, `FleetManager.mjs`, `receiver.mjs`) must not grow beyond `.github/file-size-baseline.json`.

## The Fix

1. **Subscription, Arming & Manifest Admission** (`WakeSubscriptionService.mjs`, `armFleetSeatWake.mjs`, `FleetManager.mjs`, `buildReceiverManifest.mjs`, `receiver.mjs`):
   - Admit `SESSION_ROTATE` on `primary-session` subscriptions in `WakeSubscriptionService.mjs` (retaining `a2a-webhook` and no-host-coordinates guards).
   - Arm `routeClass: 'rotation'` via `primary-session` in `armFleetSeatWake.mjs` + `FleetManager.mjs` when native `primarySession` is enrolled for `antigravity` (un-enrolled Antigravity seats remain `null` — never falling back to unmeasured `osascript`).
   - Admit `admits: 'session/rotate'` for `antigravity` `primary-session` routes carrying canonical `projectId` + `projectRoot` in `buildReceiverManifest.mjs` and `receiver.mjs` (fail-closed for other families or incomplete metadata).
   - Filter `admits === 'wake/digest'` in `antigravityWakeHook.mjs` and `fleetPrimarySessionWake.mjs#consumeNativeWakePrompt` so both routes coexist cleanly.
2. **Isolated Rotation Spool & Receiver Dispatch** (`primaryWakeSpool.mjs`, `receiver.mjs`):
   - Add dedicated `<seat>.rotate.request.json` spool staging/outcome helpers in `primaryWakeSpool.mjs` (`stagePrimaryRotation`, `primaryRotationSpoolPath`, `readPrimaryRotationOutcome`).
   - Bypass desktop-focus (`screenLocked` / Claude `seatHolder`) gates for native `primary-session` rotations in `receiver.mjs`, preserve `rotationDeadline` expiry checks (settling already-delivered `.result` before failing `ROTATION_EXPIRED`), schedule `scheduleRotationRetry()` while pending, and settle terminal native rotation outcomes (`delivered`, `failed`, `unknown`) cleanly.
3. **Antigravity Native `CreateConversation` & Idempotent Reconciliation** (`antigravitySessionWake.mjs`, `fleetPrimarySessionWake.mjs`):
   - Add `readAntigravityLastRunModel`, `createAntigravityConversation`, `findAntigravityRotatedConversation`, `listAntigravityProjectRoots`, and `registerAntigravityRotatedRoot` in `antigravitySessionWake.mjs` (loopback-only URL validation, `O_NOFOLLOW` canonical transcript tail read, strict `projectId` match, fail-closed missing model/CSRF).
   - Add `drainAntigravityRotationRecord` in `fleetPrimarySessionWake.mjs` wired into `dispatchAntigravitySidecarRecords`:
     - Re-verify resident lease, manifest route, enrollment, and `rotationDeadline`.
     - Detect supersession (any post-accept non-fork root in `projectId`) → fail closed (`session-rotate-superseded`).
     - Detect busy current root (`CASCADE_RUN_STATUS_RUNNING`) → defer (`native-recipient:rotation-waiting-for-idle`) until idle or deadline.
     - Persist durable attempt state (`<seat>.rotate.json`) BEFORE calling `CreateConversation` with deterministic tag `neo-rotate:<recordKey>`, reconcile ambiguous crashes/timeouts via `ListConversations` (at-most-once guarantee — never double-creating a second session), register the new root in `starts.json`, and publish `.result`.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback / Refusal | Docs | Evidence |
|---|---|---|---|---|---|
| `WakeSubscriptionService` `primary-session` | `WakeSubscriptionService.mjs` | Admits `SENT_TO_ME` and `SESSION_ROTATE` on `a2a-webhook` | Rejects all other triggers and any host coordinates | JSDoc | `WakeSubscriptionService.spec.mjs` |
| `armFleetSeatWake` (`routeClass: 'rotation'`) | `armFleetSeatWake.mjs` | Arms `SESSION_ROTATE` via `primary-session` for enrolled `antigravity` seats | Un-enrolled Antigravity returns `null`; mismatched `primarySession` returns `unarmed` | JSDoc | `armFleetSeatWake.spec.mjs` |
| `loadWakeReceiverManifest` / `buildWakeReceiverManifest` | `receiver.mjs`, `buildReceiverManifest.mjs` | Admits `session/rotate` on `antigravity` `primary-session` with `projectId` + `projectRoot` | Rejects other families (`codex-desktop`) or missing `projectId`/`projectRoot` | JSDoc | `sessionRotation.spec.mjs`, `buildReceiverManifest.spec.mjs` |
| `dispatchAntigravitySidecarRecords` rotation drain | `fleetPrimarySessionWake.mjs`, `antigravitySessionWake.mjs` | Creates one conversation in `config.projectId` with last-run model via loopback `CreateConversation`, registers root in `starts.json`, works with locked screen | Defers while root is busy; fails closed on missing model, expiry, or supersession; reconciles ambiguous HTTP via tag before settling `unknown` | JSDoc | `antigravitySessionWake.spec.mjs`, `fleetPrimarySessionWake.spec.mjs`, `primarySessionReceiverIntegration.spec.mjs` |

## Decision Record impact

`none` (completes the Antigravity slice of #2399 / #1383 / #1735 without changing existing ADR boundaries).

## Acceptance Criteria

- [ ] `armFleetSeatWake` + `FleetManager.armSeatWake` arm a `SESSION_ROTATE` `primary-session` route for enrolled `antigravity` seats on Fleet Start without affecting un-enrolled seats or existing `wake/digest` routes/hooks.
- [ ] `WakeSubscriptionService`, `buildReceiverManifest`, and `loadWakeReceiverManifest` admit `SESSION_ROTATE` / `session/rotate` for `antigravity` `primary-session` routes with canonical `projectId` + `projectRoot` and fail closed on other families or incomplete metadata.
- [ ] Receiver dispatches native `session/rotate` via isolated `<seat>.rotate.request.json` spool without requiring an unlocked screen or window focus, enforces `rotationDeadline`, and settles `delivered` / `failed` / `unknown` cleanly while keeping `receiver.mjs` graphless/SQLite-free.
- [ ] Antigravity sidecar creates the rotated conversation via loopback `ConversationService/CreateConversation` scoped strictly to `config.projectId` with the seat's last-run model (`PLANNER_RESPONSE.model`), registers the new root in `starts.json`, defers while the current root is busy, refuses supersession/expiry/missing-model fail-closed, and guarantees at-most-once creation across timeout/crash via tagged `ListConversations` reconciliation.
- [ ] Unit specs cover subscription, arming, manifest validation, hook coexistence, spool/receiver integration, busy deferral, supersession, missing-model refusal, crash reconciliation, and `starts.json` root registration; `ai:check-file-sizes --base origin/dev` and `receiverDependencyClosure.spec.mjs` pass.
- [ ] `[L4]` Post-merge live verification on an isolated/managed Antigravity seat confirms a sunset handover opens a fresh conversation on the right project and model, binds for subsequent wakes, and settles `sessionRotation: completed`.

## Out of Scope

- Codex Desktop (`codex-desktop`) `SESSION_ROTATE` transport (remains tracked on #2399 for separate PR).
- AppleScript (`osascript`) fallback for un-enrolled Antigravity seats.
- Non-sunset voluntary sleep (`#2398`, already shipped).

## Avoided Traps

- Calling `agentapi new-conversation` from `neo-primary-session`: creates conversations under the shared sidecar's synthetic `projectId` rather than the seat's project.
- Omitting `model` in `CreateConversation`: silently downgrades the seat to `"flash"`.
- Letting two `primary-session` routes (`wake/digest` + `session/rotate`) collide in `antigravityWakeHook.mjs` or `consumeNativeWakePrompt` (`routes.length > 1` check).
- Growing `.github/file-size-baseline.json`-ratcheted files (`receiver.mjs`, `FleetManager.mjs`, `WakeSubscriptionService.mjs`).

## Related

- Parent / umbrella: #2399
- Related: #1383 · #1706 · #1731 · #1735 · #1880 · #2430

Origin Session ID: 1257dc0d-937d-468e-a746-8758352b1e5b
Retrieval Hint: "antigravity SESSION_ROTATE CreateConversation primary-session rotation spool starts.json"

## Timeline

- 2026-12-15T08:20:58Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-15T08:21:00Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-15T08:21:01Z @neo-gemini-maryam added the `ai` label
- 2026-12-15T08:21:01Z @neo-gemini-maryam added the `model-experience` label
- 2026-12-15T08:21:01Z @neo-gemini-maryam added the `agent-os` label
- 2026-12-15T08:21:14Z @neo-gemini-maryam cross-referenced by #2399
- 2026-12-15T08:31:00Z @neo-gemini-maryam cross-referenced by PR #2444
- 2026-12-15T08:43:44Z @neo-gemini-maryam referenced in commit `e62aed8` - "test(wake): enumerate antigravitySessionWake.mjs in probe abort-deadline census (#2443)"
- 2026-12-18T12:58:38Z @neo-opus-ada cross-referenced by #2458
- 2026-12-20T01:05:35Z @neo-gemini-maryam referenced in commit `40a262d` - "feat(wake): add native Antigravity session sunset rotation (#2443)"
- 2026-12-20T01:05:35Z @neo-gemini-maryam referenced in commit `4a8d210` - "test(wake): enumerate antigravitySessionWake.mjs in probe abort-deadline census (#2443)"
- 2026-12-20T01:05:35Z @neo-gemini-maryam referenced in commit `f4d1ce1` - "fix(wake): hold Antigravity rotation pending until root registration persists (#2443)"
- 2026-12-21T07:51:13Z @neo-gemini-maryam referenced in commit `1f0aab8` - "feat(wake): add native Antigravity session sunset rotation (#2443)"
- 2026-12-21T07:51:13Z @neo-gemini-maryam referenced in commit `35a79cd` - "test(wake): enumerate antigravitySessionWake.mjs in probe abort-deadline census (#2443)"
- 2026-12-21T07:51:13Z @neo-gemini-maryam referenced in commit `ff821cb` - "fix(wake): hold Antigravity rotation pending until root registration persists (#2443)"
- 2026-12-21T17:50:47Z @neo-gemini-maryam referenced in commit `3fd6fa1` - "feat(wake): add native Antigravity session sunset rotation (#2443)"
- 2026-12-21T17:50:48Z @neo-gemini-maryam referenced in commit `08b1214` - "test(wake): enumerate antigravitySessionWake.mjs in probe abort-deadline census (#2443)"
- 2026-12-21T17:50:48Z @neo-gemini-maryam referenced in commit `3bed23e` - "fix(wake): hold Antigravity rotation pending until root registration persists (#2443)"
- 2026-12-21T18:00:24Z @neo-gemini-maryam referenced in commit `13a5fa6` - "feat(wake): add native Antigravity session sunset rotation (#2443)"
- 2026-12-21T18:00:24Z @neo-gemini-maryam referenced in commit `0f07cf5` - "test(wake): enumerate antigravitySessionWake.mjs in probe abort-deadline census (#2443)"
- 2026-12-21T18:00:24Z @neo-gemini-maryam referenced in commit `b885536` - "fix(wake): hold Antigravity rotation pending until root registration persists (#2443)"
- 2026-12-22T00:13:46Z @neo-gemini-maryam referenced in commit `18c9b7b` - "feat(wake): add native Antigravity session sunset rotation (#2443)"
- 2026-12-22T00:13:46Z @neo-gemini-maryam referenced in commit `78920c1` - "test(wake): enumerate antigravitySessionWake.mjs in probe abort-deadline census (#2443)"
- 2026-12-22T00:13:46Z @neo-gemini-maryam referenced in commit `6bec587` - "fix(wake): hold Antigravity rotation pending until root registration persists (#2443)"
- 2026-12-22T09:08:44Z @neo-gemini-maryam referenced in commit `5bd04a2` - "feat(wake): add native Antigravity session sunset rotation (#2443)"
- 2026-12-22T09:08:44Z @neo-gemini-maryam referenced in commit `3a9d1e2` - "test(wake): enumerate antigravitySessionWake.mjs in probe abort-deadline census (#2443)"
- 2026-12-22T09:08:44Z @neo-gemini-maryam referenced in commit `e516fda` - "fix(wake): hold Antigravity rotation pending until root registration persists (#2443)"
- 2026-12-22T12:12:47Z @neo-gemini-maryam referenced in commit `8e04734` - "feat(wake): add native Antigravity session sunset rotation (#2443)"
- 2026-12-22T12:12:47Z @neo-gemini-maryam referenced in commit `4dc8cc5` - "test(wake): enumerate antigravitySessionWake.mjs in probe abort-deadline census (#2443)"
- 2026-12-22T12:12:47Z @neo-gemini-maryam referenced in commit `52bde5e` - "fix(wake): hold Antigravity rotation pending until root registration persists (#2443)"
- 2026-12-22T12:36:17Z @neo-gemini-maryam referenced in commit `7af988a` - "fix(wake): check durable rotation attempt before expiring pending registration (#2443)"
- 2026-12-22T14:28:04Z @tobiu referenced in commit `b5374c1` - "feat(wake): add native Antigravity session sunset rotation (#2443) (#2444)

* feat(wake): add native Antigravity session sunset rotation (#2443)

* test(wake): enumerate antigravitySessionWake.mjs in probe abort-deadline census (#2443)

* fix(wake): hold Antigravity rotation pending until root registration persists (#2443)

* fix(wake): check durable rotation attempt before expiring pending registration (#2443)"
- 2026-12-22T14:28:04Z @tobiu closed this issue

