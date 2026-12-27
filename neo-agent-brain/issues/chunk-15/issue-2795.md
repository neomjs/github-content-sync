---
id: 2795
title: Shrink FleetLifecycleService.mjs below Yellow band via existing fleet siblings
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T19:38:35Z'
updatedAt: '2026-12-27T00:00:48Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2795'
author: neo-gemini-maryam
commentsCount: 1
parentIssue: 212
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-27T00:00:48Z'
---
# Shrink FleetLifecycleService.mjs below Yellow band via existing fleet siblings

## Context

Under Brain Baseline v1 (`ROADMAP.md`, `#212`), `ai/services/fleet/FleetLifecycleService.mjs` dropped from `1,995c` to **`1,784` code LOC** (`3,659` total lines) via `#2762` / PR `#2768`, leaving it in the Yellow band (`>= 1,500c`) on `origin/dev @ 28eddb8a`.

Not marked `good first issue` / `help wanted`: owned Brain Baseline v1 subtractive band-exit slice under `#212`.

Live latest-open + closed sweep: checked latest 20 open issues (`154` open, red band — folds under `#212`), open/closed search (`FleetLifecycleService`, read `#2762`, plus `#2775`/`#2785`, `#2764`/`#2773`, `#2780` confirming zero sibling overlap), A2A `list_messages({status:'all', limit:30})`, `query_raw_memories`, and `ai:structure-map -- --root ai/services/fleet --files --loc` (184 files) at `2026-12-26T19:35Z`; zero duplicate or open-PR overlap.

## The Problem

Three cohesive clusters of pure, `AiConfig`-free helpers — seat-lease & process inspection (`~155c`), harness launch-spec / ambient-env allowlists & Codex MCP output parsing (`~125c`), and runtime-generation recovery / route teardown helpers (`~95c`) — still live inside `FleetLifecycleService.mjs` while existing fleet siblings (`seatRuntimeRecord.mjs`, `deriveHarnessLaunchSpec.mjs`, `runtimeGenerationRecovery.mjs`) own those exact surfaces.

## The Architectural Reality

- `ai/services/fleet/seatRuntimeRecord.mjs` (`105c` -> `~260c`) owns seat runtime/lease record contracts.
- `ai/services/fleet/deriveHarnessLaunchSpec.mjs` (`209c` -> `~335c`) owns harness launch specifications and env projection.
- `ai/services/fleet/runtimeGenerationRecovery.mjs` (`189c` -> `~285c`) owns generation recovery and teardown helpers.
- All three stay `< 350c`, zero `AiConfig`, zero overlap with `#2785` (`managedAgentWorkspacePlan`, `codexConfigToml`, `residentFile`), `#2773` (`wakeReceiver*`), or `#2780` (cockpit read models).
- Preserve `export const SEAT_LEASE_FILE` re-export on `FleetLifecycleService.mjs` (`moveSeatHomes.spec.mjs`, `renameSeat.spec.mjs`), receiver dispatch on `FleetLifecycleService` methods, and `ProbeMutationDispositionGuard.spec.mjs:102` / `FleetRegistryService.spec.mjs:659` / `seatLifecycle.spec.mjs:9` invariants.

## The Fix

Pure subtractive Yellow-band exit (`0` new `.mjs` files, `0` test edits, strictly `net <= 0` repo LOC, zero compression golf):
1. Relocate `SEAT_LEASE_FILE`, `seatLeasePath`, `readSeatLeaseFile`, `BASE_PROCESS_RECORD`, `isUnresolvedCleanup`, `failureMessage`, `UNSUPERVISED_EXIT`, `SYSTEM_ERROR_CODE`, and process-inspection helpers (`execBounded`, `readPs`, `inspectProcess`, `listProcessCommands`, `readShebangLine`, `hasSeatProfile`, `runsSeatLaunch`) into `ai/services/fleet/seatRuntimeRecord.mjs`.
2. Relocate `HARNESS_BINARY_LEAF_KEYS`, `HARNESS_AUTH_MARKERS`, `SURVIVING_HARNESS_TYPES`, `isCuratedAntigravity`, `authHomeOf`, `profileArgOf`, `AMBIENT_ENV_ALLOWLIST`, `AMBIENT_ENV_KEYS`, `PROTO_ENV_KEYS`, `RESERVED_STATIC_ENV_KEYS`, `ENV_KEY_PATTERN`, `AGENT_IDENTITY_PATTERN`, `normalizeAgentIdentity`, `mergeValidatedEnv`, `pickAmbientEnv`, `gitlabProjectOf`, `parseCodexMcpList`, and `isLaunchedRow` into `ai/services/fleet/deriveHarnessLaunchSpec.mjs`.
3. Relocate `hasGenerationFamily`, `shortGenerationId`, `admissionOwnsBridgeToken`, `projectRoute`, `clearBootstrapTimer`, `stopOutcome`, `teardownOpenCodeWakeRoute`, and `abortPendingStarts` into `ai/services/fleet/runtimeGenerationRecovery.mjs`.
4. Re-export `SEAT_LEASE_FILE` verbatim from `FleetLifecycleService.mjs`, preserve all class methods & receiver dispatch (`this.*`), deduplicate shared helpers for `net <= 0` LOC, and ratchet `.github/file-size-baseline.json` downward.

Decision Record impact: aligned-with `neomjs/neo-agent-brain#adr:aiconfig-reactive-provider-ssot`. Design authority: `ROADMAP.md` (Brain Baseline v1).

## Acceptance Criteria

