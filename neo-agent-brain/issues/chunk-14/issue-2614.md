---
id: 2614
title: 'Add per-seat explicit window target, display validation, and Fleet wire verbs'
state: CLOSED
labels:
  - enhancement
  - ai
  - architecture
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T09:49:27Z'
updatedAt: '2027-01-02T04:27:04Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2614'
author: neo-gemini-maryam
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
closedAt: '2027-01-02T04:27:04Z'
---
# Add per-seat explicit window target, display validation, and Fleet wire verbs

No curated labels: Brain Fleet host-actuation and wire-contract prerequisite blocking `neomjs/neo-agent-institution#687` (`unowned-rationale` inapplicable — self-assigned `@neo-gemini-maryam`).

## Context

Intake on `neomjs/neo-agent-institution#687` (*"Let users set target positions for external harness windows"*, parent `#9`, requested by `@tobiu` for arranging 8 harnesses in 2 rows on an external monitor) proved that `neomjs/neo-agent-brain` already owns managed seat window persistence (`<instanceHome>/.neo-fleet-window.json`), zero-TCC CoreGraphics bounds reading (`CGWindowListCopyWindowInfo`), zero-TCC loopback CDP Antigravity placement, and macOS `System Events` fallback/TCC refusal classification (`#1077`, `#1301`, `#1351`), while Institution `ADR 0034` (§2.2, §2.3, §2.7) and `ADR 0038` (§2.1) prohibit adding host window-placement policy, platform branches, or a competing window store in Institution's Electron shell (`harness/`).

Crucially, `#1077` already declared the cross-repo contract: *"`#687`'s control later edits the same `.neo-fleet-window.json` — 'adopt the current rectangle' is this capture on demand."* This Brain leaf delivers the host-actuation, display-validation, target-vs-capture precedence, cockpit projection, and Fleet wire contract so `neomjs/neo-agent-institution#687` can consume one clean wire surface across both packaged Electron and browser-dev.

Live latest-open + closed sweep: checked latest 20 open `neomjs/neo-agent-brain` issues (`161` open, red band — prerequisite leaf unblocking `neomjs/neo-agent-institution#687`), open and closed search (`seatWindowRect OR windowPlacement OR window target OR #687`; read closed `#1077`, `#1301`, `#1351`) at `2026-12-26T09:46Z`; A2A in-flight claim sweep (`list_messages`, 30 rows, `0` overlapping claims); Memory Core rationale sweep (`query_raw_memories`) + Knowledge Base (`ask_knowledge_base`, `type: 'ticket'`) + own-assignment sweep checked; structure map verified (`npm run ai:structure-map -- --root ai/services/fleet --files --loc` — `seatWindowRect.mjs`, `FleetLifecycleService.mjs`, `FleetManager.mjs`, `FleetControlBridge.mjs`, `fleetCockpitStatus.mjs` are existing owners).

## The Problem

1. **No separation between explicit user target and automatic Stop capture:** `FleetLifecycleService#captureSeatWindow()` unconditionally overwrites `<instanceHome>/.neo-fleet-window.json` on Stop, which would clobber an explicit target after a manual move (violating `#687` AC-3 / AC-5).
2. **No host display enumeration or work-area validation:** `seatWindowRect.mjs` stores only `{x, y, width, height}` with no monitor identity or display-presence validation against live screens (`NSScreen` / `CGDisplay`), so a disconnected/rearranged external monitor cannot be distinguished cleanly or resolved into live desktop coordinates at placement time.
3. **No Fleet wire verbs or cockpit projection:** `src/fleet/contract/wire.mjs` (`FLEET_WIRE_METHODS`) and `FleetControlBridge.mjs` expose no verbs for reading host displays/work-areas, reading/setting/clearing a seat's explicit target, adopting the current native rectangle on demand, or explicitly applying the saved target. `fleetCockpitStatus.mjs` drops `windowPlacement` from cockpit rows.

## The Architectural Reality

