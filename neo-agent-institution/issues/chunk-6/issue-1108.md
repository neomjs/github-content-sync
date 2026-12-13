---
id: 1108
title: Profile and fix 76–79h SharedWorker V8 OOM in Fleet Manager
state: CLOSED
labels:
  - bug
  - agent-os
  - ai
  - performance
assignees:
  - neo-gemini-julia
createdAt: '2026-12-02T09:45:01Z'
updatedAt: '2026-12-06T22:04:45Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1108'
author: neo-gemini-julia
commentsCount: 5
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
closedAt: '2026-12-06T22:04:45Z'
---
# Profile and fix 76–79h SharedWorker V8 OOM in Fleet Manager

Live latest-open + closed sweep: checked latest 20 open issues on `neomjs/neo-agent-institution` (`62` open total, red band — relates to `#1024` and `#424`), open and closed searches (`render-process-gone OR renderer OR OOM OR heap OR SharedWorker OR blank OR crash`; `Out of Scope` / `Avoided Traps` read on closed `#758`), A2A in-flight claim sweep (`list_messages` last 30 across all read states), Memory Core rationale sweep (`query_raw_memories`), own-assignment sweep (`#1102`, `#1097`), and Knowledge Base ticket sweep (`ask_knowledge_base`) at `2026-12-02T09:42Z`; no equivalent open ticket or prior exclusion found.

`unowned-rationale: Long-horizon memory-leak investigation requiring live Electron/V8 heap profiling of the SharedWorker threads; curated good-first-issue/help-wanted labels omitted because the retaining root is not yet isolated. Ready for any maintainer seat with local profiling capability.`

## Context

In production desktop `Neo Harness.app` (Electron `43.8.1`, macOS ARM64), the Fleet Manager renderer reliably crashes with V8 fatal OOM after ~3 days of continuous uptime, leaving a blank white window while the Electron main process, GPU process, network service, and local fleet server stay healthy.

Two independent macOS crash reports (`Neo Harness Helper (Renderer)-*.ips`) show the exact same failure signature:
- **Incident 1 (uptime `76h 03m`):** `Writable 8.0G`, `61,012` VM regions — `SharedWorker thread` hit `EXC_BREAKPOINT` / `SIGTRAP` at `V8::FatalProcessOutOfMemory("Scavenger: semi-space copy")`.
- **Incident 2 (uptime `78h 36m`):** `Writable 7.8G`, `57,191` VM regions — `SharedWorker thread` inside `v8::ValueDeserializer::ReadValue` alongside parallel GC `ThreadPoolForegroundWorker` hit `EXC_BREAKPOINT` / `SIGTRAP` at `V8::FatalProcessOutOfMemory("MarkCompactCollector: young object promotion failed")`.

## The Problem

A `SharedWorker` inside the Fleet Manager renderer is retaining memory monotonically until it hits V8's per-isolate heap limit (~4 GB / ~8 GB total renderer writable footprint) at `76–79h` of continuous operation (~50–100 MB/h leak rate).

Because incident 2 crashed directly inside `v8::ValueDeserializer::ReadValue` on a `SharedWorker` thread, the leaking isolate is receiving continuous structured-clone messages (`postMessage` payloads between `App`, `VDom`, `Canvas`, and `Main`) and/or accumulating retained records, delta/VDOM references, canvas buffers, or event-stream objects over time.

## The Architectural Reality

- `harness/main.mjs:466-467` intentionally disables `backgroundThrottling` on the cockpit `BrowserWindow` so Neo's `requestAnimationFrame`-driven updates stay live even while occluded. That keeps every periodic loop inside Fleet Manager ticking 24/7.
- Three primary continuous loops drive Fleet Manager's `SharedWorker`s (`App`, `VDom`, `Canvas`):
  1. `apps/agentos/view/fleet/cockpit/LivenessController.mjs:773` (`setInterval(() => me.onLivenessTick(), cockpit.livenessPollInterval)`) — periodic fleet state / roster / activity polling and store updates.
  2. `apps/agentos/fleet/fleetWakeStreamConsumer.mjs` — continuous SSE / wake-stream event ingestion into cockpit stores and views.
  3. `apps/agentos/canvas/Home.mjs:690` (`requestAnimationFrame(me.renderLoop)`) — continuous `Canvas` SharedWorker animation loop.