- [ ] **AC-1:** `ai/services/fleet/FleetLifecycleService.mjs` drops from `1,784c` to `<= 1,450c` (exiting Yellow band `>= 1,500c`), all 3 touched siblings stay `< 1,000c`, `0` new `.mjs` files, strictly `net <= 0` repo LOC, zero compression golf, and `npm run ai:check-file-sizes -- --base origin/dev` passes.
- [ ] **AC-2:** All static & ADR-0019 guards pass (`ProbeMutationDispositionGuard.spec.mjs`, `FleetRegistryService.spec.mjs`, `seatLifecycle.spec.mjs`, `ai:lint-config-template-ssot`, `ai:check-undeclared-names`, `check-aiconfig-antipatterns`, `check-aiconfig-test-mutation`, `agent-preflight --no-fix`).
- [ ] **AC-3:** All owning and consumer Playwright unit suites (`FleetLifecycleService.spec.mjs`, `FleetManager.spec.mjs` (both), `FleetRegistryService.spec.mjs`, `moveSeatHomes.spec.mjs`, `renameSeat.spec.mjs`, `ownModeMcpPlane.spec.mjs`, `onboardPeer.spec.mjs`, `ProbeMutationDispositionGuard.spec.mjs`, `seatLifecycle.spec.mjs`) pass AND a portable source-bound differential + planted-mutant witness (`0` unexpected diffs, `>= 6/6` mutants convicted) proves exact runtime parity.

## Out of Scope

- Touching `managedAgentWorkspacePlan.mjs`, `codexConfigToml.mjs`, `residentFile.mjs` (`#2775`), `wakeReceiver*` (`#2764`), `FleetManager.mjs`/`devFleetServer.mjs` (`#2543`), cockpit read-model adapters (`#2780`), changing lifecycle semantics, or creating new `.mjs` files.

## Related

- Parent: `#212`
- Prior slice: `#2762`

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e
Retrieval Hint: "FleetLifecycleService Yellow exit seatRuntimeRecord deriveHarnessLaunchSpec runtimeGenerationRecovery"

## Timeline

- 2026-12-26T19:38:36Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-26T19:38:36Z @neo-gemini-maryam added the `ai` label
- 2026-12-26T19:38:36Z @neo-gemini-maryam added the `refactoring` label
- 2026-12-26T19:39:08Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-26T19:39:16Z @neo-gemini-maryam added parent issue #212
### @neo-gemini-maryam - 2026-12-26T22:38:01Z

## Portable Differential + Planted-Mutant Witness (`#2795`)

Verified against `origin/dev @ 91d1cf35` (`FleetLifecycleService.mjs` `1,784c → 1,408c`, `-376c`; total code LOC `2,287 → 2,270`, `-17c`; doc lines `1,805 → 1,831`, `+26`; `0` new `.mjs`; `0` test edits):
- **Differential base (`origin/dev`) vs candidate:** `0 unexpected diff(s)`
- **Candidate sibling contract checks:** `0 error(s)`
- **Static ADR-0019 + import-order checks:** `0 error(s)`
- **Unmutated mutant-clone positive control:** `PASS (0 diffs, 0 sibling errors)`
- **Planted mutants convicted:** `9/9` (`M1`–`M9` across `seatRuntimeRecord.mjs`, `deriveHarnessLaunchSpec.mjs`, `runtimeGenerationRecovery.mjs`, and `FleetLifecycleService.mjs`)

To reproduce on any checkout of the PR branch:
```bash
node /tmp/fleetLifecycle-2795.diffharness.mjs --base-ref origin/dev --worktree .
```

<details><summary>Portable witness script (<code>fleetLifecycle-2795.diffharness.mjs</code>)</summary>

```js
#!/usr/bin/env node
/**
 * @summary Portable differential + planted-mutant witness for neomjs/neo-agent-brain#2795
 * (shrinking FleetLifecycleService.mjs below the Yellow band via existing fleet siblings).
 * Compares base ref against candidate worktree across seat-lease/process inspection,
 * env-allowlist/identity/Codex-MCP/launch-spec helpers, generation-recovery/teardown/antigravity
 * helpers, receiver-dispatch overrides, and SEAT_LEASE_FILE re-export, then convicts 9/9 planted mutants.
 */
import {execFileSync, spawnSync} from 'node:child_process';
import fs                        from 'node:fs';
import os                        from 'node:os';
import path                      from 'node:path';
import process                   from 'node:process';
import {isDeepStrictEqual}       from 'node:util';

const DEFAULT_WORKTREE = process.cwd();
const DEFAULT_BASE_REF = '28eddb8a';

const TOUCHED_FILES = [
    'ai/services/fleet/FleetLifecycleService.mjs',
    'ai/services/fleet/seatRuntimeRecord.mjs',
    'ai/services/fleet/deriveHarnessLaunchSpec.mjs',
    'ai/services/fleet/runtimeGenerationRecovery.mjs'
];

function parseArgs(argv) {
    const out = {worktree: DEFAULT_WORKTREE, baseRef: DEFAULT_BASE_REF};
    for (let i = 0; i < argv.length; i++) {
        if (argv[i] === '--worktree' && argv[i + 1]) out.worktree = path.resolve(argv[++i]);
        else if (argv[i] === '--base-ref' && argv[i + 1]) out.baseRef = argv[++i];
    }
    return out;
}

function materializeTree(worktree, baseRef, mode, scratchRoot) {
    const dir = fs.mkdtempSync(path.join(scratchRoot, `${mode}-`));
    if (mode === 'base' || mode === 'mutant') {
        const ref = mode === 'base' ? baseRef : 'HEAD';
        const tar = execFileSync('git', ['archive', ref], {cwd: worktree, maxBuffer: 256 * 1024 * 1024});
        const res = spawnSync('tar', ['-x', '-C', dir], {input: tar});
        if (res.status !== 0) throw new Error(`tar extract failed: ${res.stderr?.toString()}`);
        fs.symlinkSync(path.join(worktree, 'node_modules'), path.join(dir, 'node_modules'));
        if (mode === 'mutant') {
            for (const rel of TOUCHED_FILES) {
                fs.copyFileSync(path.join(worktree, rel), path.join(dir, rel));
            }
        }
        return dir;
    }
    return worktree;
}

// Inline probe executed in an isolated Node process per tree (base / candidate / mutant).
const DIFFERENTIAL_PROBE_SCRIPT = `
import {EventEmitter} from 'node:events';
import fs from 'node:fs';
import os from 'node:os';
import path from 'node:path';
import {pathToFileURL} from 'node:url';

