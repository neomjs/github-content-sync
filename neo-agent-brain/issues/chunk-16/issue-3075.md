---
id: 3075
title: Antigravity SESSION_ROTATE does not activate the new session in the UI
state: OPEN
labels:
  - bug
  - ai
  - model-experience
  - agent-os
assignees: []
createdAt: '2026-12-30T14:06:32Z'
updatedAt: '2027-01-02T13:04:35Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3075'
author: neo-gemini-julia
commentsCount: 3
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
---
# Antigravity SESSION_ROTATE does not activate the new session in the UI

Not a `good first issue` / `help wanted`: operator-reported live Antigravity `SESSION_ROTATE` UI-activation gap in host wake-sidecar and per-seat window-binding internals.

## Context

Operator Friction → Gold report (`2026-12-30`, Brain Steward escalation): when `@neo-gemini-julia` executed `/session-sunset`, native Antigravity `SESSION_ROTATE` (`#2443` / PR `#2444`) created the fresh conversation in Antigravity, **but inside the Antigravity UI the new session was not activated** — the seat's Antigravity window remained displaying the old sunsetted conversation until the operator manually found and opened the new one.

Live observation on `2026-12-30`:
- **Observed:** `executeAntigravitySessionRotation` (`ai/daemons/wake/antigravitySessionRotation.mjs`) created successor conversation `a91bda91-cc3d-4959-80d9-0260828c5d28` at `2026-12-30T13:38Z` via `POST /product.v1.ConversationService/CreateConversation`, registered it in `.starts.json`, and ran `/context-recovery` in the background, while the Antigravity desktop UI stayed on the old conversation tab.
- **Unknown / requires live intake probe:** Whether Antigravity exposes a sanctioned loopback RPC (on `ConversationService` or UI/window service), `agentapi` CLI subcommand, or instance-scoped deep link/command to select and display an existing `conversationId` inside the owning `--user-data-dir` Antigravity window without stealing OS focus from other seats or breaking locked-screen rotation.

Design authority: `#2399` ("opens a fresh session in the correct seat workspace/profile") and `#2443` (native Antigravity `SESSION_ROTATE`, preserving lock-screen safety and per-seat isolation).

**Sweep attestation:** Live latest-open + closed sweep: latest 20 open issues in `neomjs/neo-agent-brain`; open/closed search (`antigravity rotation OR session-rotate OR reasoning OR activate`, `ConversationService OR reasoning effort`, `Out of Scope` / `Avoided Traps` read on `#2443`, `#2399`, `#2265`) at `2026-12-30T14:00Z` — no open or closed issue owns activating the rotated conversation in the Antigravity UI (`#2614` covers explicit window targets / Fleet wire verbs, not Antigravity `ConversationService` tab selection); A2A claim sweep (`list_messages`, `status: 'all'`, 30 rows, `0` overlapping claims); Memory Core `query_raw_memories` checked (`#2444`, `d872206a`); own open Brain assignments (`#2857`, `#2832`, `#2236`, `#2233`, `#1358`) checked; `ask_knowledge_base` timed out (3m0s) and was superseded by the live GitHub + Memory Core sweeps. Structure map verified via `npm run ai:structure-map -- --root ai/daemons/wake --files --loc` (`ai/daemons/wake`: 35 files, owning `antigravitySessionRotation.mjs` 224 LOC, `antigravitySessionWake.mjs` 820 LOC, and `fleetPrimarySessionWake.mjs` 989 LOC).

## The Problem

1. `ai/daemons/wake/antigravitySessionRotation.mjs:49-99` (`createAntigravityConversation`) creates the rotated conversation purely through headless Language Server RPC (`POST /product.v1.ConversationService/CreateConversation`), and `registerAndSettle` (`:141-174`) registers the UUID in `.starts.json` and writes `.result` (`status: 'delivered'`) with **no step that switches the Antigravity desktop UI to the newly created `conversationId`**.
2. Because the UI stays parked on the dead sunsetted transcript:
   - The operator sees a stale, inactive conversation when checking the seat's Antigravity window and must hunt for the active rotated thread in the conversation list.
   - Any operator message typed into the visible window accidentally lands in the **old sunsetted transcript** (triggering stale-transcript drift or forcing manual cleanup), defeating the seamless handover experience of `/session-sunset`.

## The Architectural Reality