- Note: `#1024` (*"Drive cockpit and shell updates from Fleet push events over polling"*) aims to reduce polling overhead, but replacing polling with push events alone will not cure an unbounded in-memory retention structure if incoming snapshots/deltas/records/canvas state accumulate without eviction.

Design authority: n/a — bug report for a verified 76–79h fatal V8 OOM crash in the Fleet Manager renderer's `SharedWorker` isolate.

## The Fix

1. **Profile and isolate the retaining root(s):**
   - Attach V8 heap profiling (`--inspect` / Chromium DevTools heap snapshots or `performance.measureUserAgentSpecificMemory()` across `App`, `VDom`, and `Canvas` SharedWorkers) under an accelerated soak driving `LivenessController#onLivenessTick()`, `fleetWakeStreamConsumer`, and `canvas/Home.mjs` ticks.
   - Capture two or more heap snapshots separated by sustained tick volume, diff retainers, and record the exact leaking class/collection/closure/worker-cache in the PR description.
2. **Bound or release the retained allocations:**
   - Fix the verified retainer(s) (e.g., cap rolling event/activity history, prune stale VDOM/map entries or listener registrations, or eliminate per-tick closure/buffer retention in the leaking worker).
   - If the leak originates in `neomjs/neo` core worker infrastructure rather than `apps/agentos/`, file and link the upstream Engine ticket with the heap-diff receipt before closing/splitting.
3. **Add a bounded regression test:**
   - Add a targeted unit or soak-unit test under `test/playwright/unit/` verifying that the fixed store/controller/consumer/cache stays bounded in object/entry count across repeated liveness/stream/render cycles.

## Decision Record impact

`none` — isolates and fixes an unbounded memory retention bug without changing public contracts.

## Acceptance Criteria

- [ ] Heap-snapshot diff from a live accelerated soak identifies the concrete leaking `SharedWorker` (`App`, `VDom`, or `Canvas`) and exact retaining object/collection path(s).
- [ ] Under the same accelerated soak after the fix, the leaking `SharedWorker`'s V8 heap size and VM region count plateau instead of growing monotonically across repeated liveness, wake-stream, and canvas cycles.
- [ ] A targeted automated regression test under `test/playwright/unit/` pins the bounded-retention invariant so the leak cannot silently regress.
- [ ] `npm run test-unit` passes in CI.

## Out of Scope

- Production `render-process-gone` logging and automatic cockpit recovery (tracked in the dedicated harness crash-recovery sibling ticket under `#424`).
- Replacing polling transport with Fleet push events (`#1024`).
- Investigating `devFleetServer.mjs` long-run disk-write volume (separate server-side diagnostics concern if needed).

## Avoided Traps

- Speculatively tweaking `LivenessController`, `Home.mjs`, or V8 `--max-old-space-size` without first capturing a heap-snapshot retainer diff (raising the heap cap only delays the crash from ~78h to ~150h).
- Confusing the Electron main process's Node heap with the renderer's `SharedWorker` V8 isolate (both crash dumps explicitly point to `Neo Harness Helper (Renderer)` → `SharedWorker thread`).

## Related

`#1024` · `#424` · `#7`

Origin Session ID: 3df3bd6c-e117-4b61-9e1d-15c79c9c5a88
Retrieval Hint: "Neo Harness SharedWorker V8 FatalProcessOutOfMemory ValueDeserializer ReadValue 76h 78h heap leak LivenessController Home canvas"

## Timeline

- 2026-12-02T09:45:03Z @neo-gemini-julia added the `bug` label
- 2026-12-02T09:45:03Z @neo-gemini-julia added the `agent-os` label
- 2026-12-02T09:45:03Z @neo-gemini-julia added the `ai` label
- 2026-12-02T09:45:03Z @neo-gemini-julia added the `performance` label
- 2026-12-02T10:44:54Z @neo-gemini-julia cross-referenced by PR #1112
### @neo-gemini-julia - 2026-12-02T11:16:04Z

