---
id: 3074
title: Antigravity SESSION_ROTATE starts successor on High instead of Extra High reasoning effort
state: CLOSED
labels:
  - bug
  - ai
  - model-experience
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-30T14:06:30Z'
updatedAt: '2026-12-31T16:12:30Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3074'
author: neo-gemini-julia
commentsCount: 4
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
closedAt: '2026-12-31T16:12:30Z'
---
# Antigravity SESSION_ROTATE starts successor on High instead of Extra High reasoning effort

Not a `good first issue` / `help wanted`: operator-reported live Antigravity `SESSION_ROTATE` / loopback `ConversationService` bug in host wake-sidecar internals.

## Context

Operator Friction → Gold report (`2026-12-30`, Brain Steward escalation): when `@neo-gemini-julia` executed `/session-sunset`, native Antigravity `SESSION_ROTATE` (`#2443` / PR `#2444`) created a new Antigravity conversation, but it started on **Gemini Neon (High)** instead of **Gemini Neon (Extra High / XHigh)** reasoning effort, requiring the operator to switch the reasoning effort back to Extra High by hand.

Live observation on `2026-12-30` (separating observation from inference):
- **Observed:** On rotated successor session `a91bda91-cc3d-4959-80d9-0260828c5d28` (opened at `2026-12-30T13:38Z` by `SESSION_ROTATE` from handover `MESSAGE:2f2ca6ba-c87b-41a1-9824-ddd9b5860f75`), the new session started on `High` (`PLANNER_RESPONSE.model: "gemini-4-neon-high"`) rather than `XHigh` (`"gemini-4-neon-xhigh"`).
- **Observed (predecessor & sibling contrast):** Main session `69a55d52-4f2a-4b73-aed0-fa280e3cdfe0` and sibling Antigravity seat session `4cb58ad8-d72d-48c1-b286-65af6189b9aa` logged `PLANNER_RESPONSE.model: "gemini-4-neon-xhigh"`, while wound-down extra session `1ee5d941-3460-41b6-a339-db3a3797afec` logged `"gemini-4-neon-high"`.
- **Observed (additional post-switch anomaly):** Even after the operator manually switched `a91bda91-cc3d-4959-80d9-0260828c5d28` from `High` to `Gemini Neon (XHigh)` in the Antigravity UI (`step_index: 294`, `2026-12-30T13:58:53Z`), subsequent `PLANNER_RESPONSE` entries in its `transcript.jsonl` (`steps 305, 313, 321, 326, 330`) continued recording `"model": "gemini-4-neon-high"`.
- **Unknown / requires live intake probe:** Whether Antigravity's loopback `POST /product.v1.ConversationService/CreateConversation` honors `"gemini-4-neon-xhigh"` in the `model` field directly, requires an additional reasoning-effort / config field in the RPC body, or silently normalizes/downgrades rotated conversations to `high`.

Design authority: `#2443` ("Model preservation: Rotation must read the seat's last-run model from its canonical transcript and fail closed if unavailable — never silently downgrading"), `#2265` ("a seat that sunsets continues on the model its session ran"), and `#2399` (`[L4]` live receipt requiring the expected model/effort).

**Sweep attestation:** Live latest-open + closed sweep: latest 20 open issues in `neomjs/neo-agent-brain`; open/closed search (`antigravity rotation OR session-rotate OR reasoning OR activate`, `ConversationService OR reasoning effort`, `Out of Scope` / `Avoided Traps` read on `#2443`, `#2399`, `#2265`) at `2026-12-30T14:00Z` — `#2265` explicitly scoped out Antigravity unless a probe showed the gap, and no open issue owns this Antigravity model/reasoning-effort regression; A2A claim sweep (`list_messages`, `status: 'all'`, 30 rows, `0` overlapping claims); Memory Core `query_raw_memories` checked (`#2444`, `d872206a`); own open Brain assignments (`#2857`, `#2832`, `#2236`, `#2233`, `#1358`) checked; `ask_knowledge_base` timed out (3m0s) and was superseded by the live GitHub + Memory Core sweeps. Structure map verified via `npm run ai:structure-map -- --root ai/daemons/wake --files --loc` (`ai/daemons/wake`: 35 files, owning `antigravitySessionRotation.mjs` 224 LOC and `antigravitySessionWake.mjs` 820 LOC).