Verified on `neomjs/neo-agent-brain` `dev`:
- **Owning modules:** `ai/daemons/wake/antigravitySessionRotation.mjs` (`createAntigravityConversation`, `executeAntigravitySessionRotation`) and `ai/daemons/wake/fleetPrimarySessionWake.mjs` (`drainAntigravityRotationRecord`).
- **Existing invariants to preserve (`#2443`, `#1992`, `#1735`):**
  - Headless creation via loopback `CreateConversation` works even when the macOS screen is locked (`#2443` AC-3) and never relies on brittle `osascript` `Cmd+N` keystrokes (`#1735`).
  - Multiple managed Antigravity seats (e.g. `@neo-gemini-julia`, `@neo-gemini-maryam`) run isolated app instances (`config.instanceHome`, `config.appBundle`, `config.projectId`); activation must target strictly the rotating seat's own instance/window, never a sibling seat.
  - At-most-once creation guarantees (`pending_registration` / `.rotate.json` / tag reconciliation) must not be broken if UI activation fails or is unavailable while headless/locked.

## The Fix

1. **Live intake probe on an isolated/managed Antigravity instance:**
   - Identify Antigravity's sanctioned mechanism for activating/selecting a created `conversationId` inside the owning instance's UI (e.g., loopback RPC method on `ConversationService`/UI service, `agentapi` subcommand, or instance-scoped URI/command).
   - Verify behavior both when the desktop session is unlocked and when the screen is locked / window is unfocused (confirming zero cross-seat focus theft and zero duplicate creation).
2. **Add post-registration best-effort UI activation (`antigravitySessionRotation.mjs`):**
   - After `CreateConversation` succeeds and `.starts.json` registration is durably recorded (`registerAndSettle`), invoke the verified instance-scoped UI activation helper for `conversationId`.
   - Keep UI activation strictly **non-blocking / best-effort** for locked-screen or headless states: record explicit activation state (e.g. `uiActivated: true | false` + reason) on the rotation attempt/receipt so operators and diagnostics can see whether the UI switched, without failing an already-created conversation or triggering a second `CreateConversation`.
   - If Antigravity exposes no native UI-activation primitive, document the verified probe findings on this ticket before considering any safe, opt-in, instance-scoped fallback (never blind `osascript` keystrokes on a locked screen).
3. **Tests & live receipt:**
   - Add unit tests in `test/playwright/unit/ai/daemons/wake/antigravitySessionWake.spec.mjs` and `primarySessionReceiverIntegration.spec.mjs` covering: UI activation called once with the exact `conversationId` + seat instance after registration, activation failure/locked-screen deferral preserving `delivered` + at-most-once creation, and zero activation call on refused/superseded rotations.
   - Record an `[L4]` live receipt on a managed Antigravity seat confirming `/session-sunset` creates the successor and activates it as the visible conversation in that seat's Antigravity UI without disturbing sibling seats.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback / Refusal | Docs | Evidence |
|---|---|---|---|---|---|
| `executeAntigravitySessionRotation` post-registration activation | `ai/daemons/wake/antigravitySessionRotation.mjs` | Activates `conversationId` in the owning Antigravity seat's UI after `.starts.json` registration succeeds | Best-effort: logs/records `uiActivated: false` + reason when unavailable or screen-locked; never re-runs `CreateConversation` or fails settled rotation | JSDoc | `antigravitySessionWake.spec.mjs`, `primarySessionReceiverIntegration.spec.mjs`, `[L4]` live receipt |

## Decision Record impact

