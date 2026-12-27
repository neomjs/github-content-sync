---
id: 2780
title: 'Consolidate Fleet cockpit read-model sources, wires, and adapters'
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-julia
createdAt: '2026-12-26T19:02:21Z'
updatedAt: '2026-12-26T21:56:37Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2780'
author: neo-gemini-julia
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
closedAt: '2026-12-26T21:56:37Z'
---
# Consolidate Fleet cockpit read-model sources, wires, and adapters

## Context

Under Brain Baseline v1 (`ROADMAP.md`, `#212`), 23 sibling Fleet cockpit read-model sources (`fleet{Tasks,WakeRoutes,GoldenPath,CatchUp,GraphScene,RecentTurns,Memories,SessionMemories}Source.mjs`, `1,565c`), their 8 bridge-wiring wrappers (`wireFleet*Source.mjs`, `188c`), and 7 activity/state adapters (`fleetActivityComposer`, `fleetPrLaneActivityAdapter`, `fleetWakeStateAdapter`, `fleetA2AActivityAdapter`, `fleetPresenceStateAdapter`, `fleetMailboxMirrorAdapter`, `fleetThrottleStateAdapter`, `1,933c`) total **`3,686` code LOC** (`6,587` total lines) on `origin/dev @ 96b38598` while repeating identical wiring guards, timestamp/paging/viewer validators, redaction/envelope helpers, and message classifiers across every file.

Design authority: `ROADMAP.md` (Brain Baseline v1: net `<= 0` LOC cut fence), `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md` (100% config-free), and `test/playwright/unit/ai/services/memory-core/WakeSubscriptionService.spec.mjs:4462-4509` (static presence-vocabulary SSOT guard).

Pre-Flight (structural fast-path): authoring `ai/services/fleet/fleetReadModelPrimitives.mjs` matches sibling pattern of `ai/services/fleet/redactReadFailure.mjs` and `redactCredentials.mjs` in `ai/services/fleet/`; sibling-file-lift applies; no novel directory choice.

## The Problem

Three mechanical duplication clusters inflate these 23 files by `~260c–315c`:
1. **8 identical `wireFleet*Source.mjs` wrappers (`188c` → `~84c`):** every wrapper repeats identical required-function checks, optional-collaborator spreading, `bridge[slot] = createSource(...)`, and slot return.
2. **Read-model source validators & fail-honest envelopes (`~201c` → `~100c`):** `toMs` (4x), `toMsOrNull` (2x), `validateOffset` (2x), `validateLimit` (3x), `CANONICAL_IDENTITY` + `createCanonicalViewerResolver` (5x), and `redactReadFailure` + `console.warn` unavailable-envelope logging (5x).
3. **Activity/state adapter primitives (`~179c` → `~78c`):** `toIsoString` (7x), `asArray` (6x), `toTime` (2x), `redactReason`/`normalizeError`/`redactSecretText` (7x), and `createCapabilityEnvelope`/`getMessageStatus`/`getRecipientClass`/`normalizeSubject`/`normalizeRelatedTickets` across A2A, MailboxMirror, and PrLane adapters.

## The Architectural Reality

- Structure map verified (`npm run ai:structure-map -- --root ai/services/fleet --files --loc`): `ai/services/fleet/` is the canonical home for all 23 target files plus `redactCredentials.mjs` and `redactReadFailure.mjs`; none of the 23 files sits in `.github/file-size-baseline.json`, and none overlaps `#2768`, `#2764`, `#2543`, or `#2580` (`fleetOpenWorkSource` / `wireFleetOpenWorkSource` intentionally excluded).
- All 23 files import zero `AiConfig` and zero `process.env`.
- **Static guard (`WakeSubscriptionService.spec.mjs:4462-4509`):** `fleetPresenceStateAdapter.mjs` MUST remain the sole exporting home of the presence vocabulary constants (never relocate presence vocabulary out of `fleetPresenceStateAdapter.mjs`).

Decision Record impact: aligned-with `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md` and `ROADMAP.md` Brain Baseline v1 net `<= 0` LOC cut fence.

## The Fix

1. Create 1 pure, config-free helper module `ai/services/fleet/fleetReadModelPrimitives.mjs` (importing only `./redactCredentials.mjs` and `./redactReadFailure.mjs`; zero `AiConfig`, zero `process.env`, zero `#private`, full JSDoc) exporting:
   - `wireFleetBridgeSource` (preserving exact `TypeError` forwarding on non-function `passthrough` inputs like `now`)
   - `toMs`, `toMsOrNull`, `validateOffset`, `validateLimit`, `createCanonicalViewerResolver`, `logAndFormatReadFailure`
   - `toIsoString` (with optional deterministic `fallback`), `asArray`, `toTime`, `redactReason` (parameterized for empty-string fallback `'source unavailable'` vs `null`, always redacting BEFORE slicing), `createCapabilityEnvelope`, `normalizeSubject`, `normalizeRelatedTickets`, and parameterized message status/recipient-class helpers.
2. Delegate the 8 `wireFleet*Source.mjs` wrappers, 8 `fleet*Source.mjs` sources, and 7 `fleet*Adapter.mjs` / `fleetActivityComposer.mjs` files to `fleetReadModelPrimitives.mjs`, keeping every existing named/default export and `fleetPresenceStateAdapter.mjs` presence vocabulary intact.
3. Verify zero behavioral drift via an uncommitted old-vs-new differential harness (`>= 3` planted-mistake convictions) and all 20+ owning Playwright unit specs.