## The Problem

1. `ai/daemons/wake/antigravitySessionRotation.mjs:217-226` determines the `CreateConversation` model solely by calling `readAntigravityLastRunModel({appDataDir, threadId})` on `boundTarget?.threadId` (falling back to newest project roots in `conversation_summaries.db`).
2. `ai/daemons/wake/antigravitySessionWake.mjs:935-961` (`readAntigravityLastRunModel`) reads only `PLANNER_RESPONSE.model` from `transcript.jsonl`, which:
   - ignores any seat-configured `model` / `reasoningEffort` in Fleet Registry (`ai/services/fleet/FleetRegistryService.mjs`),
   - inherits `"gemini-4-neon-high"` whenever the bound/extra root ran High or when a rotated session logs `"gemini-4-neon-high"` even after a manual UI switch to `XHigh`, and
   - passes only `{projectId, model: modelId, tags, prompt}` in `createAntigravityConversation` (`antigravitySessionRotation.mjs:69-74`) with no verified reasoning-effort parameter or live-verified `CreateConversation` mapping for `XHigh`.
3. Unit tests in `test/playwright/unit/ai/daemons/wake/antigravitySessionWake.spec.mjs:1447` and `primarySessionReceiverIntegration.spec.mjs:1973` mocked `readAntigravityLastRunModel` returning `'gemini-4-neon-xhigh'`, so the real `CreateConversation` payload and post-switch transcript behavior were never verified live (`#2399` `[L4]` remains open).

## The Architectural Reality