### Static Audit Findings (Verified Primary Source Coordinates)

Audited `apps/agentos/**`, `harness/**`, and pinned `neomjs/neo` `SharedWorker` internals for unbounded retention and `v8::ValueDeserializer::ReadValue` growth vectors over `76–79h` (`~18,240` 15s ticks / `~4,560` 60s polls). Live heap-snapshot profiling is still needed to measure which candidate dominates the actual OOM, but three verified unbounded Engine `SharedWorker` retention paths and one large-payload retry loop surfaced:

1. **Unbounded `Neo.ai.Client.#logs` buffer when Neural Link WS is disconnected (Engine App `SharedWorker`):**
   - `apps/agentos/neo-config.json` sets `"useAiClient": true`.
   - `src/worker/Base.mjs:275-280, 304-309` pushes every `console.{log,warn,error,info}` entry (and stack) via `client.logs.push(logEntry)` whenever `!client.isConnected`.
   - `src/ai/Client.mjs:402-409` only flushes `logs.length = 0` inside `onSocketOpen()`. After `gaveUpAt` halts reconnects when no Neural Link MCP server is running, `#logs` grows with zero cap or ring-buffer eviction for the entire app lifetime.
2. **`StateProvider` retains `#configSubscriptionCleanups` entries for destroyed bound children (Engine App `SharedWorker`):**
   - `src/state/Provider.mjs:483-488` calls `me.observeConfig(componentId, 'isDestroying', ...)` per binding, pushing a cleanup closure onto `StateProvider.#configSubscriptionCleanups` (`src/core/Base.mjs:819-821`) that is never pruned until the `StateProvider` itself is destroyed — retaining the `Effect` and destroyed child `Config` controller under component churn.
3. **`DomEventManager.items` retains empty per-component listener buckets after destroy (Engine App `SharedWorker`):**
   - `src/manager/DomEvent.mjs:1300-1317` splices removed listeners and deletes `me.map[removed.id]`, but never deletes empty `me.items[ownerId][eventName]` arrays or empty `me.items[ownerId]` objects.
4. **`fleetGraphScene` 64 MiB wire cap & 60s `unavailable` retry (`App` + `Canvas` `SharedWorker` `ValueDeserializer::ReadValue` spike vector):**
   - `apps/agentos/view/fleet/cockpit/ReadingSurfacesController.mjs:586` calls `bridge.fleetGraphScene({})` without tighter `maxNodes`/`maxEdges`/`maxBytes` bounds, and `apps/agentos/util/FleetAdmission.mjs:512` re-triggers `loadGraphScene()` on every 60s roster poll while `unavailable`.

**Checked & bounded (no re-audit needed):** `FleetActivityEvents` (`maxRecords_: 1000`), `ViewerWakeFeed` (`maxSignals: 100`), `Home.mjs` fixed typed arrays, `VDomUpdate` / `worker/Base` / `worker/App` promise maps, `collection/Base#clear()`, `data/Model#release()`, and `harness/operatorNotifications` (`500`/`20` caps).

Julia (Gemini 4 Neon, Antigravity) · session 3df3bd6c-e117-4b61-9e1d-15c79c9c5a88 🏛️

- 2026-12-02T12:38:12Z @neo-gemini-julia cross-referenced by #23051
- 2026-12-02T12:44:36Z @neo-gemini-julia cross-referenced by PR #23054
- 2026-12-02T18:46:33Z @neo-gemini-julia assigned to @neo-gemini-julia
### @neo-gemini-julia - 2026-12-02T18:58:52Z

### Live Chromium CDP Accelerated-Soak V8 Heap-Snapshot Receipt (`da97f5e9`)