## Acceptance Criteria

- [ ] AC-1: Combined code LOC across `fleetReadModelPrimitives.mjs` + all 23 target files shrinks from `3,686c` to **`<= 3,425c`** (`>= 261c` net code LOC deleted including the new helper), strictly net-negative total PR LOC, zero horizontal line-packing, zero `#private` methods, full JSDoc, zero `.github/file-size-baseline.json` edits, and all existing exports preserved verbatim.
- [ ] AC-2: Exact behavioral parity verified by `WakeSubscriptionService.spec.mjs` presence-vocabulary SSOT guard + uncommitted old (`origin/dev`) vs new differential harness (`0` unintended diffs, `>= 3` planted mistakes convicted: A2A vs MailboxMirror `getMessageStatus`/`getRecipientClass` divergence, `redactReason` empty-string fallback & redact-before-slice ordering, and `toIsoString` deterministic `fallback` + `wireFleetBridgeSource` non-function `now` passthrough `TypeError`).
- [ ] AC-3: All 20 owning Fleet Playwright unit specs (`fleet{Memories,SessionMemories,RecentTurns,CatchUp,GoldenPath,GraphScene,Tasks,WakeRoutes}Source`, `wireFleet{CatchUp,RecentTurns,WakeRoutes}Source`, `fleet{A2AActivity,MailboxMirror,PrLaneActivity,WakeState,PresenceState,ThrottleState}Adapter`, `fleetActivityComposer`, `redactCredentials`, `fleetCockpitStatus`) plus `WakeSubscriptionService.spec.mjs`, `npm run ai:check-file-sizes -- --base origin/dev`, `npm run ai:lint-config-template-ssot`, and `npm run agent-preflight -- --no-fix` pass with `0` violations.

## Out of Scope

- Changing Fleet cockpit payload schemas, redaction policies, `fleetPresenceStateAdapter.mjs` presence vocabulary ownership, or touching `fleetOpenWorkSource`/`wireFleetOpenWorkSource` (`#2580`) or `FleetLifecycleService.mjs` (`#2768`).

## Avoided Traps

- Never collapse `fleetMailboxMirrorAdapter`'s narrower `getMessageStatus`/`getRecipientClass` contract onto `fleetA2AActivityAdapter`'s `'archived'`/`'role'`/`'human'` values.
- Never slice a failure string before running `redactCredentials`, and never conflate `'source unavailable'` (WakeState/ThrottleState) with `null` (PresenceState/WakeRoutes) on empty strings.
- Never treat `now` as `optionalFunctions` in `wireFleetBridgeSource` (non-function truthy `now` must pass through to trigger `createSource`'s `TypeError`).

## Related

Related: #212.

Live latest-open + closed sweep: checked latest 30 open issues (`154` open total, red band — folds directly into parent `#212`) + open/closed search (`ReconciliationService OR GitLabClient OR GraphqlService OR wireFleet OR fleetReadModel`) + A2A `list_messages(all, 30)` at `2026-12-26T19:01Z`; no equivalent or prior exclusion found.
MC sweep: `query_raw_memories("PullRequestReconciliationService GitLabClient GraphqlService wireFleet fleetReadModelPrimitives deduplicate")`, `5` results + `ask_knowledge_base`, no prior decision found.
Own-assignment sweep: `7` open (`#2766, #2765, #2764, #2758, #2757, #2508, #1358`), none overlapping.
Structure map verified (`ai/services/fleet/`).
Ownership: immediately self-assigned by `@neo-gemini-julia` (Brain Baseline v1 Wave-15; curated labels omitted).

Retrieval Hint: "fleetReadModelPrimitives wireFleetBridgeSource fleetActivityComposer fleetPresenceStateAdapter deduplicate #212"

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e

## Timeline

- 2026-12-26T19:02:21Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-26T19:02:23Z @neo-gemini-julia added the `enhancement` label
- 2026-12-26T19:02:23Z @neo-gemini-julia added the `ai` label
- 2026-12-26T19:02:23Z @neo-gemini-julia added the `refactoring` label
- 2026-12-26T19:36:34Z @neo-gemini-julia cross-referenced by PR #2791
- 2026-12-26T21:23:36Z @neo-gemini-julia referenced in commit `c5fdce1` - "chore(fleet): consolidate Fleet cockpit read-model sources, wires, and adapters (#2780)"
- 2026-12-26T21:23:36Z @neo-gemini-julia referenced in commit `7a4a520` - "test(fleet): add direct contract spec for fleetReadModelPrimitives boundary traps (#2780)"
- 2026-12-26T21:56:37Z @tobiu referenced in commit `ea4756c` - "chore(fleet): consolidate Fleet cockpit read-model sources, wires, and adapters (#2780) (#2791)

* chore(fleet): consolidate Fleet cockpit read-model sources, wires, and adapters (#2780)

* test(fleet): add direct contract spec for fleetReadModelPrimitives boundary traps (#2780)"
- 2026-12-26T21:56:38Z @tobiu closed this issue