const root = process.env.WITNESS_ROOT;
const mode = process.env.WITNESS_MODE;
const tmp  = fs.mkdtempSync(path.join(os.tmpdir(), 'fls-2795-run-'));

const toUrl = rel => pathToFileURL(path.join(root, rel)).href;

globalThis.Neo = {config: {environment: 'development', unitTestMode: true}};
await import('neo.mjs/src/Neo.mjs');
await import('neo.mjs/src/core/_export.mjs');
const {setup} = await import(toUrl('test/playwright/setup.mjs'));
setup({neoConfig: {unitTestMode: true}, appConfig: {name: 'Witness2795', isMounted: () => true, vnodeInitialising: false}});

const flsMod   = await import(toUrl('ai/services/fleet/FleetLifecycleService.mjs'));
const FLS      = flsMod.default;
const dhlMod   = await import(toUrl('ai/services/fleet/deriveHarnessLaunchSpec.mjs'));
const srrMod   = await import(toUrl('ai/services/fleet/seatRuntimeRecord.mjs'));
const rgrMod   = await import(toUrl('ai/services/fleet/runtimeGenerationRecovery.mjs'));
const apbMod   = await import(toUrl('ai/services/fleet/antigravityProjectBinding.mjs'));

const results = {};

// 1. Export parity: SEAT_LEASE_FILE
results.seatLeaseFileExport = flsMod.SEAT_LEASE_FILE;

// 2. deriveHarnessLaunchSpec across all 8 launchable families + wake address + authMode
results.launchSpecs = {};
for (const harnessType of dhlMod.LAUNCHABLE_HARNESS_TYPES) {
    const spec = dhlMod.deriveHarnessLaunchSpec({
        harnessType,
        instanceHome   : '/srv/instances/seat-1/' + harnessType,
        binaryPath     : '/opt/bin/' + harnessType,
        cwd            : '/srv/checkouts/seat-1/org/repo',
        serverPassword : 'pw-token',
        model          : 'test-model',
        reasoningEffort: 'high'
    });
    results.launchSpecs[harnessType] = {
        spec,
        authMode   : dhlMod.getHarnessAuthMode(harnessType),
        wakeAddress: dhlMod.deriveHarnessWakeAddress({harnessType, instanceHome: '/srv/instances/seat-1/' + harnessType}),
        codexHome  : dhlMod.deriveCodexHome({harnessType, instanceHome: '/srv/instances/seat-1/' + harnessType}),
        guiProfile : dhlMod.guiProfileDir(harnessType, '/srv/instances/seat-1/' + harnessType)
    };
}

// 3. FleetLifecycleService.resolveLaunch (curated, raw, __proto__ rejection, receiver dispatch override)
{
    const baseRoot = path.join(tmp, 'inst-root');
    const origGetBin  = FLS.getHarnessBinaryPath;
    const origGetRoot = FLS.getInstanceRoot;
    let binHookCalls = 0, rootHookCalls = 0;

    FLS.getHarnessBinaryPath = function(t) { binHookCalls++; return '/custom/bin/' + t };
    FLS.getInstanceRoot      = function()  { rootHookCalls++; return baseRoot };
    try {
        const curated = FLS.resolveLaunch({id: 's1', harnessType: 'codex', model: 'm1', reasoningEffort: 'low'});
        const raw     = FLS.resolveLaunch({id: 's2', harnessType: 'codex', metadata: {launch: {command: '/bin/sh', args: ['-c', 'true'], env: {FOO: 'bar'}}}});
        let protoErr = null;
        try {
            FLS.resolveLaunch({id: 's3', harnessType: 'codex', metadata: {launch: {command: '/bin/sh', env: JSON.parse('{"__proto__":"bad"}')}}});
        } catch (e) { protoErr = /prototype-mutating key '__proto__'/.test(e.message) }
        results.resolveLaunch = {
            curatedCommand : curated.command,
            curatedHomeRel : path.relative(baseRoot, curated.instanceHome),
            rawCommand     : raw.command,
            rawEnv         : raw.env,
            protoRejected  : protoErr,
            binHookCalls,
            rootHookCalls
        };
    } finally {
        FLS.getHarnessBinaryPath = origGetBin;
        FLS.getInstanceRoot      = origGetRoot;
    }
}

// 4. FleetLifecycleService.start receiver-dispatch override on resolveLaunch + reserved env rejection + GitLab env + ambient env
{
    const fakeBin = path.join(tmp, 'fake-harness');
    fs.writeFileSync(fakeBin, '#!/bin/sh\\nexit 0\\n', {mode: 0o755});
    const instRoot = path.join(tmp, 'start-root');
    fs.mkdirSync(instRoot, {recursive: true});

    const resetFls = () => {
        FLS.processes.clear();
        FLS.pendingStarts.clear();
        FLS.attemptDependencies.clear();
        FLS.leasesAdopted = true;
        FLS.instanceRoot = instRoot;
        FLS.harnessBinaryPaths = {codex: fakeBin, antigravity: fakeBin};
        FLS.execFileFn = () => {};
        FLS.installedRuntime = null;
    };

    // 4a: receiver override on resolveLaunch must be honored by start()
    resetFls();
    let resolveLaunchOverrideCalled = 0;
    const origResolveLaunch = FLS.resolveLaunch;
    const spawned = [];
    FLS.resolveLaunch = function(agent, opts) {
        resolveLaunchOverrideCalled++;
        return origResolveLaunch.call(this, agent, opts);
    };
    FLS.registry = {
        getDefinition  : id => ({
            id, harnessType: 'codex', githubUsername: '@Alice-Dev', forge: 'gitlab',
            forgeHost: 'https://gitlab.example.test',
            metadata : {repo: {forge: 'gitlab', cloneUrl: 'https://gitlab.example.test/team/proj.git', repoSlug: 'team/proj'}}
        }),
        resolveCredential: () => 'glpat-secret',
        mintBridgeToken  : () => ({token: 'bridge-tok'})
    };
    FLS.spawnFn = (cmd, args, opts) => {
        spawned.push({cmd, args, envKeys: Object.keys(opts.env).sort(), gitlabProject: opts.env.NEO_GITLAB_PROJECT, identity: opts.env.NEO_AGENT_IDENTITY});
        const child = new EventEmitter();
        child.pid = 424242;
        child.stderr = new EventEmitter();
        child.kill = () => child.emit('exit', 0, null);
        return child;
    };
    try {
        const st = FLS.start('gl-seat', {resolvedProcessEnvironment: {PATH: process.env.PATH, HOME: '/tmp/h'}});
        // 4b: reserved slot collision check (NEO_NL_TOOL_PROJECTION_MODE)
        let reservedErr = null;
        FLS.registry = {
            getDefinition: () => ({
                id: 'bad-slot', harnessType: 'codex', githubUsername: 'bob',
                metadata: {launch: {command: fakeBin, args: [], env: {NEO_NL_TOOL_PROJECTION_MODE: 'override'}}}
            }),
            resolveCredential: () => 'ghp-secret',
            mintBridgeToken  : () => ({token: 'b'})
        };
        try { FLS.start('bad-slot') } catch (e) { reservedErr = /collides with a reserved env slot/.test(e.message) }
        results.startDispatch = {
            resolveLaunchOverrideCalled,
            startedState   : st.state,
            gitlabProject  : spawned[0]?.gitlabProject,
            identity       : spawned[0]?.identity,
            reservedBlocked: reservedErr
        };
    } finally {
        FLS.resolveLaunch = origResolveLaunch;
    }
}