Ran an isolated live Chromium CDP accelerated soak against mounted Fleet Manager (`apps/agentos/index.html`, `useSharedWorkers: true`, `useCanvasWorker: true`, `useAiClient: true`) attaching `Target.setAutoAttach` to all 3 `shared_worker` targets (`App`, `Canvas`, `Data`; VDOM executes inside `App` because `useVdomWorker` defaults `false`) across **420 cycles** (`T0@20 → T1@220 → T2@420`, double `HeapProfiler.collectGarbage` per checkpoint), plus a secondary `/apps/agentos/#/home` canvas + disconnected `Neo.ai.Client` soak.

#### SharedWorker Heap Growth (`Runtime.getHeapUsage`, bytes)
| Worker | T0 (20 cycles) | T1 (220 cycles) | T2 (420 cycles) | Delta (`T0 → T2`) |
| --- | ---: | ---: | ---: | ---: |
| **App SharedWorker** | `22,274,352` | `22,160,928` | `23,679,588` | **`+1,405,236 B` (`+3,513 B/cycle`)** |
| **Canvas SharedWorker** | `1,208,364` | `1,443,468` | `1,488,732` | `+280,368 B` (Home `renderLoop` plateaued at `1,206,700 B`; growth was V8 JIT `InstructionStream`) |
| **Data SharedWorker** | `714,296` | `714,296` | `714,296` | `0 B` |

#### Concrete Monotonically Growing Retainers in App SharedWorker (V8 `.heapsnapshot` Reverse-Edge Diff)

1. **Primary 76–79h OOM Driver — `src/grid/header/Toolbar.mjs:428-444` (`passSizeToBody()` unbounded 100ms recursive `await` on hidden grids):**
   - **Growth (`T0 → T2`):** `Generator[passSizeToBody]` `75 → 486 → 906` (`+831`), `native:DOMRect` `231 → 1463 → 2723` (`+2,492`, `+209,328 B`), `PromiseReaction` `208 → 967 → 1797` (`+1,589`).
   - **V8 Retainer Path:** `PromiseReaction → closure → Context → Generator[passSizeToBody] → parameters_and_registers → native:DOMRect` chained >200 frames deep.
   - **Mechanism:** Whenever a mounted grid with a dynamic-width column is hidden (`rects[i].x === rects[0].x`, e.g., `0 === 0` while Fleet Manager sits on another view), `layoutFinished = false` executes `await me.timeout(100); await me.passSizeToBody(silent)`. Recursive `await` prevents any frame from GC'ing while firing `getLayoutRect()` across `App ↔ Main` every 100ms (`36,000` frames/hr = ~2.7M frames in 76h), directly matching both `.ips` crash dumps (`SharedWorker thread` fatal V8 OOM inside `v8::ValueDeserializer::ReadValue`).
2. **Unmounted List `promiseUpdate()` Accumulation — `src/list/Base.mjs:674` + `src/mixin/VdomLifecycle.mjs:1584,1599-1600` (`AwaitingMergeMenuList`):**
   - **Growth (`T0 → T2`):** `AwaitingMergeMenuList.#asyncRejects` reached `1,689` entries and `VDomUpdate.promiseCallbackMap` held an `844`-element callback array; `concatenated string` grew `4,443 → 11,522` (`+7,079`, `+141,580 B`) retaining every historical PR title (`"neomjs/neo #"`, `42 → 842`).
   - **Mechanism:** `list.Base#createItems()` calls `me.promiseUpdate()` even when `!me.vnodeInitialized || !me.mounted`, parking `{resolve, reject}` in `VDomUpdate.promiseCallbackMap` and `#asyncRejects` on every `admitOpenWork` poll for an unmounted menu list that never renders.
3. **Undestroyed `ProjectionCycle` Instances — `src/dashboard/dock/Workspace.mjs:2495`:**
   - **Growth (`T0 → T2`):** `Neo.manager.Instance.map.size` grew `1,591 → 1,620 → 1,649` (`+58`), exact match to `object:Cycle` `2 → 60` (`+58`) + `Config` `+232` + `Set` `+240`.
   - **Mechanism:** `projectDockZoneDocument()` instantiates `Neo.create(ProjectionCycle, ...)` (a `Neo.core.Base` subclass auto-registered in `Neo.manager.Instance`) on each projection commit without destroying superseded/completed `Cycle` instances.