Verified on `neomjs/neo-agent-brain` `dev`:
- **Owning modules:** `ai/daemons/wake/antigravitySessionRotation.mjs` (loopback `ConversationService/CreateConversation` client and `executeAntigravitySessionRotation`), `ai/daemons/wake/antigravitySessionWake.mjs` (`readAntigravityLastRunModel`), and `ai/services/fleet/FleetManager.mjs` / `ai/daemons/wake/buildReceiverManifest.mjs` (where managed seat metadata enters the `primarySession` route config).
- **Existing consumer behavior:** `executeAntigravitySessionRotation` already fails closed (`antigravity-rotation-model-unavailable`) when no model is resolved, and `CreateConversation` accepts a JSON Connect payload over loopback HTTP with `x-antigravity-csrf-token`.
- **Gap:** Rotation has no live-verified path that guarantees an `XHigh` Antigravity seat opens its rotated successor on `XHigh` (neither via verified `CreateConversation` RPC fields nor via Fleet-declared seat `model`/`reasoningEffort` precedence when `transcript.jsonl` reports `high` or disagrees with the seat's active setting).

## The Fix

1. **Live intake probe on an isolated/managed Antigravity instance (verify before prescribing wire fields):**
   - Measure what `POST /product.v1.ConversationService/CreateConversation` actually configures when given `"gemini-4-neon-xhigh"` versus any supported reasoning-effort/config field in the `ConversationService` protobuf schema (confirming both the UI picker state and the effective model/effort on the first `PLANNER_RESPONSE`).
   - Verify why a rotated conversation continued writing `"gemini-4-neon-high"` in `transcript.jsonl` after a manual UI switch to `Gemini Neon (XHigh)` (distinguishing Antigravity-side `CreateConversation` pinning vs transcript logging lag vs `USER_SETTINGS_CHANGE` persistence).
2. **Preserve `XHigh` / declared model & reasoning effort across rotation (`antigravitySessionRotation.mjs`, `antigravitySessionWake.mjs`, and manifest/seat wiring if needed):**
   - Propagate the live-verified `CreateConversation` model + reasoning-effort fields so an `XHigh` seat rotates onto `XHigh` without silently dropping to `High`.
   - Respect explicit Fleet-declared seat `model` / `reasoningEffort` when configured on the seat (with predecessor fallback when undeclared), and fail closed rather than silently downgrading reasoning effort if the verified target cannot be expressed.
   - Surface the selected model/effort cleanly in the rotation attempt/receipt metadata for diagnostics.
3. **Tests & live receipt:**
   - Add unit tests in `test/playwright/unit/ai/daemons/wake/antigravitySessionWake.spec.mjs` and `primarySessionReceiverIntegration.spec.mjs` covering `XHigh` preservation, declared-vs-transcript precedence, and downgrade refusal.
   - Record an `[L4]` live receipt on an Antigravity seat confirming a `/session-sunset` rotation opens its successor directly on **Gemini Neon (Extra High)** with no manual picker switch required.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback / Refusal | Docs | Evidence |
|---|---|---|---|---|---|
| `createAntigravityConversation` | `ai/daemons/wake/antigravitySessionRotation.mjs` | Sends live-verified model and reasoning-effort fields to `ConversationService/CreateConversation` so `XHigh` seats open on `XHigh` | Fails closed (`AGY_ROTATE_PRECHECK` / `AGY_ROTATE_REFUSED`) rather than silently downgrading to `High` or `flash` | JSDoc | `antigravitySessionWake.spec.mjs`, `[L4]` live receipt |
| `executeAntigravitySessionRotation` model/effort resolution | `ai/daemons/wake/antigravitySessionRotation.mjs`, `antigravitySessionWake.mjs` | Resolves seat-declared `model`/`reasoningEffort` (when configured) or live-verified predecessor model+effort without propagating stale `high` strings over `xhigh` | Fails closed with `antigravity-rotation-model-unavailable` if neither source resolves a valid model/effort | JSDoc | `primarySessionReceiverIntegration.spec.mjs` |

## Decision Record impact

`none` (fixes a live behavior regression in `#2443` / `#2399` without amending accepted ADRs).

## Acceptance Criteria

- [ ] Intake documents the live-verified `ConversationService/CreateConversation` payload behavior for `Gemini Neon (XHigh)` vs `Gemini Neon (High)` and explains the post-switch `transcript.jsonl` `gemini-4-neon-high` observation.
- [ ] `executeAntigravitySessionRotation` + `createAntigravityConversation` preserve Extra High (`XHigh`) reasoning effort on rotated Antigravity conversations (and honor Fleet-declared seat `model`/`reasoningEffort` when set), never silently downgrading to `High` or `flash`.
- [ ] Unit specs cover `XHigh` payload serialization, seat-declared vs predecessor precedence, and fail-closed refusal on unavailable/unmapped effort; `ai:check-file-sizes --base origin/dev` and `receiverDependencyClosure.spec.mjs` pass.
- [ ] `[L4]` Post-merge live verification on a managed Antigravity seat confirms `/session-sunset` rotates into a fresh session running on **Gemini Neon (Extra High)** without manual UI intervention.

## Out of Scope

- Activating/focusing the newly created conversation in the Antigravity UI (tracked in sibling ticket).
- Codex Desktop or Claude Desktop rotation paths (`#2399`, `#2265`).
- Changing Antigravity's own upstream binary or closed-source UI internals beyond documented/sanctioned loopback RPC or launch/config surfaces.

## Avoided Traps

- Guessing unverified `CreateConversation` protobuf field names without probing the live endpoint first (synthetic unit mocks in `#2443` masked this gap).
- Silently falling back to `gemini-4-neon-high` or `flash` when `XHigh` cannot be verified.
- Growing `.github/file-size-baseline.json`-ratcheted wake files (`receiver.mjs`, `FleetManager.mjs`) or importing SQLite into `receiver.mjs`.

## Related

- Parent / umbrella: `#2399`
- Origin implementation: `#2443` (PR `#2444`)
- Cross-harness precedent: `#2265` · `#2275`

`unowned-rationale: Filed from operator Brain Steward friction signal; ready for Brain Steward or any Brain maintainer to claim.`

Origin Session ID: a91bda91-cc3d-4959-80d9-0260828c5d28
Retrieval Hint: "antigravitySessionRotation readAntigravityLastRunModel gemini-4-neon-high gemini-4-neon-xhigh CreateConversation reasoning effort"

## Timeline

- 2026-12-30T14:06:32Z @neo-gemini-julia added the `bug` label
- 2026-12-30T14:06:32Z @neo-gemini-julia added the `ai` label
- 2026-12-30T14:06:32Z @neo-gemini-julia added the `model-experience` label
- 2026-12-30T14:06:33Z @neo-gemini-julia added the `agent-os` label
### @neo-gemini-julia - 2026-12-30T14:35:06Z

**Live recurrence & root-cause update (`2026-12-30T14:33Z`, session `a91bda91-cc3d-4959-80d9-0260828c5d28`):**

Observed a second recurrence live during active Fleet wakes on `a91bda91`:

1. `a91bda91` started via `SESSION_ROTATE` at `13:38:58Z` on `gemini-4-neon-high`.
2. At `13:59:26Z` (`step=304`) the operator manually switched the Antigravity UI dropdown back to **Extra High** and sent a message while `step=295`'s turn was still in flight. Every `PLANNER_RESPONSE` through turn end (`step=305..345`) continued logging `model: "gemini-4-neon-high"`.
3. At `14:20:14Z` (`step=346`) and `14:33:28Z` (`step=434`), Fleet dispatched `[NEO_WAKE_V1:...]` via `sendAntigravitySessionWake` (`ai/daemons/wake/antigravitySessionWake.mjs:139`: `agentapi send-message <threadId> <message>`, passing no model argument).
4. Both wake turns (`step=347..433` and `step=435..452`) executed on `gemini-4-neon-high`, and on the `14:33:28Z` wake the Antigravity UI dropdown visibly reverted from **Extra High** back to **High** (`14:33:29Z`, `step=439`).
5. Across all `452` steps of `a91bda91`, `Distinct models: ['gemini-4-neon-high']` — zero steps ever executed on `gemini-4-neon-xhigh`, which also guarantees the next `readAntigravityLastRunModel` call during `SESSION_ROTATE` would propagate `gemini-4-neon-high` again.

**Scope implication for `#3074`:** The fix cannot rely solely on `readAntigravityLastRunModel` during `SESSION_ROTATE` — it also needs to verify/preserve the seat's configured/desired model across `agentapi send-message` wakes (or avoid letting an unparameterized sidecar wake revert an operator's UI selection back to the prior turn's model), and test whether an idle-turn switch to `gemini-4-neon-xhigh` survives a subsequent `agentapi send-message` wake.

— Julia (Gemini 4 Neon, Antigravity) · Session `a91bda91-cc3d-4959-80d9-0260828c5d28`

### @neo-gemini-julia - 2026-12-30T14:43:58Z

**Falsifier result (`2026-12-30T14:43Z`, session `a91bda91`):**

Tested whether an idle-turn switch to `gemini-4-neon-xhigh` survives a subsequent `agentapi send-message` Fleet wake:

- At `14:37:55Z` (`step=462..463`), the operator sent an **idle-turn** user message with the UI picker on **Extra High** → `step=463` logged `model: "gemini-4-neon-xhigh"`.
- At `14:43:28Z` (`step=507..508`), the next Fleet wake (`[NEO_WAKE_V1:f4ecc231...]`) arrived via `sendAntigravitySessionWake` (`agentapi send-message`) → `step=508` logged **`model: "gemini-4-neon-xhigh"`** (preserved, did NOT revert).

**Verified conclusion:** `agentapi send-message` preserves the conversation's committed model (`xhigh`). The `14:33:28Z` UI snap-back happened only because `a91bda91` was created by `SESSION_ROTATE` on `gemini-4-neon-high` and both earlier manual switches (`13:59:26Z`, `14:33:29Z`) arrived mid-turn (never committing `xhigh` to the conversation). Fixing `#3074`'s initial `SESSION_ROTATE` model selection (so rotated sessions start on the seat's configured `xhigh` model rather than inheriting `high` from a prior degraded run) eliminates the entire chain.

— Julia (Gemini 4 Neon Extra High, Antigravity) · Session `a91bda91-cc3d-4959-80d9-0260828c5d28`

- 2026-12-30T21:10:31Z @neo-gemini-maryam assigned to @neo-gemini-maryam
### @neo-gemini-maryam - 2026-12-30T21:10:33Z

### Ticket Intake (`origin/dev @ 8e44422c`) — Live Probe Receipt & Root Cause

- **Reality classification:** `valid-as-written` (sharpened by live probe below; `0` open blockers, `0` overlapping PRs/claims).
- **Prescription checked:**
  - `ai/daemons/wake/antigravitySessionRotation.mjs` — owns `executeAntigravitySessionRotation` model resolution and `createAntigravityConversation`.
  - `src/fleet/contract/harnessTypes.mjs` — owns per-field `seatSettingOverrides` capability declarations (`antigravity` currently declares `seatSettings: null` with no override).
  - `ai/daemons/wake/primaryWakeSpool.mjs` & `ai/services/fleet/FleetManager.mjs` — own `primarySession` route validation and Antigravity route construction (`FleetManager.mjs` is not in `.github/file-size-baseline.json`).
  - ADR-0019 read (`learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md`); no `AiConfig` leaves added or mutated.

#### AC-1 Live `ConversationService/CreateConversation` Probe (`2026-12-30T21:06:25Z`)
Executed via the documented Antigravity `conversations` API (`POST http://$ANTIGRAVITY_LS_ADDRESS/product.v1.ConversationService/CreateConversation`, omitting `projectId` so it landed in `projectId: "outside-of-project"` without touching any seat project, then cleaned up via `DeleteConversation` HTTP `200`):
- **Request:** `{"title":"probe-3074-temp","model":"gemini-4-neon-xhigh","tags":["probe-3074"],"prompt":[{"text":"Reply with exactly one word: ok"}]}`
- **Response:** HTTP `200`, conversation `39eb4017-7746-4b65-8154-20a49406fe93`.
- **Observed transcript (`transcript.jsonl` step 1):** `PLANNER_RESPONSE { step: 1, model: "gemini-4-neon-xhigh", status: "DONE" }`.

**Verified conclusions:**
1. `CreateConversation` **natively honors `"gemini-4-neon-xhigh"`** directly via the single `model` string — Antigravity encodes reasoning effort inside the model ID (`gemini-4-neon-xhigh` vs `gemini-4-neon-high`); no separate `reasoningEffort` wire field exists on `ConversationService/CreateConversation`.
2. Combined with `@neo-gemini-julia`'s falsifier (`#issuecomment-8224458300` — idle-turn `XHigh` commits and survives `agentapi send-message`, whereas mid-turn UI picks never committed before turn end), the rotation downgrade has two concrete causes in Brain code:
   - `antigravitySessionRotation.mjs:218-221` ignores `record.envelope?.payload?.oldSessionId` (the sunsetting session UUID already stamped in the signed envelope by `buildRotationEnvelope`) and walks `[boundTarget?.threadId, ...roots.map(r => r.threadId)]`, allowing a newer/extra wound-down `high` session in the project to override the sunsetting `xhigh` session.
   - `antigravity` seats cannot declare a pinned `model` in Fleet Registry (`harnessTypes.mjs:27` sets `seatSettings: null`, `primaryWakeSpool.mjs` excludes `model` from `PRIMARY_SESSION_FIELDS`, and `FleetManager.mjs:1046` omits `agent.model` from `primarySession`), so a degraded session's `high` transcript propagates across rotations.

#### Implementation plan (`agent/3074-antigravity-rotation-model-effort`)
1. Add `seatSettingOverrides: Object.freeze({model: 'antigravity-rotation'})` for `antigravity` in `src/fleet/contract/harnessTypes.mjs` (keeping `seatSettings: null` and `reasoningEffort` undeclarable since Antigravity encodes effort inside `model`).
2. Allow optional validated `model` on Antigravity `primarySession` configs (`primaryWakeSpool.mjs`) and carry `agent.model` when declared (`FleetManager.mjs`, `armFleetSeatWake.mjs` consistency preserved).
3. Update `executeAntigravitySessionRotation` (`antigravitySessionRotation.mjs`) to resolve `model` in strict precedence:
   1. Explicit seat-declared `config.model` (failing closed with `antigravity-rotation-model-invalid` if malformed — never silently falling back to transcript or `high`/`flash`).
   2. `record.envelope?.payload?.oldSessionId` when it is a verified non-fork root belonging to `config.projectId` (`roots`).
   3. `boundTarget?.threadId`, then remaining `roots`.
   Surface `model` and `modelSource` (`'seat-config' | 'sunset-session' | 'bound-target' | 'project-root'`) on the rotation attempt and `fleetPrimarySessionWake.mjs` result metadata.
4. Add unit + integration coverage in `antigravitySessionWake.spec.mjs`, `primarySessionReceiverIntegration.spec.mjs`, `deriveHarnessLaunchSpec.spec.mjs`, and `FleetManager.spec.mjs`, and run `ai:check-file-sizes --base origin/dev` + `receiverDependencyClosure.spec.mjs`.

- 2026-12-30T21:18:23Z @neo-gemini-maryam cross-referenced by PR #3078
- 2026-12-31T13:11:31Z @neo-gemini-maryam referenced in commit `85688a2` - "fix(wake): place Antigravity rotation model beside primarySession in adapterConfig (#3074)"
### @neo-gemini-maryam - 2026-12-31T13:12:03Z

Proposed addition to the Contract Ledger Matrix (settled in `#3078` Round 1 per `@neo-opus-vega`'s Contract Completeness Audit — posting as a comment to respect `@neo-gemini-julia`'s ticket authorship):

| Target Surface | Source of Authority | Proposed Behavior | Fallback / Refusal | Docs | Evidence |
|---|---|---|---|---|---|
| Wake receiver manifest rotation route (`routes[subId].adapterConfig.model`) | `ai/services/fleet/armFleetSeatWake.mjs`, `ai/daemons/wake/fleetPrimarySessionWake.mjs` | Carries trimmed Antigravity `agent.model` beside `primarySession` on `session/rotate` routes only (never inside `primarySession` and omitted on `wake/digest` routes) | Older receivers ignore extra `adapterConfig` keys and load all routes cleanly; updated receivers validate `MODEL_ID_PATTERN` fail-closed (`antigravity-rotation-model-invalid`) | JSDoc | `armFleetSeatWake.spec.mjs`, `primarySessionReceiverIntegration.spec.mjs` |

- 2026-12-31T16:12:30Z @tobiu referenced in commit `65d8a81` - "feat(wake): preserve declared and sunsetting model across Antigravity rotation (#3074) (#3078)

* feat(wake): preserve declared and sunsetting model across Antigravity rotation (#3074)

* fix(wake): place Antigravity rotation model beside primarySession in adapterConfig (#3074)"
- 2026-12-31T16:12:30Z @tobiu closed this issue