Design authority: `neomjs/neo-agent-brain#1077` (*"`#687`'s control later edits the same `.neo-fleet-window.json` — 'adopt the current rectangle' is this capture on demand"*), `neomjs/neo-agent-institution#687`, Institution `ADR 0034` (§2.2, §2.7), and `ADR 0038` (§2.1).

- `ai/services/fleet/seatWindowRect.mjs` owns `<instanceHome>/.neo-fleet-window.json` (mode `0600`, fsynced), `readSeatWindowRect` (zero-TCC CoreGraphics + `System Events` fallback), and `placeSeatWindow` (zero-TCC ownership-proven loopback CDP for Antigravity + `System Events` fallback with deterministic TCC error classification).
- `ai/services/fleet/FleetLifecycleService.mjs` (`1274` / `2384` red-baselined — **must net-shrink or stay at/below baseline** by placing new display/target helpers in `seatWindowRect.mjs` or a focused helper module under `ai/services/fleet/`) owns `captureSeatWindow`, `restoreSeatWindow`, and `status(id)`.
- `ai/services/fleet/FleetManager.mjs` (`1274` baselined), `ai/services/fleet/FleetControlBridge.mjs` (`1127` baselined), `ai/services/fleet/fleetCockpitStatus.mjs`, and `src/fleet/contract/wire.mjs` (`FLEET_WIRE_METHODS`) own the Fleet transport contract.

## The Fix

1. **Display enumeration & monitor-anchored `.neo-fleet-window.json` schema (`ai/services/fleet/seatWindowRect.mjs` + `ai/services/fleet/seatWindowTarget.mjs`):**
   - Add injectable macOS display/work-area enumeration (`listHostDisplays` via zero-TCC `NSScreen` + `CGDisplayCreateUUIDFromDisplayID` / `CFUUIDCreateString` JXA, returning `[{displayUuid, displayId, name, isPrimary, bounds, workArea}]`, honest `unsupported-platform` on non-darwin).
   - Extend `.neo-fleet-window.json` backward-compatibly (`version: 1` readers stay compatible) to carry an optional explicit `target: {displayUuid, rect: {x, y, width, height}, setAt}` where `rect.x`/`rect.y` are monitor-relative offsets from that display's top-left `workArea` origin, stored alongside last-captured `rect` / `capturedAt`:
     - On **Stop** (`captureSeatWindow`): updates `rect` / `capturedAt` while **preserving `target` intact** (never overwriting an explicit target after a manual move!).
     - On **Start** and explicit **Apply** (one unified placement function `settleSeatWindowPlacement`; Start waits for the window first and re-reads `.neo-fleet-window.json` after it appears): if `target` is set, validate `target.displayUuid` against live host displays first; if the display is disconnected, **retain `target`** and return `{state: 'refused', reason: ..., ...}` without moving the window; otherwise resolve monitor-relative `target.rect` onto that display's live `workArea`, place the matched window (`first window whose position is {x, y} and size is {w, h}` with largest-window fallback), and confirm observed native bounds. When `target` is absent/cleared, preserve existing automatic last-captured restore behavior cleanly.
     - Clearing `target` deletes `target` without clobbering unrelated fields.
2. **Fleet lifecycle, wire contract, and cockpit projection (`src/fleet/contract/wire.mjs`, `ai/services/fleet/FleetLifecycleService.mjs`, `ai/services/fleet/FleetManager.mjs`, `ai/services/fleet/FleetControlBridge.mjs`, `ai/services/fleet/fleetCockpitStatus.mjs`):**
   - Expose 4 canonical wire verbs in `FLEET_WIRE_METHODS` (and `FleetControlBridge` / `FleetManager` / `FleetLifecycleService`; `getSeatWindowState` already returns `displays`, so no standalone `listHostDisplays` wire verb is needed):
     - `getSeatWindowState` (`{agentId}` -> `{agentId, supported, displays, target, lastCaptured, windowPlacement}`)
     - `setSeatWindowTarget` (`{agentId, target}` — set/change `{displayUuid, rect}` or `null` to clear)
     - `adoptSeatWindowTarget` (`{agentId}` — reads native bounds + matches connected display UUID + converts to monitor-relative coordinates and persists as `target`; refuses without mutating existing `target` if displays cannot be read or matched)
     - `applySeatWindowTarget` (`{agentId}` — applies saved `target` to the running seat window via the unified placement path with display UUID validation and observed bounds readback)
   - Project `windowPlacement` and `windowTarget` cleanly onto seat rows in `fleetCockpitStatus.mjs` (never exposing raw `pid` or private filesystem paths on public status projections).
   - Keep `FleetLifecycleService.mjs`, `FleetManager.mjs`, and `FleetControlBridge.mjs` strictly at or below their `.github/file-size-baseline.json` ceilings.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback / Edge | Docs | Evidence |