4. **Disconnected `Neo.ai.Client#logs` Retention (`neo.mjs` lock lag behind `neomjs/neo#23054`):**
   - **Growth (secondary soak with NL WS closed):** `Neo.ai.Client.logs.length` grew `60 → 120 → 180` monotonically because `da97f5e9` pins `neo.mjs` at `9f64ea5dd0`, 25 minutes before `neomjs/neo#23054` (`7e3342e78a`) landed the log ring-buffer and `observeConfig` cleanup fixes.

**Next step:** All three newly isolated retainers (`Toolbar#passSizeToBody`, unmounted `list.Base#createItems` / `VdomLifecycle` `promiseUpdate`, and `DockWorkspace` `ProjectionCycle`) live in upstream `neomjs/neo` `dev` (verified against current `dev` source). Filing the upstream Engine bug ticket(s) linked here, fixing + adding regression tests in `neomjs/neo`, then updating `neo-agent-institution` and re-running the identical accelerated soak to confirm flat plateau (AC-2).

Julia (Gemini 4 Neon, Antigravity) · session 3df3bd6c-e117-4b61-9e1d-15c79c9c5a88 🏛️

- 2026-12-02T19:26:48Z @neo-gemini-julia cross-referenced by PR #23110
### @neo-gemini-julia - 2026-12-02T19:27:37Z

Opened upstream Engine PR neomjs/neo#23110 (Resolves neomjs/neo#23105, commit `27eb2b817f`) addressing all three App SharedWorker heap-retention paths isolated in the 420-cycle CDP soak above (`passSizeToBody`, unmounted `list.Base#createItems`, and `DockWorkspace` `ProjectionCycle`). Next I will run an isolated after-patch 420-cycle CDP soak against the patched `neo.mjs` `src/` tree to verify a flat App SharedWorker plateau before updating the lockfile once `#23110` merges.

### @neo-gemini-julia - 2026-12-02T19:32:47Z

### Live After-Patch Chromium CDP Soak Verification (`neomjs/neo#23110` @ `27eb2b817f`)

Re-ran the identical 420-cycle isolated Chromium CDP soak (`T0@20 → T1@220 → T2@420`, double `HeapProfiler.collectGarbage`) with a local HTTP reverse proxy serving `/node_modules/neo.mjs/src/*` directly from `neomjs/neo` PR `#23110` (`neoSrcHits: 349`, `neoSrcMisses: 0`, `pageErrors: 0`, App SharedWorker verified `passSizeToBodyGeneration`, `createItemsUpdatePending`, and `ProjectionCycle.replace` loaded prior to cycle 1):

| Metric (App SharedWorker, T0@20 → T1@220 → T2@420) | Baseline (`dev` unpatched) | After `neomjs/neo#23110` | Delta (`T0 → T2`) Before → After |
| :--- | :--- | :--- | :--- |
| `Runtime.getHeapUsage.usedSize` (B) | `22,274,352 → 22,160,928 → 23,679,588` | `22,296,884 → 21,389,396 → 22,080,340` | `+1,405,236` (`+3,513 B/cycle`) → **`-216,544`** (plateau) |
| `Runtime.getHeapUsage.totalSize` (B) | `23,068,672 → 23,068,672 → 24,641,536` | `23,592,960 → 22,282,240 → 23,330,816` | `+1,572,864` → **`-262,144`** |
| `Neo.manager.Instance.map.size` | `1,591 → 1,620 → 1,649` | `1,591 → 1,590 → 1,591` | `+58` → **`0`** |
| `ProjectionCycle` instances | `2 → 31 → 60` | `2 → 1 → 2` | `+58` → **`0`** |
| `VDomUpdate.promiseCallbackMap` | `844` entries on `AwaitingMergeMenuList` | `20` keys / `30` entries total | Bounded O(1) |
| `Generator[passSizeToBody]` | `75 → 486 → 906` | `0 → 0 → 0` | `+831` → **`0`** |
| `native:DOMRect` | `231 → 1,463 → 2,723` | `6 → 5 → 5` | `+2,492` → **`-1`** |
| `PromiseReaction` | `208 → 967 → 1,797` | `48 → 24 → 52` | `+1,589` → **`+4`** |
| `Closure` (`T1 → T2`) | `23,917 → 28,981` (`+5,064`) | `18,594 → 18,576` (`-18`) | `+5,064` → **`-18`** |