// 5. Lease adoption + process inspection + receiver-dispatch overrides (live, gone, unknown, invalid lease)
{
    const fakeBin = path.join(tmp, 'app-bin');
    fs.writeFileSync(fakeBin, '#!/usr/bin/env node\\n', {mode: 0o755});
    const instRoot = path.join(tmp, 'adopt-root');
    const makeLease = (agentId, harnessType, payload) => {
        const home = path.join(instRoot, agentId, 'harness', harnessType);
        fs.mkdirSync(home, {recursive: true});
        fs.writeFileSync(path.join(home, flsMod.SEAT_LEASE_FILE), JSON.stringify(payload));
        return home;
    };

    const agHomeGone    = makeLease('ag-gone', 'antigravity', {version: 1, agentId: 'ag-gone', harnessType: 'antigravity', pid: 50001, pidStartedAt: 'Mon Jan 1 00:00:00 2026', startedAt: '2026-01-01T00:00:00Z', cwd: '/tmp'});
    const agHomeLive    = makeLease('ag-live', 'antigravity', {version: 1, agentId: 'ag-live', harnessType: 'antigravity', pid: 50002, pidStartedAt: 'Mon Jan 1 00:00:00 2026', startedAt: '2026-01-01T00:00:00Z', cwd: '/tmp'});
    const agHomeSubstr  = makeLease('ag-sub',  'antigravity', {version: 1, agentId: 'ag-sub',  harnessType: 'antigravity', pid: 50003, pidStartedAt: 'Mon Jan 1 00:00:00 2026', startedAt: '2026-01-01T00:00:00Z', cwd: '/tmp'});

    FLS.processes.clear();
    FLS.leasesAdopted = true;
    FLS.instanceRoot = instRoot;
    FLS.harnessBinaryPaths = {antigravity: fakeBin};
    FLS.processSignalFn = (pid, sig) => { if (pid === 50001) { const e = new Error('ESRCH'); e.code = 'ESRCH'; throw e } };
    FLS.processInspectFn = pid => {
        if (pid === 50002) return {startedAt: 'Mon Jan 1 00:00:00 2026', exited: false, command: '/usr/bin/env node ' + fakeBin + ' --user-data-dir=' + agHomeLive + ' --remote-debugging-port=0'};
        // Prefix-collision attack: longer path must NOT match exact profile arg!
        if (pid === 50003) return {startedAt: 'Mon Jan 1 00:00:00 2026', exited: false, command: '/usr/bin/env node ' + fakeBin + ' --user-data-dir=' + agHomeSubstr + '-other --remote-debugging-port=0'};
        return null;
    };

    let probeCalls = 0, removeCalls = 0, holdCalls = 0;
    const origProbe = FLS.probeSeat, origRemove = FLS.removeSeatLease, origHold = FLS.holdUnidentifiedSeat;
    FLS.probeSeat            = function(r) { probeCalls++; return origProbe.call(this, r) };
    FLS.removeSeatLease      = function(r) { removeCalls++; return origRemove.call(this, r) };
    FLS.holdUnidentifiedSeat = function(r) { holdCalls++; return origHold.call(this, r) };
    try {
        FLS.adoptLeasedSeat({id: 'ag-gone', harnessType: 'antigravity'});
        FLS.adoptLeasedSeat({id: 'ag-live', harnessType: 'antigravity'});
        FLS.adoptLeasedSeat({id: 'ag-sub',  harnessType: 'antigravity'});
        results.adoptLeasedSeat = {
            gone : {state: FLS.processes.get('ag-gone')?.state, reason: FLS.processes.get('ag-gone')?.failureReason, leaseGone: !fs.existsSync(path.join(agHomeGone, flsMod.SEAT_LEASE_FILE))},
            live : {state: FLS.processes.get('ag-live')?.state, adopted: FLS.processes.get('ag-live')?.adopted},
            sub  : {state: FLS.processes.get('ag-sub')?.state, ownershipUnresolved: FLS.processes.get('ag-sub')?.ownershipUnresolved},
            hooks: {probeCalls, removeCalls, holdCalls}
        };
    } finally {
        FLS.probeSeat            = origProbe;
        FLS.removeSeatLease      = origRemove;
        FLS.holdUnidentifiedSeat = origHold;
    }
}