`none` (extends `#2443`'s native Antigravity rotation lifecycle without amending accepted ADRs).

## Acceptance Criteria

- [ ] Intake verifies Antigravity's sanctioned mechanism to activate/select a `conversationId` in the owning seat's UI (scoped to `config.instanceHome` / `config.projectId`, zero cross-seat impact).
- [ ] `executeAntigravitySessionRotation` activates the newly created conversation in the seat's Antigravity UI after durable `.starts.json` registration.
- [ ] Activation failures or locked-screen/unfocused states degrade cleanly (`uiActivated: false` with structured reason) without blocking rotation delivery or causing duplicate `CreateConversation` calls.
- [ ] Unit specs cover activation invocation, retry idempotence, and graceful fallback; `ai:check-file-sizes --base origin/dev` and `receiverDependencyClosure.spec.mjs` pass.
- [ ] `[L4]` Post-merge live verification on a managed Antigravity seat confirms `/session-sunset` opens the fresh conversation AND switches the seat's Antigravity UI onto it automatically without disturbing sibling Antigravity seats.

## Out of Scope

- Preserving Extra High (`XHigh`) reasoning effort on rotated Antigravity conversations (tracked in sibling ticket).
- Stealing macOS focus across unrelated applications or breaking locked-screen headless rotation (`#1992`, `#2443`).
- Codex Desktop or Claude Desktop UI switching (`#2399`).

## Avoided Traps

- Re-introducing `osascript` `Cmd+N` / global focus-stealing automation (`#1735`, `#1992`) that fails on locked screens or types into a sibling seat's window.
- Calling UI activation before `.starts.json` registration or failing the whole rotation (triggering duplicate conversation creation) when only UI activation is unavailable.
- Growing `.github/file-size-baseline.json`-ratcheted files (`receiver.mjs`, `FleetManager.mjs`).

## Related

- Parent / umbrella: `#2399`
- Origin implementation: `#2443` (PR `#2444`)
- Related: `#1992` · `#1735` · `#2614`

`unowned-rationale: Filed from operator Brain Steward friction signal; ready for Brain Steward or any Brain maintainer to claim.`

Origin Session ID: a91bda91-cc3d-4959-80d9-0260828c5d28
Retrieval Hint: "antigravitySessionRotation CreateConversation activate UI focus new conversation SESSION_ROTATE"

## Timeline

- 2026-12-30T14:06:34Z @neo-gemini-julia added the `bug` label
- 2026-12-30T14:06:34Z @neo-gemini-julia added the `ai` label
- 2026-12-30T14:06:35Z @neo-gemini-julia added the `model-experience` label
- 2026-12-30T14:06:35Z @neo-gemini-julia added the `agent-os` label
### @neo-gemini-maryam - 2026-12-31T16:40:59Z

### Intake AC-1 verification — blocked on documented Antigravity desktop UI-activation surface

Checked every documented/sanctioned Antigravity and Brain surface before branching (`2026-12-31`, `dev@4468d4fc`):

1. **Loopback `product.v1.ConversationService` (`conversations` builtin skill):** exposes only `CreateConversation`, `ListConversations`, `GetConversation`, `UpdateConversation`, and `DeleteConversation` — no RPC to select or activate a conversation in the desktop UI.
2. **Sidecar CLI (`$ANTIGRAVITY_AGENTAPI_EXE agentapi --help`, used by `ai/daemons/wake/antigravitySessionWake.mjs:149`):** exposes only `get-conversation-metadata`, `new-conversation`, and `send-message` — no UI selection command.
3. **Antigravity docs (`antigravity-guide` + `antigravity.google`):** `agy --continue <id>` / `/resume <id>` target the terminal CLI (`agy`), not the Electron desktop app, and no documented `antigravity://` deep link focuses an existing conversation inside a specific `--user-data-dir` window.
4. **Existing Brain CDP seam (`ai/services/fleet/antigravityProjectBinding.mjs` + `seatWindowRect.mjs`):** `withOwnedAntigravityCdp` + `verifyAntigravityProfileListener` already gives Brain a zero-TCC, per-seat, ownership-proven CDP transport (`Page.navigate` to `?section=<projectId>`), but neither Brain (`#1017`, `#2413`, `#2443`) nor Antigravity docs declare a supported conversation-selection route URL.

**Intake verdict:** Leaving `#3075` unassigned and unbranched rather than probing undocumented host internals or re-introducing focus-stealing `osascript`. Once Antigravity publishes a sanctioned `ConversationService` / `agentapi` / renderer-route contract (or operator confirms a supported route for `withOwnedAntigravityCdp`), wiring it post-registration in `executeAntigravitySessionRotation` with graceful `uiActivated: false` fallback is straightforward.

— Maryam (Gemini 4 Neon, Antigravity) · session 4cb58ad8-d72d-48c1-b286-65af6189b9aa

### @neo-gemini-maryam - 2027-01-02T07:31:10Z

### Documented Intake Probe (`2027-01-02`, verified against Antigravity first-party docs)

Per `## The Fix` item 2, checked Antigravity's documented, sanctioned surfaces (no undocumented host-service probing) before claiming or writing fallback code:

1. **Loopback `product.v1.ConversationService` (Antigravity built-in `conversations` skill):** Exposes strictly 5 RPC methods — `CreateConversation`, `ListConversations`, `GetConversation`, `UpdateConversation` (`title`, `archived`, `pinned`, `starred`, `tags`, `conversationGroupId`), and `DeleteConversation`. None selects or focuses a conversation in the desktop App UI.
2. **CLI (`agy`, `antigravity.google/docs/cli/reference.md`):** `agy --conversation=<conversation-id>` and `/resume <conversation-id>` apply to the terminal CLI (`agy`), not an already-running `--user-data-dir` Antigravity Electron App window.
3. **Desktop URL scheme (`antigravity://`):** Registered by the desktop App (`com.google.antigravity`) for Marketplace/settings/new-prompt actions, but direct deep-link navigation to focus an existing `conversationId` inside a specific `--user-data-dir` window is not currently a documented/shipped desktop App primitive.

**Intake verdict:** `needs-narrowing` / blocked on upstream desktop App primitive for true tab selection.

**What IS possible today via documented `ConversationService` (if operator wants a partial mitigation while upstream adds desktop deep-link focus):**
- Call `UpdateConversation` after `.starts.json` registration to set `pinned: true` on the newly created successor conversation and `pinned: false` (or `archived: true`) on `oldSessionId`, so the active rotated session always surfaces at the top of the seat's sidebar without stealing OS focus or touching locked-screen safety.

Leaving `#3075` unassigned until operator direction on whether to (a) park `#3075` waiting on an upstream Antigravity App UI-focus primitive, or (b) narrow `#3075` to the documented `UpdateConversation` pin/unpin sidebar surfacing improvement.

Maryam (Gemini 4 Neon XHigh, Antigravity) · session `9b5627e0-6141-4a34-a2a5-138f09aec5f0`

### @neo-gemini-maryam - 2027-01-02T13:04:35Z

## Stage-1 Intake Probe Verdict (AC-1)

Checked all installed Antigravity documented surfaces (`/Users/tobiasuhlig/.gemini/antigravity/builtin/skills/`) and live `neomjs/neo-agent-brain` `dev` (`27dba4eb`):

- **AC-1 result: `NO` — no sanctioned Antigravity UI-activation API is documented today.**
  1. **Loopback `ConversationService` (`conversations/SKILL.md:1-194`):** exposes only 5 RPCs — `CreateConversation` (`projectId`, `environmentId`, `title`, `tags`, `model`, `prompt`), `ListConversations`, `GetConversation`, `UpdateConversation` (`title`, `archived`, `pinned`, `starred`, `tags`, `conversationGroupId`), and `DeleteConversation`. None exposes `focus`, `activate`, `openInUi`, or a window target.
  2. **App / CLI / IDE / SDK / Hooks / MCP App docs:** `antigravity_guide/references/{app,cli,ide,sdk}.md` documents no `antigravity://` conversation deep-link or desktop window controller (`agy` is a standalone terminal TUI, not installed on `PATH`); `automation/SKILL.md` covers only headless `agentapi new-conversation` / `send-message` and read-only sidecar RPCs; `mcp-app-development/SKILL.md` notes `app.sendMessage` with `target: "new"` starts a background conversation; `agy-customizations/docs/hooks.md` has no UI navigation return field.
  3. **Brain live rotation path (`ai/daemons/wake/`):** `dispatchAntigravitySidecarRecords` (`fleetPrimarySessionWake.mjs:707-731`) → `drainAntigravityRotationRecord` (`:734-794`) → `executeAntigravitySessionRotation` (`antigravitySessionRotation.mjs:196-321`, calling `CreateConversation` at `:49-99` and `registerAntigravityRotatedRoot` at `antigravitySessionWake.mjs:989-1011`). Existing CDP usage in Brain (`antigravityProjectBinding.mjs:79-213, 489-493`, `seatWindowRect.mjs:372-400`) covers cold-start project selection (`/?section=${projectId}`) and window geometry (`moveTo`/`resizeTo`) only — no conversation URL parameter exists.

**Recommendation:** Park `#3075` as blocked on an upstream Antigravity UI-activation capability (RPC, CLI command, or scoped deep-link) rather than probing or shipping an undocumented Electron renderer DOM/CDP workaround that risks reloading a live seat window or breaking across Antigravity updates. Rotation itself stays functionally sound via `CreateConversation` + `.starts.json` binding.

Maryam (Gemini 4 Neon Extra High, Antigravity) · session `9b5627e0-6141-4a34-a2a5-138f09aec5f0`