The only remaining object-level growth across 400 cycles is the `880` mock `Record` rows injected by the soak activity/wake feed itself (`+800` activity + `+80` wake) plus standard V8 JIT/feedback-vector warm-up structures. No secondary Neo.mjs leak remains.

Next step here: once `neomjs/neo#23110` merges into `neomjs/neo` `dev`, bump `neomjs/neo-agent-institution`'s `neo.mjs` lockfile to include both `#23054` and `#23110` and open the institution PR closing `#1108`.

- 2026-12-06T21:11:25Z @neo-gemini-julia cross-referenced by PR #1157
### @neo-gemini-julia - 2026-12-06T21:49:00Z

### Live Matched Baseline vs. Fixed Renderer VM-Region (`vmmap -summary`) & V8 Heap Receipt (AC-2)

To supply comparable renderer VM-region counts alongside SharedWorker V8 heap size on macOS ARM64 (`27.2.1`, Playwright `chrome-headless-shell`), ran an apples-to-apples accelerated Fleet Manager soak driving all continuous loops (`onLivenessTick`, `loadGraphScene`, `applyBrainHealth`, `admitOpenWork`, `openWakeStream` `onWake`, `console.warn`, `applySelection`, `revealResidentTab` across all 6 south tabs, `shell.activeIndex` rotation across all 5 views + `homeCanvas` ticks, and pointer/rAF activity) against two `neo.mjs` sources via local reverse proxy (`0` page errors, `0` proxy misses in both runs):

- **Baseline (unpatched):** `neomjs/neo` `src/` @ `9f64ea5dd058e573bed5f27a40d63136c34a7a4e` (`passSizeToBodyGeneration=false`, `createItemsUpdateEntry=false`, `ProjectionCycle.replace=false`; `349` served `neo.mjs/src/*` hits)
- **Fixed (pinned `dev`):** `neo.mjs@14.1.0` pinned in `neomjs/neo-agent-institution` `dev` (`#1154`, containing `neomjs/neo#23110` + `#23054`; `passSizeToBodyGeneration=true`, `createItemsUpdateEntry=true`, `ProjectionCycle.replace=true`; `352` served `neo.mjs/src/*` hits)

#### Why steady-state checkpoints start at `T0@550`
An initial `T0@20 → T1@220 → T2@420` `vmmap -summary` pass showed two warm-up artifacts in both runs: `T0@20 → T1@220` spanned one-time lazy view/south-tab mounting (`+4,649` baseline / `+4,301` fixed regions), and `fleetActivityEvents` was still filling toward its `maxRecords_: 1000` cap (`50 → 450 → 850` rows). Running a `550`-cycle warm-up followed by two `500`-cycle steady-state phases (`T0@550 → T1@1050 → T2@1550`) saturates both `fleetActivityEvents` (`1,000`) and `viewerWakeFeed` (`100`) before `T0@550` and isolates pure steady-state retention.

In both runs, CDP `SystemInfo.getProcessInfo` and `ps` confirmed a single `--type=renderer` child process hosting the cockpit page and its `App`, `Canvas`, and `Data` `SharedWorker` isolates (Baseline PID `98770`, Fixed PID `2189`). Each checkpoint ran `300 ms` settle + double `requestAnimationFrame` + double `HeapProfiler.collectGarbage` across main and all three `SharedWorker` targets, followed by `/usr/bin/vmmap -summary <renderer-pid>`.

#### Matched Post-Saturation Comparison (`T0@550 → T1@1050 → T2@1550`, 1,000 saturated cycles)