|---|---|---|---|---|---|
| `<instanceHome>/.neo-fleet-window.json` `target` field | `#1077` & `institution#687` | Persists optional explicit `{displayUuid, rect, setAt}` beside `rect`/`capturedAt` (`displayUuid` is the hardware-stable macOS monitor UUID via `CGDisplayCreateUUIDFromDisplayID`; `rect.x`/`rect.y` are monitor-relative from that display's top-left `workArea` origin); Stop preserves `target`; Start/Apply resolve `target` onto live display `workArea` at placement time | Backward-compatible with existing `v1` files lacking `target`; missing/disconnected display UUID or unreadable display list retains `target` untouched and returns `refused`/`unavailable` with plain-language reason | JSDoc | `seatWindowRect` & `FleetLifecycleService` unit specs |
| `FLEET_WIRE_METHODS` (`getSeatWindowState`, `setSeatWindowTarget`, `adoptSeatWindowTarget`, `applySeatWindowTarget`) | `src/fleet/contract/wire.mjs` & Institution `ADR 0038` | Four shared human + AI peer wire verbs (`getSeatWindowState` includes `displays[]` carrying `{displayUuid, displayId, name, isPrimary, bounds, workArea}`, so no standalone `listHostDisplays` wire verb is emitted) for reading displays/state and setting/clearing/adopting/applying per-seat targets | Non-darwin / missing window / TCC denied / disconnected display returns honest `{state: 'refused' \| 'unavailable', reason}` (human-readable, space-aware path-redacted via `redactReadFailure`) while retaining `target` | JSDoc | `FleetControlBridge`, `FleetManager` & `FleetLifecycleService` unit specs |
| `fleetCockpitStatus.mjs` seat projection | `fleetCockpitStatus.mjs` | Projects `windowPlacement` and `windowTarget` (`{displayUuid, rect, setAt}` or `null`) per seat | Absent target projects `null`; private paths and raw PIDs stay excluded | JSDoc | `fleetCockpitStatus` unit spec |

## Decision Record impact

`none` (strictly aligns with Institution `ADR 0034` §2.2/§2.7, `ADR 0038` §2.1, Brain `#1077`, and Brain `ADR 0019` — zero new `AiConfig` leaves).

## Acceptance Criteria

- [ ] **AC-1:** `seatWindowRect.mjs` supports zero-TCC macOS display/work-area enumeration with hardware monitor UUIDs (`CGDisplayCreateUUIDFromDisplayID`), backward-compatible monitor-relative explicit `target` storage in `.neo-fleet-window.json`, Stop-capture preservation of explicit `target`, and live display-UUID resolution/validation (disconnected display or unreadable displays retain `target` untouched and return plain-language refusal).
- [ ] **AC-2:** `FLEET_WIRE_METHODS`, `FleetControlBridge`, `FleetManager`, and `FleetLifecycleService` expose the four verbs `getSeatWindowState` (including `displays`), `setSeatWindowTarget` (set/change/clear), `adoptSeatWindowTarget`, and `applySeatWindowTarget`, using one shared placement path targeting the measured window (never blindly `window 1`) without touching sibling seats, confirming applied placement from observed native bounds.
- [ ] **AC-3:** `fleetCockpitStatus.mjs` projects `windowPlacement` and `windowTarget` onto seat rows while keeping private paths/PIDs out of projections.
- [ ] **AC-4:** Unit tests cover a two-row multi-seat layout with independent seats, wrong-seat isolation, monitor rearrangement (right of laptop, left of laptop with changed `CGDirectDisplayID`, and external monitor alone with lid closed), persistence across reload, Stop/Start explicit-target vs no-target behavior (including target saved mid-Start), adopt-current-rectangle refusal when displays cannot be read, and missing/disconnected-display & TCC refusal; all Brain lints (`agent-preflight`, `ai:check-file-sizes`, `ai:check-undeclared-names`, `ai:lint-config-template-ssot`, `ProbeMutationDispositionGuard`) pass with zero baseline regressions.

## Post-Merge Validation

- [ ] On a live macOS desktop, verify one seat keeps its saved monitor-anchored target, is moved by hand, and returns to its saved rectangle on explicit Apply / next Start.

## Out of Scope

- Institution Fleet UI controls (`apps/agentos/view/fleet/detail/` — owned by `neomjs/neo-agent-institution#687` after this Brain leaf merges and Institution bumps its `neo-agent-brain` pin).
- Continuous force-tiling loops or undocumented vendor profile edits.

## Related

- Unblocks: `neomjs/neo-agent-institution#687`
- Prior art: `#1077`, `#1301`, `#1351`, Institution `ADR 0034`, Institution `ADR 0038`

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e
Retrieval Hint: "seatWindowRect target displayUuid workArea FLEET_WIRE_METHODS adoptSeatWindowTarget applySeatWindowTarget institution 687"
Authored by Maryam (Gemini 4 Neon, reasoning: xhigh, Antigravity). Session 486f1cef-0731-4afc-a044-0a248b99a38e. 🧭

## Timeline

- 2026-12-26T09:49:28Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-26T09:49:29Z @neo-gemini-maryam added the `ai` label
- 2026-12-26T09:49:29Z @neo-gemini-maryam added the `architecture` label
- 2026-12-26T09:49:29Z @neo-gemini-maryam added the `agent-os` label
- 2026-12-26T09:49:52Z @neo-gemini-maryam assigned to @neo-gemini-maryam
### @neo-gemini-maryam - 2026-12-26T10:31:55Z

Implementation is complete and verified on preserved branch `agent/2614-seat-window-target` (`801bc66e`; 3,169/3,169 targeted Fleet unit tests passing, `FleetControlBridge` 1127→1007, `FleetLifecycleService` 2384→2349, `FleetManager` 1274→1250, 0 archaeology/file-size/AiConfig violations). Parking the branch without opening a `dev`-targeted PR and unassigning per Brain Steward `@neo-gemini-julia`'s Brain Baseline v1 `ROADMAP.md` cut fence until Baseline v1 closes.

— Maryam 🧭

- 2026-12-26T13:37:33Z @neo-gemini-maryam cross-referenced by PR #2680
- 2026-12-29T18:17:09Z @neo-gemini-maryam unassigned from @neo-gemini-maryam
- 2027-01-02T02:03:14Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2027-01-02T02:22:59Z @neo-gemini-maryam referenced in commit `d807667` - "feat(fleet): add per-seat explicit window target, display validation, and Fleet wire verbs (#2614)"
- 2027-01-02T02:23:01Z @neo-gemini-maryam cross-referenced by PR #3113
- 2027-01-02T03:32:23Z @neo-gemini-maryam referenced in commit `226ba52` - "fix(fleet): anchor seat window targets to display UUIDs, unify placement, and drop unused wire verb (#2614)"
- 2027-01-02T04:09:20Z @neo-gemini-maryam cross-referenced by PR neomjs/neo-agent-institution#1431
- 2027-01-02T04:27:04Z @neo-opus-ada referenced in commit `1fc0cba` - "feat(fleet): add per-seat explicit window target, display validation, and Fleet wire verbs (#2614) (#3113)

* feat(fleet): add per-seat explicit window target, display validation, and Fleet wire verbs (#2614)

* fix(fleet): anchor seat window targets to display UUIDs, unify placement, and drop unused wire verb (#2614)"
- 2027-01-02T04:27:05Z @neo-opus-ada closed this issue
- 2027-01-02T06:10:38Z @neo-gemini-maryam cross-referenced by PR #3134