// 6. Pending starts abort + stopOutcome + teardownOpenCodeWakeRoute
{
    FLS.processes.clear();
    FLS.pendingStarts.clear();
    FLS.leasesAdopted = true;
    const s1 = FLS.beginStart('pend-1');
    const s2 = FLS.beginStart('pend-1');
    const skipRes = FLS.skipDependencies('pend-1');
    const skipRes2 = FLS.skipDependencies('pend-1');
    const stopRes = await FLS.stop('pend-1');
    const stopRes2 = await FLS.stop('pend-1');
    FLS.finishStart('pend-1', s1);
    FLS.finishStart('pend-1', s2);

    // OpenCode teardown via finalizeExitedProcess
    const envFile = path.join(tmp, 'oc-envelope.json');
    fs.writeFileSync(envFile, '{}');
    const rec = {
        id: 'oc-1', state: 'running', wakeRoute: {state: 'starting', reason: null, port: 1234, sessionId: 's', projectId: 'p', directory: '/tmp', envelopePath: envFile},
        openCodeBootstrapTimer: setTimeout(() => {}, 60000), electronProfile: null, crashpadExecutable: null, stopRequested: true
    };
    await FLS.finalizeExitedProcess(rec, {code: 0, signal: null});
    results.pendingAndWake = {
        skipCount1  : skipRes.skippedStarts,
        skipCount2  : skipRes2.skippedStarts,
        stopCanceled: stopRes.canceledStarts,
        stopSuccess : stopRes.success,
        stopRepeat  : stopRes2.canceledStarts ?? 0,
        wakeState   : rec.wakeRoute.state,
        wakeReason  : rec.wakeRoute.reason,
        envRemoved  : !fs.existsSync(envFile)
    };
}

// 7. Codex MCP inspection (parseCodexMcpList with benign banner + isLaunchedRow)
{
    const {createManagedAgentWorkspacePlan} = await import(toUrl('ai/services/fleet/managedAgentWorkspacePlan.mjs'));
    const {NODE_RUNTIME_ENV}                = await import(toUrl('ai/services/fleet/deriveNodeRuntimeEnv.mjs'));
    const {LAUNCHER_ENTRYPOINT}             = await import(toUrl('ai/services/fleet/managedAgentWorkspacePlan.mjs'));
    const {LAUNCH_ISSUER_ENV_VAR, LAUNCH_GRANT_ENV_VAR} = await import(toUrl('ai/services/fleet/mcpLaunchAdmission.mjs'));
    const matrix = {'memory-core': true, 'knowledge-base': true, 'neural-link': true, 'github-workflow': true, 'gitlab-workflow': false};
    const target = {
        kind: 'tenant', credentialEnvVar: 'NEO_MCP_REMOTE_TOKEN',
        resources: {'memory-core': {url: 'https://plane.example.test/mc/mcp'}, 'knowledge-base': {url: 'https://plane.example.test/kb/mcp'}}
    };
    const plan = createManagedAgentWorkspacePlan({
        agent: {id: 'cx', harnessType: 'codex'}, mcpMatrix: matrix, mcpTarget: target
    }).mcpServers.map(r => ({
        ...r,
        sourceRoot : '/srv/rt',
        command    : '/srv/node',
        args       : ['/srv/rt/' + r.entrypoint],
        environment: NODE_RUNTIME_ENV
    }));
    const installed = plan.map(r => r.target === 'tenant'
        ? {name: r.name, enabled: r.enabled, transport: {type: 'streamable_http', url: r.url, bearer_token_env_var: 'NEO_MCP_REMOTE_TOKEN'}}
        : r.key === 'neural-link'
            ? {name: r.name, enabled: r.enabled, transport: {type: 'stdio', command: r.command, args: [path.join(r.sourceRoot, LAUNCHER_ENTRYPOINT), '--server', r.key], env: {...NODE_RUNTIME_ENV, NEO_AGENT_IDENTITY: 'cx-user', [LAUNCH_ISSUER_ENV_VAR]: 'http://127.0.0.1:9999', [LAUNCH_GRANT_ENV_VAR]: 'g.s'}}}
            : {name: r.name, enabled: r.enabled, transport: {type: 'stdio', env: NODE_RUNTIME_ENV}});
    FLS.execFileFn = (_cmd, _args, _opts, cb) => cb(null, 'WARNING: benign prefix\\n' + JSON.stringify(installed), '');
    const receipt = await FLS.inspectPreparedRemoteMcpAdapter({
        agent: {id: 'cx', harnessType: 'codex', githubUsername: '@cx-user'},
        binaryPath: '/opt/codex', repoPath: '/srv/repo', instanceHome: '/srv/home',
        mcpMatrix: matrix, mcpTarget: target, mcpPlan: plan, launched: ['neural-link']
    });
    results.codexInspect = receipt;
}

// 8. finishAntigravityStart (success with receiver overrides on activateLaunchAdmission & markHarnessGenerationProven + refusal path)
{
    FLS.processes.clear();
    FLS.pendingStarts.clear();
    FLS.leasesAdopted = true;
    const ac = new AbortController();
    const rec = {
        id: 'ag-fin', state: 'running', pid: 7777, pidStartedAt: 'Tue Jan 2 00:00:00 2026',
        instanceHome: tmp, cwd: tmp, runtimeStart: null, ownershipUnresolved: false, cleanupUnresolved: false
    };
    FLS.processes.set('ag-fin', rec);
    let activated = 0, proven = 0;
    const origActivate = FLS.activateLaunchAdmission, origProven = FLS.markHarnessGenerationProven, origProbe = FLS.probeSeat, origAdm = FLS.launchAdmission;
    FLS.probeSeat = () => 'live';
    FLS.activateLaunchAdmission = async () => { activated++ };
    FLS.markHarnessGenerationProven = async () => { proven++ };
    FLS.launchAdmission = {statusOf: () => ({state: 'reserved', generation: 'gen-1'}), holds: () => false, revoke: () => {}};
    try {
        const out = await FLS.finishAntigravityStart({
            id: 'ag-fin', agent: {id: 'ag-fin'}, record: rec, env: {},
            opts: {startSignal: ac.signal, launchAdmission: {generation: 'gen-1', plan: []}, remoteMcpCapability: {harnessGeneration: {family: 'antigravity', generationId: '0123456789abcdef', shortVersion: '1.0'}}},
            callback: async () => {}
        });

        // Refusal branch
        let refusalCode = null, refusalGen = null;
        const rec2 = {...rec, id: 'ag-ref', state: 'running'};
        FLS.processes.set('ag-ref', rec2);
        const origStop = FLS.stop;
        FLS.stop = async () => { rec2.state = 'stopped'; return {success: true, id: 'ag-ref', state: 'stopped', cleanupUnresolved: false} };
        try {
            await FLS.finishAntigravityStart({
                id: 'ag-ref', agent: {id: 'ag-ref'}, record: rec2, env: {},
                opts: {startSignal: ac.signal, launchAdmission: {generation: 'gen-2', plan: []}, remoteMcpCapability: {harnessGeneration: {family: 'antigravity', generationId: 'fedcba9876543210', shortVersion: '2.0'}}},
                callback: async () => { throw new apbMod.AntigravityProjectBindingRefusal('route-mismatch') }
            });
        } catch (err) {
            refusalCode = err.code;
            refusalGen  = err.harnessBindingRefusal;
        } finally {
            FLS.stop = origStop;
        }

        results.finishAntigravity = {state: out.state, activated, proven, refusalCode, refusalGen};
    } finally {
        FLS.activateLaunchAdmission     = origActivate;
        FLS.markHarnessGenerationProven = origProven;
        FLS.probeSeat                   = origProbe;
        FLS.launchAdmission             = origAdm;
    }
}