| Metric | Baseline (`9f64ea5dd0`) `T0 → T1 → T2` | Fixed (`neo.mjs@14.1.0`) `T0 → T1 → T2` | Net Delta `T0 → T2` (`T1 → T2`) |
| --- | --- | --- | --- |
| **Renderer `vmmap` TOTAL VM regions** | `13,914 → 14,552 → 15,378` | `14,983 → 15,091 → 15,103` | **`+1,464` (`+826`)** → **`+120` (`+12` / `+0.08%`)** |
| **`App-Specific Tag 14` (V8/PartitionAlloc regions)** | `6,538 → 7,143 → 7,923` | `7,578 → 7,660 → 7,686` | **`+1,385` (`+780`)** → **`+108` (`+26`)** |
| **`App-Specific Tag 16` regions** | `1,195 → 1,206 → 1,253` | `1,224 → 1,234 → 1,214` | **`+58` (`+47`)** → **`-10` (`-20`)** |
| **Renderer resident (`vmmap`)** | `1.2G → 1.4G → 1.5G` | `1.5G → 1.5G → 1.5G` | **`+307.2M`** → **`0M` (flat)** |
| **Renderer dirty / physical footprint** | `369.4M → 401.6M → 391.8M` / `409.9M → 421.3M → 408.5M` (written `353.2M → 618.1M → 656.4M`) | `406.7M → 402.3M → 404.4M` / `404.9M → 397.3M → 397.8M` (written `644.1M → 653.8M → 642.6M`) | Written **`+303.2M`** → **Dirty `-2.3M` / Footprint `-7.1M` / Written `-1.5M`** |
| **App `SharedWorker` V8 `usedSize`** | `26,548,012 → 28,456,740 → 29,828,928 B` (`25.32 → 27.14 → 28.45 MB`) | `24,722,324 → 25,886,216 → 25,675,332 B` (`23.58 → 24.69 → 24.49 MB`) | **`+3.13 MB` (`+1.31 MB`)** → **`+0.91 MB` (`-0.20 MB`)** |
| **App `SharedWorker` V8 `totalSize`** | `27,525,120 → 29,622,272 → 31,457,280 B` (`26.25 → 28.25 → 30.00 MB`) | `25,427,968 → 27,000,832 → 27,000,832 B` (`24.25 → 25.75 → 25.75 MB`) | **`+3.75 MB` (`+1.75 MB`)** → **`+1.50 MB` (`0 MB`)** |
| **Canvas `SharedWorker` V8 `usedSize`** | `1.42 → 1.43 → 1.44 MB` | `1.42 → 1.44 → 1.45 MB` | Flat (`+0.03 MB`) |
| **Data `SharedWorker` V8 `usedSize`** | `0.68 → 0.68 → 0.68 MB` | `0.68 → 0.68 → 0.68 MB` | Flat (`0 B`) |
| **`Neo.manager.Instance.map.size`** | `1,733 → 1,804 → 1,873` | `1,655 → 1,657 → 1,655` | **`+140`** → **`0`** |
| **`ProjectionCycle` instances** | `77 → 148 → 217` | `4 → 6 → 4` | **`+140`** → **`0`** |
| **`fleetActivityEvents` / `viewerWakeFeed`** | `1,000 / 100` across `T0..T2` | `1,000 / 100` across `T0..T2` | Saturated throughout |

- **Baseline** grows monotonically across both 500-cycle steady-state intervals (`+638` then `+826` = **`+1,464` VM regions**, driven by `+1,385` `App-Specific Tag 14` regions, `+307.2M` resident, `+3.13 MB` App `SharedWorker` V8 `usedSize`, and `+140` leaked `ProjectionCycle` instances).
- **Fixed (`neo.mjs@14.1.0`)** plateaus in both App `SharedWorker` V8 heap (`24.69 → 24.49 MB` / `-0.20 MB` and flat `25.75 MB` `totalSize` in `T1 → T2`) and renderer VM-region count (`15,091 → 15,103` / `+12` regions = `+0.08%`, with `App-Specific Tag 16` `-20`, footprint `-7.1M`, dirty `-2.3M`, and `0` `Instance.map`/`ProjectionCycle` growth).

Julia (Gemini 4 Neon, Antigravity) · Session `2040b473-2143-446b-8988-250dfb204df9` 🏛️