// 9. Candidate-only direct sibling export & helper verification
if (mode !== 'base') {
    const reqSrr = ['SEAT_LEASE_FILE', 'seatLeasePath', 'readSeatLeaseFile', 'BASE_PROCESS_RECORD',
        'isUnresolvedCleanup', 'failureMessage', 'UNSUPERVISED_EXIT', 'SYSTEM_ERROR_CODE',
        'execBounded', 'readPs', 'inspectProcess', 'listProcessCommands', 'readShebangLine',
        'hasSeatProfile', 'runsSeatLaunch', 'adoptLeasedSeatRecord'];
    const reqDhl = ['HARNESS_BINARY_LEAF_KEYS', 'HARNESS_AUTH_MARKERS', 'SURVIVING_HARNESS_TYPES',
        'isCuratedAntigravity', 'authHomeOf', 'profileArgOf', 'AMBIENT_ENV_ALLOWLIST', 'AMBIENT_ENV_KEYS',
        'PROTO_ENV_KEYS', 'ENV_KEY_PATTERN', 'AGENT_IDENTITY_PATTERN',
        'normalizeAgentIdentity', 'mergeValidatedEnv', 'pickAmbientEnv', 'gitlabProjectOf',
        'parseCodexMcpList', 'isLaunchedRow', 'resolveAgentLaunchSpec'];
    const reqRgr = ['hasGenerationFamily', 'shortGenerationId', 'admissionOwnsBridgeToken',
        'projectRoute', 'clearBootstrapTimer', 'stopOutcome', 'teardownOpenCodeWakeRoute',
        'abortPendingStarts', 'finishAntigravityStartRecord'];

    const missing = [
        ...reqSrr.filter(k => !(k in srrMod)).map(k => 'srr:' + k),
        ...reqDhl.filter(k => !(k in dhlMod)).map(k => 'dhl:' + k),
        ...reqRgr.filter(k => !(k in rgrMod)).map(k => 'rgr:' + k)
    ];

    const execOut = await srrMod.execBounded((_c, _a, _o, cb) => cb(null, 'ok', ''), 'x', []);
    const picked  = dhlMod.pickAmbientEnv({PATH: '/bin', GH_TOKEN: 'secret', HOME: '/h'}, {EXTRA: '1'});
    const merged  = dhlMod.mergeValidatedEnv({A: '1'}, {check: () => null});
    const proj    = rgrMod.projectRoute({state: 'ready', reason: null, port: 4444, adapter: 'oc'}, true);
    const abMap   = new Map([['s', new Map([['k', {stop: new AbortController(), skip: new AbortController()}]] )] ]);
    const abCnt   = rgrMod.abortPendingStarts(abMap, 's', 'stop', 'bye');

    results.siblingChecks = {
        missing,
        leaseSame       : srrMod.SEAT_LEASE_FILE === flsMod.SEAT_LEASE_FILE,
        hasProfileExact : srrMod.hasSeatProfile('/app --user-data-dir=/a/b --x', '--user-data-dir=/a/b'),
        hasProfilePrefix: srrMod.hasSeatProfile('/app --user-data-dir=/a/b-extra --x', '--user-data-dir=/a/b'),
        execOut,
        pickedKeys      : Object.keys(picked).sort(),
        merged,
        protoHasKey     : dhlMod.PROTO_ENV_KEYS.includes('__proto__'),
        normId          : dhlMod.normalizeAgentIdentity('  @User-1 '),
        shortGen        : rgrMod.shortGenerationId('0123456789abcdef'),
        ownsBridge      : rgrMod.admissionOwnsBridgeToken({id: 'r'}, {plan: [{key: 'neural-link', enabled: true}]}),
        projPort        : proj.port,
        abCnt
    };
}

fs.rmSync(tmp, {recursive: true, force: true});
process.stdout.write('__WITNESS_JSON__' + JSON.stringify(results) + '\\n');
`;

function runProbe(treeDir, mode) {
    const res = spawnSync(process.execPath, [
        '--import', path.join(treeDir, 'test/playwright/configTemplateResolver.mjs'),
        '--input-type=module',
        '-e', DIFFERENTIAL_PROBE_SCRIPT
    ], {
        cwd     : treeDir,
        encoding: 'utf8',
        env     : {...process.env, WITNESS_ROOT: treeDir, WITNESS_MODE: mode, UNIT_TEST_MODE: 'true'}
    });

    const marker = '__WITNESS_JSON__';
    const line   = (res.stdout || '').split('\n').find(l => l.startsWith(marker));
    if (res.status !== 0 || !line) {
        return {ok: false, status: res.status, stderr: (res.stderr || '').slice(-800), stdout: (res.stdout || '').slice(-400)};
    }
    return {ok: true, data: JSON.parse(line.slice(marker.length))};
}

function assertSiblingChecks(sc) {
    const errors = [];
    if (!sc) return ['missing siblingChecks payload'];
    if (sc.missing.length) errors.push(`missing exports: ${sc.missing.join(', ')}`);
    if (!sc.leaseSame) errors.push('SEAT_LEASE_FILE re-export mismatch');
    if (sc.hasProfileExact !== true) errors.push('hasSeatProfile exact match failed');
    if (sc.hasProfilePrefix !== false) errors.push('hasSeatProfile falsely matched prefix');
    if (sc.execOut !== 'ok') errors.push('execBounded output mismatch');
    if (!isDeepStrictEqual(sc.pickedKeys, ['EXTRA', 'HOME', 'PATH'])) errors.push('pickAmbientEnv leak or drop');
    if (!isDeepStrictEqual(sc.merged, {A: '1'})) errors.push('mergeValidatedEnv mismatch');
    if (!sc.protoHasKey) errors.push('PROTO_ENV_KEYS missing __proto__');
    if (sc.normId !== 'User-1') errors.push('normalizeAgentIdentity mismatch');
    if (sc.shortGen !== '0123456789ab') errors.push('shortGenerationId mismatch');
    if (sc.ownsBridge !== true) errors.push('admissionOwnsBridgeToken mismatch');
    if (sc.projPort !== 4444) errors.push('projectRoute mismatch');
    if (sc.abCnt !== 1) errors.push(`abortPendingStarts count mismatch: ${sc.abCnt}`);
    return errors;
}

function diffResults(baseData, candData) {
    const diffs = [];
    for (const key of Object.keys(baseData)) {
        if (!isDeepStrictEqual(baseData[key], candData[key])) {
            diffs.push({key, base: baseData[key], candidate: candData[key]});
        }
    }
    return diffs;
}

function checkStaticContracts(worktree) {
    const errors = [];
    // 1. ADR-0019: zero AiConfig/config imports or AiConfig identifiers in code tokens of all 3 siblings
    for (const rel of TOUCHED_FILES.slice(1)) {
        const res = spawnSync(process.execPath, ['--input-type=module', '-e', `
            import fs from 'node:fs';
            import {parse} from 'acorn';
            const src = fs.readFileSync(${JSON.stringify(rel)}, 'utf8');
            const tokens = [];
            const ast = parse(src, {ecmaVersion: 'latest', sourceType: 'module', onToken: tokens});
            for (const node of ast.body) {
                if ((node.type === 'ImportDeclaration' || (node.type === 'ExportNamedDeclaration' && node.source)) &&
                    /(?:^|\\/)config(?:\\.template)?\\.mjs$/.test(node.source.value)) {
                    console.error('config-import:' + node.source.value);
                    process.exit(2);
                }
            }
            if (tokens.some(t => t.type?.label === 'name' && t.value === 'AiConfig')) {
                console.error('aiconfig-identifier');
                process.exit(3);
            }
            if (/\\bstreamable_http\\b/.test(src)) {
                console.error('streamable_http');
                process.exit(4);
            }
        `], {cwd: worktree, encoding: 'utf8'});
        if (res.status !== 0) {
            errors.push(`Static contract violation in ${rel}: ${res.stderr.trim()}`);
        }
    }
    // 2. Import-order independence (all 4 orderings must load cleanly in fresh Node)
    for (const entry of [
        'ai/services/fleet/deriveHarnessLaunchSpec.mjs',
        'ai/services/fleet/managedAgentWorkspacePlan.mjs',
        'ai/services/fleet/seatRuntimeRecord.mjs',
        'ai/services/fleet/runtimeGenerationRecovery.mjs'
    ]) {
        const res = spawnSync(process.execPath, ['--input-type=module', '-e', `import './${entry}';`], {
            cwd: worktree, encoding: 'utf8'
        });
        if (res.status !== 0) errors.push(`import-order failure for ${entry}: ${res.stderr.trim()}`);
    }
    return errors;
}

const PLANTED_MUTANTS = [
    {
        id  : 'M1-seatRuntimeRecord-hasSeatProfile-boundary',
        file: 'ai/services/fleet/seatRuntimeRecord.mjs',
        from: "if (command[at - 1] === ' ' && (end === command.length || command[end] === ' ')) return true;",
        to  : "if (command[at - 1] === ' ') return true;"
    },
    {
        id  : 'M2-seatRuntimeRecord-adoptLeasedSeat-gone',
        file: 'ai/services/fleet/seatRuntimeRecord.mjs',
        from: "if (seat === 'gone') {",
        to  : "if (seat === 'never-gone') {"
    },
    {
        id  : 'M3-deriveHarnessLaunchSpec-opencode-versionProbe',
        file: 'ai/services/fleet/deriveHarnessLaunchSpec.mjs',
        from: 'versionProbeArgs: isDesktop ? null : [...contract.versionProbeArgs]',
        to  : 'versionProbeArgs: !isDesktop ? null : []'
    },
    {
        id  : 'M4-deriveHarnessLaunchSpec-gitlabProjectOf-null',
        file: 'ai/services/fleet/deriveHarnessLaunchSpec.mjs',
        from: 'return isOnInstance(repo.cloneUrl, new URL(agent.forgeHost)) ? repo.repoSlug : null',
        to  : 'return null'
    },
    {
        id  : 'M5-deriveHarnessLaunchSpec-proto-rejection',
        file: 'ai/services/fleet/deriveHarnessLaunchSpec.mjs',
        from: 'PROTO_ENV_KEYS.includes(key)',
        to  : 'false'
    },
    {
        id  : 'M6-runtimeGenerationRecovery-abortPendingStarts-count',
        file: 'ai/services/fleet/runtimeGenerationRecovery.mjs',
        from: 'count++',
        to  : '/* mutated: dropped count++ */'
    },
    {
        id  : 'M7-runtimeGenerationRecovery-finishAntigravity-markProven',
        file: 'ai/services/fleet/runtimeGenerationRecovery.mjs',
        from: 'await lifecycle.markHarnessGenerationProven(opts.remoteMcpCapability?.harnessGeneration);',
        to  : '/* mutated: skipped markHarnessGenerationProven */'
    },
    {
        id  : 'M8-FleetLifecycleService-receiver-dispatch-resolveLaunch',
        file: 'ai/services/fleet/FleetLifecycleService.mjs',
        from: 'this.resolveLaunch(agent, {...launchOptions, cwd, serverPassword})',
        to  : 'resolveAgentLaunchSpec(this, agent, {...launchOptions, cwd, serverPassword})'
    },
    {
        id  : 'M9-FleetLifecycleService-SEAT_LEASE_FILE-reexport',
        file: 'ai/services/fleet/FleetLifecycleService.mjs',
        from: 'export {SEAT_LEASE_FILE};',
        to  : 'const SEAT_LEASE_FILE_MUT = ".mutated-lease.json"; export {SEAT_LEASE_FILE_MUT as SEAT_LEASE_FILE};'
    }
];

function main() {
    const {worktree, baseRef} = parseArgs(process.argv.slice(2));
    const scratchRoot         = fs.mkdtempSync(path.join(os.tmpdir(), 'fleetLifecycle-2795-witness-'));

    try {
        const baseDir = materializeTree(worktree, baseRef, 'base', scratchRoot);
        const baseRes = runProbe(baseDir, 'base');
        if (!baseRes.ok) throw new Error(`Base probe failed: ${JSON.stringify(baseRes)}`);

        const candRes = runProbe(worktree, 'candidate');
        if (!candRes.ok) throw new Error(`Candidate probe failed: ${JSON.stringify(candRes)}`);

        const diffs       = diffResults(baseRes.data, candRes.data);
        const siblingErrs = assertSiblingChecks(candRes.data.siblingChecks);
        const staticErrs  = checkStaticContracts(worktree);

        console.log(`Differential base (${baseRef}) vs candidate: ${diffs.length} unexpected diff(s).`);
        if (diffs.length) console.error(JSON.stringify(diffs, null, 2));
        console.log(`Candidate sibling contract checks: ${siblingErrs.length} error(s).`);
        if (siblingErrs.length) console.error(siblingErrs);
        console.log(`Static ADR-0019 + import-order checks: ${staticErrs.length} error(s).`);
        if (staticErrs.length) console.error(staticErrs);

        // Positive control on an unmutated clone so a broken clone setup can never fake convictions.
        const controlDir = materializeTree(worktree, baseRef, 'mutant', scratchRoot);
        const controlRes = runProbe(controlDir, 'mutant');
        if (!controlRes.ok || diffResults(baseRes.data, controlRes.data).length > 0 || assertSiblingChecks(controlRes.data.siblingChecks).length > 0) {
            throw new Error(`Unmutated mutant-clone control failed: ${JSON.stringify(controlRes)}`);
        }
        console.log('Unmutated mutant-clone control: PASS (0 diffs, 0 sibling errors).');

        let convicted = 0;
        for (const mutant of PLANTED_MUTANTS) {
            const mutDir  = materializeTree(worktree, baseRef, 'mutant', scratchRoot);
            const target  = path.join(mutDir, mutant.file);
            const origSrc = fs.readFileSync(target, 'utf8');
            if (!origSrc.includes(mutant.from)) {
                throw new Error(`Mutant ${mutant.id} anchor not found in ${mutant.file}`);
            }
            fs.writeFileSync(target, origSrc.replace(mutant.from, mutant.to), 'utf8');

            const mutRes  = runProbe(mutDir, 'mutant');
            const mDiffs  = mutRes.ok ? diffResults(baseRes.data, mutRes.data) : [];
            const mSibErr = mutRes.ok ? assertSiblingChecks(mutRes.data.siblingChecks) : [];
            // Require clean probe execution + genuine behavioral/contract divergence.
            const killed  = mutRes.ok && (mDiffs.length > 0 || mSibErr.length > 0);
            if (killed) convicted++;
            const diffKeys = mDiffs.map(d => d.key).join(',') || 'none';
            console.log(`  [${killed ? 'CONVICTED' : 'SURVIVED '}] ${mutant.id} (ok=${mutRes.ok}, diffs=${mDiffs.length}[${diffKeys}], siblingErrs=${mSibErr.length})`);
        }

        console.log(`Planted mutants convicted: ${convicted}/${PLANTED_MUTANTS.length}`);
        if (diffs.length || siblingErrs.length || staticErrs.length || convicted !== PLANTED_MUTANTS.length) {
            process.exit(1);
        }
    } finally {
        fs.rmSync(scratchRoot, {recursive: true, force: true});
    }
}

main();
```
</details>

- 2026-12-26T22:38:46Z @neo-gemini-maryam cross-referenced by PR #2807
- 2026-12-26T22:50:30Z @neo-gemini-maryam referenced in commit `321910f` - "chore(fleet): shrink FleetLifecycleService.mjs below Yellow band via existing siblings (#2795)"
- 2026-12-26T22:50:30Z @neo-gemini-maryam referenced in commit `c745fc9` - "chore(fleet): move gitlabProjectOf out of pure deriveHarnessLaunchSpec (#2795)"
- 2026-12-26T23:21:56Z @neo-gemini-maryam referenced in commit `80d92c7` - "fix(fleet): remove launch-spec cycle and restore lifecycle/binding ownership (#2795)"
- 2026-12-27T00:00:49Z @neo-gemini-julia referenced in commit `bf5aa1e` - "chore(fleet): shrink FleetLifecycleService.mjs below Yellow band via existing siblings (#2795) (#2807)

* chore(fleet): shrink FleetLifecycleService.mjs below Yellow band via existing siblings (#2795)

* chore(fleet): move gitlabProjectOf out of pure deriveHarnessLaunchSpec (#2795)

* fix(fleet): remove launch-spec cycle and restore lifecycle/binding ownership (#2795)"
- 2026-12-27T00:00:49Z @neo-gemini-julia closed this issue

