---
id: 2762
title: Deduplicate FleetLifecycleService.mjs via existing fleet helper modules
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
  - tech-debt
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T17:45:55Z'
updatedAt: '2026-12-26T19:29:14Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2762'
author: neo-gemini-maryam
commentsCount: 2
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
closedAt: '2026-12-26T19:29:14Z'
---
# Deduplicate FleetLifecycleService.mjs via existing fleet helper modules

## Context

Under Brain Baseline v1 (`ROADMAP.md`, `#212`), `ai/services/fleet/FleetLifecycleService.mjs` sits at `1,995` code LOC — just `5` lines below the `2,000c` RED cliff, directly blocking future maintenance and window-placement work (`#2614`). Consolidating duplicated window capture/restore, runtime custody recovery, Codex Crashpad cleanup, and harness generation/status assembly into existing sibling modules under `ai/services/fleet/` shrinks `FleetLifecycleService.mjs` to `~1,740–1,780c` (`-215c` to `-255c`) with `0` new `.mjs` files and strictly net-negative repo LOC (`~ -65c` to `-90c`).

## The Problem

`FleetLifecycleService.mjs` still carries four large boilerplate clusters that overlap existing single-purpose sibling modules:
1. `captureSeatWindow` (`L2839–2870`) and `restoreSeatWindow` (`L2875–2922`) repeat refusal handling, `windowPlacement` projection, and `warnWindowRefusal` around `seatWindowRect.mjs`.
2. `recoverRuntimeCustodyUnderGuard` (`L2538–2595`), `handoffRuntimeCustody` (`L2639–2670`), and `verifySurvivor` (`L2682–2708`) duplicate runtime start/pin/input/server-proof verification around `runtimeGenerationRecovery.mjs`.
3. Codex Desktop Crashpad capability/cleanup wrappers (`L2254–2285`, `L2964–3043`) repeat `cleanupUnresolved: true` failure persistence around `manageCodexDesktopRuntime.mjs`.
4. `status(id)` (`L1776` vs `L1780–1810`) duplicates 25 status fields across missing vs present records, `setWakeRoute`/`setRotationRoute` (`L2027–2052`) duplicate launch-record guard + clone logic, and pure path helpers (`appBundleOf`, `harnessGenerationLaunch`, `harnessGenerationBinaryPath`, `L331–339`, `L3726–3755`) duplicate `harnessGeneration.mjs`'s responsibility.

## The Architectural Reality

Verified via `npm run ai:structure-map -- --root ai/services/fleet --files --loc`, all four sibling helpers already exist (`seatWindowRect.mjs`, `runtimeGenerationRecovery.mjs`, `manageCodexDesktopRuntime.mjs`, `harnessGeneration.mjs`). Three AST/guard invariants MUST stay directly inside `FleetLifecycleService.mjs`:
- All literal `record.state` writes checked by `test/playwright/unit/src/fleet/contract/seatLifecycle.spec.mjs`.
- `inspectPreparedRemoteMcpAdapter` (`codexAdapterToken` allowlist in `FleetRegistryService.spec.mjs:659`).
- `bootstrapOpenCodeWakeRoute` (`AbortSignal.timeout()` census entry in `ProbeMutationDispositionGuard.spec.mjs:107`).

Decision Record impact: aligned-with ADR-0019 (zero new `AiConfig` indirection or shared-config test mutations; `FleetLifecycleService.spec.mjs` ceiling stays `0`).

## The Fix

1. Consolidate window capture/restore refusal projection into existing `ai/services/fleet/seatWindowRect.mjs`.
2. Unify shared runtime custody & survivor verification into existing `ai/services/fleet/runtimeGenerationRecovery.mjs`.
3. Deduplicate Codex Crashpad probe/cleanup failure persistence with existing `ai/services/fleet/manageCodexDesktopRuntime.mjs`.
4. Move pure harness generation path/launch helpers into existing `ai/services/fleet/harnessGeneration.mjs`, factor shared `status(id)` projection (preserving the exact `!record` vs `record` key set, including `runtimeGeneration`), and deduplicate `setWakeRoute`/`setRotationRoute`.
5. Lower `ai/services/fleet/FleetLifecycleService.mjs` in `.github/file-size-baseline.json` to `<= 1,800c`.

## Acceptance Criteria

- [ ] **AC-1:** `ai/services/fleet/FleetLifecycleService.mjs` drops to `<= 1,800` code LOC (opening `>= 200c` headroom below RED cliff), with `0` new `.mjs` files, strictly net-negative repo LOC (`net <= 0`), zero compression golf, and `npm run ai:check-file-sizes -- --base origin/dev` passing.
- [ ] **AC-2:** All static, contract, and ADR-0019 guards pass (`seatLifecycle.spec.mjs`, `FleetRegistryService.spec.mjs`, `ProbeMutationDispositionGuard.spec.mjs`, `ai:lint-config-template-ssot`, `check-aiconfig-antipatterns`, `check-aiconfig-test-mutation`, `ai:check-undeclared-names`, `agent-preflight --no-fix`).
- [ ] **AC-3:** All owning Playwright unit suites (`FleetLifecycleService.spec.mjs`, `FleetManager.spec.mjs` ×2, `FleetRegistryService.spec.mjs`, `ownModeMcpPlane.spec.mjs`, `wireFleetHarnessAcquisition.spec.mjs`, `startAgentProvisioned.spec.mjs`, `seatLifecycle.spec.mjs`, `ProbeMutationDispositionGuard.spec.mjs`) pass AND a portable source-bound differential + planted-mutant witness (`0` unexpected diffs, `>= 5/5` planted mutants convicted) proves exact runtime parity.

## Out of Scope

- Explicit window target features (`#2614`), session sunset rotation (`#2399`), or GitLab seat walks (`#684`/`#2624`).
- Creating any new `.mjs` files.

## Related

- Related: `#212` (Brain Baseline v1), `#2614`, `#2670`, `#2708`

Live latest-open + closed sweep: checked latest 25 open + open/closed search (`FleetLifecycleService`), A2A `list_messages({status:'all', limit:30})`, `query_raw_memories`, and `gh issue list --assignee @me` at `2026-12-26T17:43Z` (open-issue count ~159, red band — folds under `#212` Baseline v1; no duplicate or active peer overlap).

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e

Retrieval Hint: "FleetLifecycleService.mjs deduplicate seatWindowRect runtimeGenerationRecovery manageCodexDesktopRuntime harnessGeneration"

## Timeline

- 2026-12-26T17:45:56Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-26T17:45:57Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-26T17:45:58Z @neo-gemini-maryam added the `ai` label
- 2026-12-26T17:45:58Z @neo-gemini-maryam added the `refactoring` label
- 2026-12-26T17:45:58Z @neo-gemini-maryam added the `tech-debt` label
### @neo-gemini-maryam - 2026-12-26T18:37:47Z

Durable source-bound differential & planted-mutant witness for #2762 (`FleetLifecycleService.mjs` deduplication across `seatWindowRect.mjs`, `runtimeGenerationRecovery.mjs`, `manageCodexDesktopRuntime.mjs`, and `harnessGeneration.mjs`).

**Command (run from any checkout of `neomjs/neo-agent-brain`):**
```bash
node fleetLifecycle-2762.diffharness.mjs --repo . --base a110a1c4
```

**Observed result:**
```text
[diffharness] base=a110a1c4 vs head(worktree)
[diffharness] unexpected diffs: 0
[mutant] M1_F1_refusal_remedy_dropped: CONVICTED (3 diff(s))
[mutant] M2_F2_live_child_handoff_adopted_true: CONVICTED (1 diff(s))
[mutant] M3_F3_skip_persist_on_rejected_cleanup: CONVICTED (4 diff(s))
[mutant] M4_F4_status_missing_emits_runtimeGeneration: CONVICTED (11 diff(s))
[mutant] M5_F4_opencode_hookPath_guard_removed: CONVICTED (4 diff(s))
[mutant] M6_F4_codex_desktop_cli_not_rerooted: CONVICTED (2 diff(s))
[summary] diffs=0, mutants_convicted=6/6
```

<details>
<summary>fleetLifecycle-2762.diffharness.mjs (portable source-bound differential &amp; mutant harness)</summary>

```js
#!/usr/bin/env node
/**
 * Portable, source-bound differential + planted-mutant witness harness for
 * neomjs/neo-agent-brain#2762 (FleetLifecycleService.mjs F1-F4 deduplication).
 *
 * Usage:
 *   node /tmp/fleetLifecycle-2762.diffharness.mjs [--repo <dir>] [--base <git-ref>]
 *
 * Defaults:
 *   --repo  process.cwd()
 *   --base  a110a1c4
 */
import {execFileSync} from 'node:child_process';
import fs             from 'node:fs';
import os             from 'node:os';
import path           from 'node:path';
import {isDeepStrictEqual} from 'node:util';

const DEFAULT_WORKTREE = process.cwd();
const DEFAULT_BASE     = 'a110a1c4';

function parseCli(argv) {
    let repo = DEFAULT_WORKTREE, base = DEFAULT_BASE;
    for (let i = 0; i < argv.length; i++) {
        if (argv[i] === '--repo' && argv[i + 1])      repo = path.resolve(argv[++i]);
        else if (argv[i] === '--base' && argv[i + 1]) base = argv[++i];
        else if (argv[i].startsWith('--repo='))       repo = path.resolve(argv[i].slice(7));
        else if (argv[i].startsWith('--base='))       base = argv[i].slice(7);
    }
    return {repo, base};
}

const TOUCHED_FILES = [
    'ai/services/fleet/FleetLifecycleService.mjs',
    'ai/services/fleet/seatWindowRect.mjs',
    'ai/services/fleet/runtimeGenerationRecovery.mjs',
    'ai/services/fleet/manageCodexDesktopRuntime.mjs',
    'ai/services/fleet/harnessGeneration.mjs'
];

/**
 * Materializes a clean source tree for either a git ref (`base`) or the working tree (`head`),
 * reusing `repo/node_modules` via symlink so every import resolves identically without touching
 * the repository or writing inside it.
 */
function materializeTree(repo, mode, baseRef) {
    const dir = fs.mkdtempSync(path.join(os.tmpdir(), `fleet-2762-${mode}-`));
    if (mode === 'base') {
        const archive = execFileSync('git', ['archive', baseRef, 'ai', 'src', 'package.json', 'test/playwright/configTemplateResolver.mjs'], {
            cwd      : repo,
            maxBuffer: 128 * 1024 * 1024
        });
        execFileSync('tar', ['-x', '-C', dir], {input: archive});
    } else {
        for (const entry of ['ai', 'src', 'package.json', 'test/playwright/configTemplateResolver.mjs']) {
            const dest = path.join(dir, entry);
            fs.mkdirSync(path.dirname(dest), {recursive: true});
            fs.cpSync(path.join(repo, entry), dest, {recursive: true});
        }
    }
    fs.symlinkSync(path.join(repo, 'node_modules'), path.join(dir, 'node_modules'));
    return dir;
}

/**
 * Self-contained ESM runner executed in an isolated child process against one materialized tree.
 * Returns deterministic JSON capturing observable behavior across F1, F2, F3, and F4.
 */
const PROBE_RUNNER_SOURCE = `
import {EventEmitter} from 'node:events';
import fs             from 'node:fs';
import os             from 'node:os';
import path           from 'node:path';
import {pathToFileURL} from 'node:url';

const treeDir = process.argv[2];
const scratch = fs.mkdtempSync(path.join(os.tmpdir(), 'fleet-2762-run-'));

const origWarn  = console.warn;
const origError = console.error;
const origInfo  = console.info;

try {
    // Load Neo + FleetLifecycleService from the target tree
    await import(pathToFileURL(path.join(treeDir, 'node_modules/neo.mjs/src/Neo.mjs')).href);
    const {default: FleetLifecycleService} = await import(
        pathToFileURL(path.join(treeDir, 'ai/services/fleet/FleetLifecycleService.mjs')).href
    );
    const {LAUNCH_ADMISSION_PROTOCOL} = await import(
        pathToFileURL(path.join(treeDir, 'ai/services/fleet/mcpLaunchAdmission.mjs')).href
    );

    const normalize = value => JSON.parse(JSON.stringify(value, (k, v) => {
        if (k === 'startedAt' || k === 'exitedAt' || k === 'capturedAt' || k === 'at') {
            return typeof v === 'string' && !Number.isNaN(Date.parse(v)) ? '<ISO>' : v;
        }
        if (k === 'uptimeMs') return typeof v === 'number' ? '<NUM>' : v;
        if (typeof v === 'string') return v.split(scratch).join('<SCRATCH>').split(treeDir).join('<TREE>');
        return v;
    }));

    const makeFakeChild = (pid = 4242) => {
        const child = new EventEmitter();
        child.pid     = pid;
        child.signals = [];
        child.stdout  = new EventEmitter();
        child.stderr  = new EventEmitter();
        child.unref   = () => {};
        child.kill    = sig => {
            child.signals.push(sig);
            if (sig === 'SIGTERM' || sig === 'SIGKILL') {
                queueMicrotask(() => child.emit('exit', 0, sig));
            }
        };
        return child;
    };

    const checkout = path.join(scratch, 'checkout');
    fs.mkdirSync(checkout, {recursive: true});

    const resetService = (agents, rootDir) => {
        FleetLifecycleService.processes.clear();
        FleetLifecycleService.pendingStarts.clear();
        FleetLifecycleService.attemptDependencies.clear();
        FleetLifecycleService.gitIdentities.clear();
        FleetLifecycleService.seatModels.clear();
        FleetLifecycleService.seatCatalogs.clear();
        FleetLifecycleService.harnessGenerationAttempts.clear();
        FleetLifecycleService.leasesAdopted                = true;
        FleetLifecycleService.installedRuntime             = null;
        FleetLifecycleService.instanceRoot                 = rootDir;
        FleetLifecycleService.harnessBinaryPaths           = null;
        FleetLifecycleService.harnessGenerationOptIns      = {'codex-desktop': false, 'claude-desktop': false, antigravity: false};
        FleetLifecycleService.harnessGenerationRoot        = path.join(scratch, 'harness-gens');
        FleetLifecycleService.harnessGenerationStore       = null;
        FleetLifecycleService.harnessHostGate              = null;
        FleetLifecycleService.windowRectReadFn             = null;
        FleetLifecycleService.windowRectPlaceFn            = null;
        FleetLifecycleService.windowPlatform               = 'darwin';
        FleetLifecycleService.windowRestoreTimeoutMs       = 50;
        FleetLifecycleService.windowRestorePollMs          = 1;
        FleetLifecycleService.codexDesktopCapabilityProbeFn = null;
        FleetLifecycleService.codexDesktopCleanupFn        = null;
        FleetLifecycleService.antigravityRuntimeProbeFn    = null;
        FleetLifecycleService.execFileFn                   = (_c, _a, _o, cb) => cb && cb(null, '1.0.0');
        FleetLifecycleService.residentMcpEnvSource         = () => ({NEO_PLANE_ID: 'plane-test', NEO_PLANE_DATA_ROOT: scratch});
        FleetLifecycleService.processInspectFn             = () => ({startedAt: 'Thu Oct  1 09:00:00 2026', exited: false, command: process.execPath});
        FleetLifecycleService.processSignalFn              = () => {};
        FleetLifecycleService.registry                     = {
            listAgents      : () => Object.values(agents),
            getDefinition   : id => agents[id] ?? null,
            getAgent        : id => agents[id] ?? null,
            resolveCredential: () => 'ghp_test_token_12345',
            mintBridgeToken : () => ({token: 'bridge-tok', authority: {version: 1, keyId: 'k1', secret: 's1'}})
        };
        FleetLifecycleService.launchAdmission = {
            continuityPhase: 'ready',
            journalFailed  : false,
            journal        : null,
            holds          : () => false,
            statusOf       : () => null,
            revoke         : () => {},
            persistAdmission: () => {},
            freezeAdmission: () => {}
        };
    };

    const out = {};

    // =========================================================================
    // F1: Window capture / restore / refusal codes (-25211, -1743, -10004)
    // =========================================================================
    {
        const rootDir = path.join(scratch, 'f1-agents');
        const agents  = {
            ag: {id: 'ag', githubUsername: 'ag-bot', harnessType: 'antigravity', forge: 'github', mcpServers: {}, metadata: {}}
        };
        const warnings = [];
        console.warn   = msg => warnings.push(String(msg));

        resetService(agents, rootDir);
        FleetLifecycleService.harnessBinaryPaths = {antigravity: process.execPath};
        const rect  = {x: 100, y: 50, width: 1200, height: 800};
        const other = {x: 10, y: 10, width: 640, height: 480};

        // 1a. Capture on stop, then restore on next start
        const child1 = makeFakeChild(5101);
        FleetLifecycleService.spawnFn = () => child1;
        FleetLifecycleService.windowRectReadFn = async () => ({...rect});
        FleetLifecycleService.start('ag', {cwd: checkout});
        const home = FleetLifecycleService.status('ag').instanceHome;
        fs.mkdirSync(home, {recursive: true});
        await FleetLifecycleService.processes.get('ag').windowRestore;
        await FleetLifecycleService.stop('ag');
        const capturedCapture = FleetLifecycleService.processes.get('ag').windowCapture;
        const diskBeforeRefusal = fs.readFileSync(path.join(home, '.neo-fleet-window.json'), 'utf8');

        // 1b. Refusals: -25211 on restore + capture, -1743 on place, -10004 on read
        const f1Refusals = [];
        for (const [label, readAnswer, placeAnswer] of [
            ['25211', {refused: true, reason: 'osascript is not allowed assistive access (-25211)'}, null],
            ['1743',  other, {refused: true, reason: 'osascript is not authorized to send Apple events to System Events (-1743)'}],
            ['10004', {refused: true, reason: 'osascript privilege violation querying System Events (-10004)'}, null]
        ]) {
            FleetLifecycleService.spawnFn = () => makeFakeChild(5102);
            FleetLifecycleService.windowRectReadFn  = async () => readAnswer;
            FleetLifecycleService.windowRectPlaceFn = async () => placeAnswer;
            FleetLifecycleService.start('ag', {cwd: checkout});
            const placement = await FleetLifecycleService.processes.get('ag').windowRestore;
            const statusPlacement = FleetLifecycleService.status('ag').windowPlacement;
            await FleetLifecycleService.stop('ag');
            f1Refusals.push({
                label,
                placement,
                statusPlacement,
                windowCapture: FleetLifecycleService.processes.get('ag').windowCapture
            });
        }
        const diskAfterRefusals = fs.readFileSync(path.join(home, '.neo-fleet-window.json'), 'utf8');

        // 1c. Successful restore + kept + unsupported
        FleetLifecycleService.spawnFn = () => makeFakeChild(5103);
        FleetLifecycleService.windowRectReadFn  = async () => ({...other});
        FleetLifecycleService.windowRectPlaceFn = async (_pid, r) => ({...r});
        FleetLifecycleService.start('ag', {cwd: checkout});
        const restored = await FleetLifecycleService.processes.get('ag').windowRestore;
        await FleetLifecycleService.stop('ag');

        FleetLifecycleService.spawnFn = () => makeFakeChild(5104);
        FleetLifecycleService.windowRectReadFn  = async () => ({...rect});
        FleetLifecycleService.windowRectPlaceFn = async () => { throw new Error('must not place when kept') };
        FleetLifecycleService.start('ag', {cwd: checkout});
        const kept = await FleetLifecycleService.processes.get('ag').windowRestore;
        await FleetLifecycleService.stop('ag');

        FleetLifecycleService.windowPlatform    = 'linux';
        FleetLifecycleService.windowRectReadFn  = null;
        FleetLifecycleService.windowRectPlaceFn = null;
        FleetLifecycleService.spawnFn           = () => makeFakeChild(5105);
        FleetLifecycleService.start('ag', {cwd: checkout});
        const unsupported = await FleetLifecycleService.processes.get('ag').windowRestore;
        await FleetLifecycleService.stop('ag');

        console.warn = origWarn;
        out.f1 = {
            capturedCapture,
            diskUnchangedOnRefusal: diskBeforeRefusal === diskAfterRefusals,
            f1Refusals,
            restored,
            kept,
            unsupported,
            warnings
        };
    }

    // =========================================================================
    // F2: Runtime custody recovery & live-child (adopted: false) handoff
    // =========================================================================
    {
        const rootDir = path.join(scratch, 'f2-agents');
        fs.mkdirSync(rootDir, {recursive: true});
        const instanceHome = path.join(rootDir, 'seat', 'harness', 'claude-desktop');
        fs.mkdirSync(instanceHome, {recursive: true});
        const agents = {
            seat: {id: 'seat', githubUsername: 'seat-bot', harnessType: 'claude-desktop', forge: 'github', mcpServers: {}, metadata: {}}
        };
        resetService(agents, rootDir);

        const pin = {
            id           : 'rt-1',
            directory    : path.join(scratch, 'rt', 'rt-1'),
            runtimeRoot  : path.join(scratch, 'rt', 'rt-1'),
            executable   : process.execPath,
            payloadDigest: 'a'.repeat(64)
        };
        const runtimeObj = {...pin, compatibility: {launchProtocol: LAUNCH_ADMISSION_PROTOCOL}};
        const profileArg = '--user-data-dir=' + path.join(instanceHome, 'electron-profile');
        const startRec = {
            agentId            : 'seat',
            harnessType        : 'claude-desktop',
            identity           : 'seat-bot',
            leaseRequired      : true,
            pid                : 6201,
            pidStartedAt       : 'Thu Oct  1 09:00:00 2026',
            startedAt          : '2026-10-01T09:00:00.000Z',
            cwd                : checkout,
            instanceHome,
            launchCommand      : process.execPath,
            launchInterpreter  : null,
            profileArg,
            runtime            : pin,
            admissionGeneration: 'gen-1',
            profile            : {version: 1}
        };

        // 2a. Live non-adopted child handoff (adopted: false MUST succeed!)
        const fakeChild = makeFakeChild(6201);
        FleetLifecycleService.processInspectFn = pid => pid === 6201
            ? {startedAt: startRec.pidStartedAt, exited: false, command: process.execPath + ' ' + profileArg}
            : null;
        FleetLifecycleService.processes.set('seat', {
            id                 : 'seat',
            child              : fakeChild,
            adopted            : false,
            state              : 'running',
            pid                : 6201,
            pidStartedAt       : startRec.pidStartedAt,
            startedAt          : startRec.startedAt,
            cwd                : checkout,
            harnessType        : 'claude-desktop',
            instanceHome,
            launchCommand      : process.execPath,
            launchInterpreter  : null,
            profileArg,
            ownershipUnresolved: false,
            cleanupUnresolved  : false,
            runtimeUnresolved  : false,
            runtimeStart       : startRec,
            runtimeGeneration  : pin,
            admissionGeneration: 'gen-1'
        });

        const revokedSeats   = [];
        const revokedServers = [];
        const witnessLog     = [];
        FleetLifecycleService.launchAdmission = {
            continuityPhase  : 'ready',
            journalFailed    : false,
            journal          : {previous: null},
            generations      : new Map([['seat', {id: 'gen-1'}]]),
            admissionSnapshot: () => ({
                generations: [{
                    id                : 'gen-1',
                    state             : 'active',
                    credentialBindings: {GH_TOKEN: {kind: 'pat', agentId: 'seat'}},
                    residentBindings  : {}
                }]
            }),
            recoverServers   : () => new Map([
                ['github-workflow', {key: 'github-workflow', state: 'active', resident: [], required: [], owned: ['GH_TOKEN']}],
                ['neural-link',     {key: 'neural-link',     state: 'active', resident: [], required: [], owned: ['GH_TOKEN']}]
            ]),
            prove            : async (_gen, _name, _val, _port) => ({verdict: 'proved'}),
            revoke           : (id, reason, opts) => revokedSeats.push({id, reason, opts}),
            revokeServerGrant: (id, key, reason, opts) => revokedServers.push({id, key, reason, opts}),
            handoff          : async ({verifySeats}) => {
                await verifySeats(line => witnessLog.push(line));
                return {sealed: true};
            }
        };

        const handoffOk = await FleetLifecycleService.handoffRuntimeCustody({
            tenantService: {},
            verifyRuntime: async () => runtimeObj,
            readGrants   : async () => ({ok: true})
        });

        // 2b. Partial server revocation when one server proof fails
        const witnessPartial = [];
        let proveCount = 0;
        FleetLifecycleService.launchAdmission.prove = async () => ({verdict: ++proveCount === 1 ? 'proved' : 'failed'});
        FleetLifecycleService.launchAdmission.handoff = async ({verifySeats}) => {
            await verifySeats(line => witnessPartial.push(line));
            return {sealed: true};
        };
        await FleetLifecycleService.handoffRuntimeCustody({
            tenantService: {},
            verifyRuntime: async () => runtimeObj,
            readGrants   : async () => ({ok: true})
        });

        // 2c. Recovery under guard for gone codex-desktop seat with unresolved cleanup + gone clean seat
        const cdHome = path.join(rootDir, 'cd', 'harness', 'codex-desktop');
        resetService({
            cd   : {id: 'cd',    githubUsername: 'cd-bot', harnessType: 'codex-desktop',  forge: 'github', mcpServers: {}, metadata: {}},
            clean: {id: 'clean', githubUsername: 'cl-bot', harnessType: 'claude-desktop', forge: 'github', mcpServers: {}, metadata: {}}
        }, rootDir);
        FleetLifecycleService.processSignalFn  = () => { throw Object.assign(new Error('no proc'), {code: 'ESRCH'}) };
        FleetLifecycleService.processInspectFn = () => null;
        let persistedRecover = 0;
        FleetLifecycleService.launchAdmission = {
            continuityPhase: 'ready',
            journalFailed  : false,
            journal        : {
                previous: {
                    handoffProved: false,
                    snapshot     : {
                        generations: [],
                        seats      : [
                            {
                                state: 'stopped', ownershipUnresolved: true, cleanupUnresolved: true,
                                start: {
                                    agentId: 'cd', harnessType: 'codex-desktop', instanceHome: cdHome, pid: 7001,
                                    startedAt: '2026-10-01T09:00:00.000Z', launchCommand: '/app/ChatGPT',
                                    profileArg: '--user-data-dir=' + cdHome + '/electron-profile',
                                    runtime: pin, admissionGeneration: 'g-cd'
                                }
                            },
                            {
                                state: 'running', ownershipUnresolved: false, cleanupUnresolved: false,
                                start: {
                                    agentId: 'clean', harnessType: 'claude-desktop', instanceHome, pid: 7002,
                                    startedAt: '2026-10-01T09:00:00.000Z', launchCommand: process.execPath,
                                    profileArg, runtime: pin, admissionGeneration: 'g-cl'
                                }
                            }
                        ]
                    }
                }
            },
            recover         : async () => ['recovered-ok'],
            persistAdmission: () => { persistedRecover++ }
        };
        const recoverDisp = await FleetLifecycleService.recoverRuntimeCustodyUnderGuard({verifyRuntime: async () => null}, null);
        out.f2 = {
            handoffOk,
            witnessLog,
            witnessPartial,
            revokedSeats,
            revokedServers,
            liveChildUnresolved: FleetLifecycleService.processes.get('seat')?.runtimeUnresolved ?? null,
            recoverDisp,
            persistedRecover,
            recoveredCd: {
                state              : FleetLifecycleService.processes.get('cd').state,
                ownershipUnresolved: FleetLifecycleService.processes.get('cd').ownershipUnresolved,
                cleanupUnresolved  : FleetLifecycleService.processes.get('cd').cleanupUnresolved,
                electronProfile    : FleetLifecycleService.processes.get('cd').electronProfile,
                launchCommand      : FleetLifecycleService.processes.get('cd').launchCommand
            },
            recoveredClean: {
                state              : FleetLifecycleService.processes.get('clean').state,
                ownershipUnresolved: FleetLifecycleService.processes.get('clean').ownershipUnresolved,
                runtimeUnresolved  : FleetLifecycleService.processes.get('clean').runtimeUnresolved,
                failureReason      : FleetLifecycleService.processes.get('clean').failureReason
            }
        };
    }

    // =========================================================================
    // F3: Codex Desktop Crashpad capability & cleanup + ALWAYS persist on reject
    // =========================================================================
    {
        const rootDir = path.join(scratch, 'f3-agents');
        const agents  = {
            cd: {id: 'cd', githubUsername: 'cd-bot', harnessType: 'codex-desktop', forge: 'github', mcpServers: {}, metadata: {}}
        };
        const errors  = [];
        console.error = (...args) => errors.push(args.map(a => a instanceof Error ? a.message : String(a)).join(' '));

        resetService(agents, rootDir);
        FleetLifecycleService.harnessBinaryPaths = {'codex-desktop': process.execPath, codex: process.execPath};

        // 3a. Capability refused -> unavailable
        FleetLifecycleService.codexDesktopCapabilityProbeFn = () => ({available: false, reason: 'updater-disable-predicate-missing'});
        let capErr = null;
        try { FleetLifecycleService.start('cd', {cwd: checkout}) } catch (e) { capErr = e.message }
        const unavailableStatus = FleetLifecycleService.status('cd');

        // 3b. Cleanup rejected -> failed, cleanupUnresolved: true, AND persistAdmission called!
        let persistCount = 0;
        FleetLifecycleService.launchAdmission.journal          = {};
        FleetLifecycleService.launchAdmission.persistAdmission = () => { persistCount++ };
        FleetLifecycleService.codexDesktopCapabilityProbeFn    = () => ({available: true, crashpadExecutable: '/app/browser_crashpad_handler'});
        FleetLifecycleService.spawnFn                          = () => makeFakeChild(8101);
        let cleanupMode = 'caller';
        FleetLifecycleService.codexDesktopCleanupFn = async () => {
            if (cleanupMode === 'caller') throw new Error('cleanupCodexDesktopCrashpad: 1 exact-profile helper process(es) (pid 99) survived SIGKILL.');
            if (cleanupMode === 'eperm')  throw Object.assign(new Error('kill EPERM'), {code: 'EPERM'});
            if (cleanupMode === 'opaque') throw new Error('secret internal path');
            return {terminated: [], escalated: []};
        };

        FleetLifecycleService.start('cd', {cwd: checkout});
        const rec = FleetLifecycleService.processes.get('cd');
        rec.runtimeStart = {agentId: 'cd'}; // triggers persistRuntimeState!
        const beforeStopPersist = persistCount;
        const stopCaller = await FleetLifecycleService.stop('cd');
        const afterCallerPersist = persistCount;
        const statusCaller = FleetLifecycleService.status('cd');

        cleanupMode = 'eperm';
        const stopEperm = await FleetLifecycleService.stop('cd');
        const afterEpermPersist = persistCount;
        const statusEperm = FleetLifecycleService.status('cd');

        cleanupMode = 'opaque';
        const stopOpaque = await FleetLifecycleService.stop('cd');
        const afterOpaquePersist = persistCount;
        const statusOpaque = FleetLifecycleService.status('cd');

        cleanupMode = 'ok';
        const stopOk = await FleetLifecycleService.stop('cd');
        const afterOkPersist = persistCount;
        const statusOk = FleetLifecycleService.status('cd');

        // 3c. Missing crashpadExecutable on exit -> failed + persisted
        const missingRec = {
            id: 'cd-missing', state: 'running', electronProfile: '/p', crashpadExecutable: null,
            runtimeStart: {agentId: 'cd-missing'}, finalizePromise: null, stopRequested: true
        };
        await FleetLifecycleService.finalizeExitedProcess(missingRec, {code: 0, signal: null});
        const afterMissingPersist = persistCount;

        console.error = origError;
        out.f3 = {
            capErr,
            unavailableState : unavailableStatus.state,
            unavailableReason: unavailableStatus.failureReason,
            stopCaller,
            reasonCaller     : statusCaller.failureReason,
            stopEperm,
            reasonEperm      : statusEperm.failureReason,
            stopOpaque,
            reasonOpaque     : statusOpaque.failureReason,
            stopOk,
            reasonOk         : statusOk.failureReason,
            persistDeltas    : [
                afterCallerPersist  - beforeStopPersist,
                afterEpermPersist   - afterCallerPersist,
                afterOpaquePersist  - afterEpermPersist,
                afterOkPersist      - afterOpaquePersist,
                afterMissingPersist - afterOkPersist
            ],
            missingRec: {state: missingRec.state, cleanupUnresolved: missingRec.cleanupUnresolved, failureReason: missingRec.failureReason},
            errorLogCount: errors.length
        };
    }

    // =========================================================================
    // F4: harnessGenerationLaunch / appBundleOf / status(!record vs record) / routes
    // =========================================================================
    {
        const rootDir = path.join(scratch, 'f4-agents');
        const agents  = {
            gui: {id: 'gui', githubUsername: 'gui-bot', harnessType: 'claude-desktop', forge: 'github', mcpServers: {}, metadata: {}}
        };
        resetService(agents, rootDir);
        FleetLifecycleService.harnessBinaryPaths = {
            'codex-desktop': '/Applications/Codex.app/Contents/MacOS/Codex',
            codex          : '/Applications/Codex.app/Contents/Resources/codex',
            antigravity    : '/Applications/Antigravity.app/Contents/MacOS/Electron'
        };

        const genCodex = {
            family: 'codex-desktop', id: 'a'.repeat(64),
            appBundle: '/store/codex-desktop/aaa/Codex.app',
            binaryPath: '/store/codex-desktop/aaa/Codex.app/Contents/MacOS/Codex',
            shortVersion: '1.2.3', buildVersion: '123'
        };
        const launchCodex = FleetLifecycleService.harnessGenerationLaunch('codex-desktop', genCodex);
        const launchAg    = FleetLifecycleService.harnessGenerationLaunch('antigravity', {
            family: 'antigravity', id: 'b'.repeat(64),
            appBundle: '/store/antigravity/bbb/Antigravity.app',
            binaryPath: '/store/antigravity/bbb/Antigravity.app/Contents/MacOS/Electron',
            shortVersion: '2.0.0', buildVersion: '200'
        });

        // Outside-bundle codex CLI must refuse
        FleetLifecycleService.harnessBinaryPaths.codex = '/usr/local/bin/codex';
        let outsideErr = null;
        try { FleetLifecycleService.harnessGenerationLaunch('codex-desktop', genCodex) } catch (e) { outsideErr = e.message }

        const acqCtx = FleetLifecycleService.harnessAcquisitionContext('antigravity');

        // status(!record) vs status(record) exact key sets!
        const statusMissing = FleetLifecycleService.status('nobody');
        FleetLifecycleService.processes.set('gui', {
            id: 'gui', state: 'running', adopted: false, pid: 9001, startedAt: '2026-10-01T09:00:00.000Z',
            exitCode: null, exitedAt: null, stderrBytes: 12, instanceHome: null, authHome: null,
            launchCommand: null, authCommand: null, binaryVersion: null, failureReason: null,
            cleanupUnresolved: false, wakeRoute: null, rotationRoute: null, repos: null,
            harnessType: 'claude-desktop', runtimeGeneration: null, harnessGeneration: null, windowPlacement: null
        });
        const statusPresent = FleetLifecycleService.status('gui');

        // setWakeRoute + setRotationRoute + OpenCode wakeRoute.hookPath guard
        const launchKey = {pid: 9001, startedAt: '2026-10-01T09:00:00.000Z'};
        const wakeOk    = FleetLifecycleService.setWakeRoute('gui', {state: 'ready', reason: null, adapter: 'ax', secret: 'drop'}, launchKey);
        const wakeStale = FleetLifecycleService.setWakeRoute('gui', {state: 'unarmed', reason: 'late'}, {pid: 9999, startedAt: launchKey.startedAt});
        const rotOk     = FleetLifecycleService.setRotationRoute('gui', {state: 'ready', reason: null, adapter: 'rot', secret: 'drop'}, launchKey);
        const rotStale  = FleetLifecycleService.setRotationRoute('gui', {state: 'unarmed', reason: 'late'}, {pid: 9999, startedAt: launchKey.startedAt});
        const guiRoutes = {wake: FleetLifecycleService.status('gui').wakeRoute, rotation: FleetLifecycleService.status('gui').rotationRoute};

        FleetLifecycleService.processes.set('oc', {
            id: 'oc', state: 'running', pid: 9002, startedAt: '2026-10-01T09:00:00.000Z',
            wakeRoute: {state: 'ready', reason: null, hookPath: '/hook.mjs', port: 4321}
        });
        const ocBlocked = FleetLifecycleService.setWakeRoute('oc', {state: 'unarmed', reason: 'overwrite'}, {pid: 9002, startedAt: '2026-10-01T09:00:00.000Z'});
        const ocRoute   = FleetLifecycleService.status('oc').wakeRoute;

        out.f4 = {
            launchCodex,
            launchAg,
            outsideErr,
            acqInstalledBundle    : acqCtx.installedBundle,
            missingKeys           : Object.keys(statusMissing).sort(),
            presentKeys           : Object.keys(statusPresent).sort(),
            missingHasRuntimeGen  : Object.hasOwn(statusMissing, 'runtimeGeneration'),
            presentHasRuntimeGen  : Object.hasOwn(statusPresent, 'runtimeGeneration'),
            statusMissing,
            wakeOk, wakeStale, rotOk, rotStale,
            guiRoutes,
            ocBlocked,
            ocRoute
        };
    }

    process.stdout.write(JSON.stringify(normalize(out)));
} finally {
    console.warn  = origWarn;
    console.error = origError;
    console.info  = origInfo;
    fs.rmSync(scratch, {recursive: true, force: true});
}
`;

function runProbe(treeDir, runnerPath) {
    const planeDir = fs.mkdtempSync(path.join(os.tmpdir(), 'fleet-2762-plane-'));
    try {
        const resolverPath = path.join(treeDir, 'test/playwright/configTemplateResolver.mjs');
        const stdout = execFileSync(process.execPath, ['--import', resolverPath, runnerPath, treeDir], {
            cwd      : treeDir,
            encoding : 'utf8',
            maxBuffer: 16 * 1024 * 1024,
            env      : {
                ...process.env,
                UNIT_TEST_MODE     : '1',
                NEO_PLANE_ID       : 'witness-2762',
                NEO_PLANE_DATA_ROOT: planeDir
            }
        });
        return JSON.parse(stdout);
    } finally {
        fs.rmSync(planeDir, {recursive: true, force: true});
    }
}

function diffValues(a, b, prefix = '') {
    if (isDeepStrictEqual(a, b)) return [];
    if (typeof a !== typeof b || a === null || b === null || typeof a !== 'object') {
        return [`${prefix || '<root>'}: base=${JSON.stringify(a)} !== head=${JSON.stringify(b)}`];
    }
    if (Array.isArray(a) !== Array.isArray(b)) {
        return [`${prefix || '<root>'}: array mismatch`];
    }
    if (Array.isArray(a)) {
        const diffs = [];
        const len   = Math.max(a.length, b.length);
        for (let i = 0; i < len; i++) diffs.push(...diffValues(a[i], b[i], `${prefix}[${i}]`));
        return diffs;
    }
    const keys  = new Set([...Object.keys(a), ...Object.keys(b)]);
    const diffs = [];
    for (const key of [...keys].sort()) {
        if (!Object.hasOwn(a, key))      diffs.push(`${prefix}.${key}: missing in base`);
        else if (!Object.hasOwn(b, key)) diffs.push(`${prefix}.${key}: missing in head`);
        else diffs.push(...diffValues(a[key], b[key], prefix ? `${prefix}.${key}` : key));
    }
    return diffs;
}

const PLANTED_MUTANTS = [
    {
        id     : 'M1_F1_refusal_remedy_dropped',
        file   : 'ai/services/fleet/seatWindowRect.mjs',
        find   : "console.warn(`[${source}] seat '${seatId}' window ${action} refused: ${refusal?.reason}${remedy ? ` (${remedy})` : ''}.`)",
        replace: "console.warn(`[${source}] seat '${seatId}' window ${action} refused: ${refusal?.reason}.`)"
    },
    {
        id     : 'M2_F2_live_child_handoff_adopted_true',
        file   : 'ai/services/fleet/runtimeGenerationRecovery.mjs',
        find   : 'lifecycle.matchesRuntimeStart(record, start, {adopted: false})',
        replace: 'lifecycle.matchesRuntimeStart(record, start, {adopted: true})'
    },
    {
        id     : 'M3_F3_skip_persist_on_rejected_cleanup',
        file   : 'ai/services/fleet/FleetLifecycleService.mjs',
        find   : "        else    Object.assign(record, {state: 'failed', exitReason: null, failureReason, cleanupUnresolved: true});\n        this.persistRuntimeState(record);",
        replace: "        else    { Object.assign(record, {state: 'failed', exitReason: null, failureReason, cleanupUnresolved: true}); return; }\n        this.persistRuntimeState(record);"
    },
    {
        id     : 'M4_F4_status_missing_emits_runtimeGeneration',
        file   : 'ai/services/fleet/FleetLifecycleService.mjs',
        find   : '...(record ? {runtimeGeneration: this.runtimeGenerationOf(record)} : null),',
        replace: 'runtimeGeneration: record ? this.runtimeGenerationOf(record) : null,'
    },
    {
        id     : 'M5_F4_opencode_hookPath_guard_removed',
        file   : 'ai/services/fleet/FleetLifecycleService.mjs',
        find   : "if (!record || (field === 'wakeRoute' && record.wakeRoute?.hookPath)) return false;",
        replace: 'if (!record) return false;'
    },
    {
        id     : 'M6_F4_codex_desktop_cli_not_rerooted',
        file   : 'ai/services/fleet/harnessGeneration.mjs',
        find   : "harnessType === 'codex-desktop'\n            ? harnessGenerationBinaryPath({generation, binaryFamily: 'codex', configuredBinaryPath: configuredCodexBinary, caller})\n            : generation.binaryPath",
        replace: 'generation.binaryPath'
    }
];

function main() {
    const {repo, base} = parseCli(process.argv.slice(2));
    const runnerDir    = fs.mkdtempSync(path.join(os.tmpdir(), 'fleet-2762-runner-'));
    const runnerPath   = path.join(runnerDir, 'probe.mjs');
    fs.writeFileSync(runnerPath, PROBE_RUNNER_SOURCE);

    let baseTree = null, headTree = null;
    try {
        baseTree = materializeTree(repo, 'base', base);
        headTree = materializeTree(repo, 'head', base);

        const baseOut = runProbe(baseTree, runnerPath);
        const headOut = runProbe(headTree, runnerPath);
        const diffs   = diffValues(baseOut, headOut);

        console.log(`[diffharness] base=${base} vs head(worktree)`);
        console.log(`[diffharness] unexpected diffs: ${diffs.length}`);
        for (const d of diffs) console.log(`  DIFF: ${d}`);

        let convicted = 0;
        for (const mutant of PLANTED_MUTANTS) {
            const mutTree = materializeTree(repo, 'mut', base);
            try {
                const target = path.join(mutTree, mutant.file);
                const src    = fs.readFileSync(target, 'utf8');
                if (!src.includes(mutant.find)) {
                    throw new Error(`Mutant ${mutant.id} target pattern not found in ${mutant.file}`);
                }
                fs.writeFileSync(target, src.replace(mutant.find, mutant.replace));
                let mutDiffs;
                try {
                    const mutOut = runProbe(mutTree, runnerPath);
                    mutDiffs     = diffValues(baseOut, mutOut);
                } catch (err) {
                    mutDiffs = [`threw: ${err.message}`];
                }
                const caught = mutDiffs.length > 0;
                if (caught) convicted++;
                console.log(`[mutant] ${mutant.id}: ${caught ? 'CONVICTED' : 'SURVIVED'} (${mutDiffs.length} diff(s))`);
            } finally {
                fs.rmSync(mutTree, {recursive: true, force: true});
            }
        }

        console.log(`[summary] diffs=${diffs.length}, mutants_convicted=${convicted}/${PLANTED_MUTANTS.length}`);
        if (diffs.length !== 0 || convicted !== PLANTED_MUTANTS.length) {
            process.exitCode = 1;
        }
    } finally {
        if (baseTree) fs.rmSync(baseTree, {recursive: true, force: true});
        if (headTree) fs.rmSync(headTree, {recursive: true, force: true});
        fs.rmSync(runnerDir, {recursive: true, force: true});
    }
}

main();
```

</details>



- 2026-12-26T18:38:18Z @neo-gemini-maryam cross-referenced by PR #2768
### @neo-gemini-maryam - 2026-12-26T19:12:32Z

### Differential Equivalence & Mutation Witness v2 (`#2762` / PR `#2768`, Cycle-2 Receiver Dispatch)

Expanded portable differential harness pinning `--base 5ed69d56` against Cycle-2 `FleetLifecycleService.mjs` (`1,995c -> 1,784c`): `0` unexpected diffs across ordinary launch, direct 2-arg `harnessGenerationBinaryPath(generation, binaryFamily)`, outside-bundle error throw, and `Object.create(FleetLifecycleService)` receiver-override dispatch for `codex-desktop` vs non-codex families; **7/7 planted mutants convicted** (including `M7_F4_codex_desktop_bypasses_receiver_dispatch`).

<details>
<summary>fleetLifecycle-2762-v2.diffharness.mjs (run with <code>node fleetLifecycle-2762-v2.diffharness.mjs --repo . --base 5ed69d56</code>)</summary>

```mjs
#!/usr/bin/env node
/**
 * Portable, source-bound differential + planted-mutant witness harness (v2) for
 * neomjs/neo-agent-brain#2762 (FleetLifecycleService.mjs F1-F4 deduplication,
 * including Cycle-2 RA-1 receiver dispatch on harnessGenerationBinaryPath).
 *
 * Usage:
 *   node /tmp/fleetLifecycle-2762-v2.diffharness.mjs [--repo <dir>] [--base <git-ref>]
 *
 * Defaults:
 *   --repo  process.cwd()
 *   --base  5ed69d56
 */
import {execFileSync} from 'node:child_process';
import fs             from 'node:fs';
import os             from 'node:os';
import path           from 'node:path';
import {isDeepStrictEqual} from 'node:util';

const DEFAULT_WORKTREE = process.cwd();
const DEFAULT_BASE     = '5ed69d56';

function parseCli(argv) {
    let repo = DEFAULT_WORKTREE, base = DEFAULT_BASE;
    for (let i = 0; i < argv.length; i++) {
        if (argv[i] === '--repo' && argv[i + 1])      repo = path.resolve(argv[++i]);
        else if (argv[i] === '--base' && argv[i + 1]) base = argv[++i];
        else if (argv[i].startsWith('--repo='))       repo = path.resolve(argv[i].slice(7));
        else if (argv[i].startsWith('--base='))       base = argv[i].slice(7);
    }
    return {repo, base};
}

/**
 * Materializes a clean source tree for either a git ref (`base`) or the working tree (`head`),
 * reusing `repo/node_modules` via symlink so every import resolves identically without touching
 * the repository or writing inside it.
 */
function materializeTree(repo, mode, baseRef) {
    const dir = fs.mkdtempSync(path.join(os.tmpdir(), `fleet-2762-${mode}-`));
    if (mode === 'base') {
        const archive = execFileSync('git', ['archive', baseRef, 'ai', 'src', 'package.json', 'test/playwright/configTemplateResolver.mjs'], {
            cwd      : repo,
            maxBuffer: 128 * 1024 * 1024
        });
        execFileSync('tar', ['-x', '-C', dir], {input: archive});
    } else {
        for (const entry of ['ai', 'src', 'package.json', 'test/playwright/configTemplateResolver.mjs']) {
            const dest = path.join(dir, entry);
            fs.mkdirSync(path.dirname(dest), {recursive: true});
            fs.cpSync(path.join(repo, entry), dest, {recursive: true});
        }
    }
    fs.symlinkSync(path.join(repo, 'node_modules'), path.join(dir, 'node_modules'));
    return dir;
}

/**
 * Self-contained ESM runner executed in an isolated child process against one materialized tree.
 * Returns deterministic JSON capturing observable behavior across F1, F2, F3, and F4.
 */
const PROBE_RUNNER_SOURCE = `
import {EventEmitter} from 'node:events';
import fs             from 'node:fs';
import os             from 'node:os';
import path           from 'node:path';
import {pathToFileURL} from 'node:url';

const treeDir = process.argv[2];
const scratch = fs.mkdtempSync(path.join(os.tmpdir(), 'fleet-2762-run-'));

const origWarn  = console.warn;
const origError = console.error;
const origInfo  = console.info;

try {
    // Load Neo + FleetLifecycleService from the target tree
    await import(pathToFileURL(path.join(treeDir, 'node_modules/neo.mjs/src/Neo.mjs')).href);
    const {default: FleetLifecycleService} = await import(
        pathToFileURL(path.join(treeDir, 'ai/services/fleet/FleetLifecycleService.mjs')).href
    );
    const {LAUNCH_ADMISSION_PROTOCOL} = await import(
        pathToFileURL(path.join(treeDir, 'ai/services/fleet/mcpLaunchAdmission.mjs')).href
    );

    const normalize = value => JSON.parse(JSON.stringify(value, (k, v) => {
        if (k === 'startedAt' || k === 'exitedAt' || k === 'capturedAt' || k === 'at') {
            return typeof v === 'string' && !Number.isNaN(Date.parse(v)) ? '<ISO>' : v;
        }
        if (k === 'uptimeMs') return typeof v === 'number' ? '<NUM>' : v;
        if (typeof v === 'string') return v.split(scratch).join('<SCRATCH>').split(treeDir).join('<TREE>');
        return v;
    }));

    const makeFakeChild = (pid = 4242) => {
        const child = new EventEmitter();
        child.pid     = pid;
        child.signals = [];
        child.stdout  = new EventEmitter();
        child.stderr  = new EventEmitter();
        child.unref   = () => {};
        child.kill    = sig => {
            child.signals.push(sig);
            if (sig === 'SIGTERM' || sig === 'SIGKILL') {
                queueMicrotask(() => child.emit('exit', 0, sig));
            }
        };
        return child;
    };

    const checkout = path.join(scratch, 'checkout');
    fs.mkdirSync(checkout, {recursive: true});

    const resetService = (agents, rootDir) => {
        FleetLifecycleService.processes.clear();
        FleetLifecycleService.pendingStarts.clear();
        FleetLifecycleService.attemptDependencies.clear();
        FleetLifecycleService.gitIdentities.clear();
        FleetLifecycleService.seatModels.clear();
        FleetLifecycleService.seatCatalogs.clear();
        FleetLifecycleService.harnessGenerationAttempts.clear();
        FleetLifecycleService.leasesAdopted                = true;
        FleetLifecycleService.installedRuntime             = null;
        FleetLifecycleService.instanceRoot                 = rootDir;
        FleetLifecycleService.harnessBinaryPaths           = null;
        FleetLifecycleService.harnessGenerationOptIns      = {'codex-desktop': false, 'claude-desktop': false, antigravity: false};
        FleetLifecycleService.harnessGenerationRoot        = path.join(scratch, 'harness-gens');
        FleetLifecycleService.harnessGenerationStore       = null;
        FleetLifecycleService.harnessHostGate              = null;
        FleetLifecycleService.windowRectReadFn             = null;
        FleetLifecycleService.windowRectPlaceFn            = null;
        FleetLifecycleService.windowPlatform               = 'darwin';
        FleetLifecycleService.windowRestoreTimeoutMs       = 50;
        FleetLifecycleService.windowRestorePollMs          = 1;
        FleetLifecycleService.codexDesktopCapabilityProbeFn = null;
        FleetLifecycleService.codexDesktopCleanupFn        = null;
        FleetLifecycleService.antigravityRuntimeProbeFn    = null;
        FleetLifecycleService.execFileFn                   = (_c, _a, _o, cb) => cb && cb(null, '1.0.0');
        FleetLifecycleService.residentMcpEnvSource         = () => ({NEO_PLANE_ID: 'plane-test', NEO_PLANE_DATA_ROOT: scratch});
        FleetLifecycleService.processInspectFn             = () => ({startedAt: 'Thu Oct  1 09:00:00 2026', exited: false, command: process.execPath});
        FleetLifecycleService.processSignalFn              = () => {};
        FleetLifecycleService.registry                     = {
            listAgents      : () => Object.values(agents),
            getDefinition   : id => agents[id] ?? null,
            getAgent        : id => agents[id] ?? null,
            resolveCredential: () => 'ghp_test_token_12345',
            mintBridgeToken : () => ({token: 'bridge-tok', authority: {version: 1, keyId: 'k1', secret: 's1'}})
        };
        FleetLifecycleService.launchAdmission = {
            continuityPhase: 'ready',
            journalFailed  : false,
            journal        : null,
            holds          : () => false,
            statusOf       : () => null,
            revoke         : () => {},
            persistAdmission: () => {},
            freezeAdmission: () => {}
        };
    };

    const out = {};

    // =========================================================================
    // F1: Window capture / restore / refusal codes (-25211, -1743, -10004)
    // =========================================================================
    {
        const rootDir = path.join(scratch, 'f1-agents');
        const agents  = {
            ag: {id: 'ag', githubUsername: 'ag-bot', harnessType: 'antigravity', forge: 'github', mcpServers: {}, metadata: {}}
        };
        const warnings = [];
        console.warn   = msg => warnings.push(String(msg));

        resetService(agents, rootDir);
        FleetLifecycleService.harnessBinaryPaths = {antigravity: process.execPath};
        const rect  = {x: 100, y: 50, width: 1200, height: 800};
        const other = {x: 10, y: 10, width: 640, height: 480};

        // 1a. Capture on stop, then restore on next start
        const child1 = makeFakeChild(5101);
        FleetLifecycleService.spawnFn = () => child1;
        FleetLifecycleService.windowRectReadFn = async () => ({...rect});
        FleetLifecycleService.start('ag', {cwd: checkout});
        const home = FleetLifecycleService.status('ag').instanceHome;
        fs.mkdirSync(home, {recursive: true});
        await FleetLifecycleService.processes.get('ag').windowRestore;
        await FleetLifecycleService.stop('ag');
        const capturedCapture = FleetLifecycleService.processes.get('ag').windowCapture;
        const diskBeforeRefusal = fs.readFileSync(path.join(home, '.neo-fleet-window.json'), 'utf8');

        // 1b. Refusals: -25211 on restore + capture, -1743 on place, -10004 on read
        const f1Refusals = [];
        for (const [label, readAnswer, placeAnswer] of [
            ['25211', {refused: true, reason: 'osascript is not allowed assistive access (-25211)'}, null],
            ['1743',  other, {refused: true, reason: 'osascript is not authorized to send Apple events to System Events (-1743)'}],
            ['10004', {refused: true, reason: 'osascript privilege violation querying System Events (-10004)'}, null]
        ]) {
            FleetLifecycleService.spawnFn = () => makeFakeChild(5102);
            FleetLifecycleService.windowRectReadFn  = async () => readAnswer;
            FleetLifecycleService.windowRectPlaceFn = async () => placeAnswer;
            FleetLifecycleService.start('ag', {cwd: checkout});
            const placement = await FleetLifecycleService.processes.get('ag').windowRestore;
            const statusPlacement = FleetLifecycleService.status('ag').windowPlacement;
            await FleetLifecycleService.stop('ag');
            f1Refusals.push({
                label,
                placement,
                statusPlacement,
                windowCapture: FleetLifecycleService.processes.get('ag').windowCapture
            });
        }
        const diskAfterRefusals = fs.readFileSync(path.join(home, '.neo-fleet-window.json'), 'utf8');

        // 1c. Successful restore + kept + unsupported
        FleetLifecycleService.spawnFn = () => makeFakeChild(5103);
        FleetLifecycleService.windowRectReadFn  = async () => ({...other});
        FleetLifecycleService.windowRectPlaceFn = async (_pid, r) => ({...r});
        FleetLifecycleService.start('ag', {cwd: checkout});
        const restored = await FleetLifecycleService.processes.get('ag').windowRestore;
        await FleetLifecycleService.stop('ag');

        FleetLifecycleService.spawnFn = () => makeFakeChild(5104);
        FleetLifecycleService.windowRectReadFn  = async () => ({...rect});
        FleetLifecycleService.windowRectPlaceFn = async () => { throw new Error('must not place when kept') };
        FleetLifecycleService.start('ag', {cwd: checkout});
        const kept = await FleetLifecycleService.processes.get('ag').windowRestore;
        await FleetLifecycleService.stop('ag');

        FleetLifecycleService.windowPlatform    = 'linux';
        FleetLifecycleService.windowRectReadFn  = null;
        FleetLifecycleService.windowRectPlaceFn = null;
        FleetLifecycleService.spawnFn           = () => makeFakeChild(5105);
        FleetLifecycleService.start('ag', {cwd: checkout});
        const unsupported = await FleetLifecycleService.processes.get('ag').windowRestore;
        await FleetLifecycleService.stop('ag');

        console.warn = origWarn;
        out.f1 = {
            capturedCapture,
            diskUnchangedOnRefusal: diskBeforeRefusal === diskAfterRefusals,
            f1Refusals,
            restored,
            kept,
            unsupported,
            warnings
        };
    }

    // =========================================================================
    // F2: Runtime custody recovery & live-child (adopted: false) handoff
    // =========================================================================
    {
        const rootDir = path.join(scratch, 'f2-agents');
        fs.mkdirSync(rootDir, {recursive: true});
        const instanceHome = path.join(rootDir, 'seat', 'harness', 'claude-desktop');
        fs.mkdirSync(instanceHome, {recursive: true});
        const agents = {
            seat: {id: 'seat', githubUsername: 'seat-bot', harnessType: 'claude-desktop', forge: 'github', mcpServers: {}, metadata: {}}
        };
        resetService(agents, rootDir);

        const pin = {
            id           : 'rt-1',
            directory    : path.join(scratch, 'rt', 'rt-1'),
            runtimeRoot  : path.join(scratch, 'rt', 'rt-1'),
            executable   : process.execPath,
            payloadDigest: 'a'.repeat(64)
        };
        const runtimeObj = {...pin, compatibility: {launchProtocol: LAUNCH_ADMISSION_PROTOCOL}};
        const profileArg = '--user-data-dir=' + path.join(instanceHome, 'electron-profile');
        const startRec = {
            agentId            : 'seat',
            harnessType        : 'claude-desktop',
            identity           : 'seat-bot',
            leaseRequired      : true,
            pid                : 6201,
            pidStartedAt       : 'Thu Oct  1 09:00:00 2026',
            startedAt          : '2026-10-01T09:00:00.000Z',
            cwd                : checkout,
            instanceHome,
            launchCommand      : process.execPath,
            launchInterpreter  : null,
            profileArg,
            runtime            : pin,
            admissionGeneration: 'gen-1',
            profile            : {version: 1}
        };

        // 2a. Live non-adopted child handoff (adopted: false MUST succeed!)
        const fakeChild = makeFakeChild(6201);
        FleetLifecycleService.processInspectFn = pid => pid === 6201
            ? {startedAt: startRec.pidStartedAt, exited: false, command: process.execPath + ' ' + profileArg}
            : null;
        FleetLifecycleService.processes.set('seat', {
            id                 : 'seat',
            child              : fakeChild,
            adopted            : false,
            state              : 'running',
            pid                : 6201,
            pidStartedAt       : startRec.pidStartedAt,
            startedAt          : startRec.startedAt,
            cwd                : checkout,
            harnessType        : 'claude-desktop',
            instanceHome,
            launchCommand      : process.execPath,
            launchInterpreter  : null,
            profileArg,
            ownershipUnresolved: false,
            cleanupUnresolved  : false,
            runtimeUnresolved  : false,
            runtimeStart       : startRec,
            runtimeGeneration  : pin,
            admissionGeneration: 'gen-1'
        });

        const revokedSeats   = [];
        const revokedServers = [];
        const witnessLog     = [];
        FleetLifecycleService.launchAdmission = {
            continuityPhase  : 'ready',
            journalFailed    : false,
            journal          : {previous: null},
            generations      : new Map([['seat', {id: 'gen-1'}]]),
            admissionSnapshot: () => ({
                generations: [{
                    id                : 'gen-1',
                    state             : 'active',
                    credentialBindings: {GH_TOKEN: {kind: 'pat', agentId: 'seat'}},
                    residentBindings  : {}
                }]
            }),
            recoverServers   : () => new Map([
                ['github-workflow', {key: 'github-workflow', state: 'active', resident: [], required: [], owned: ['GH_TOKEN']}],
                ['neural-link',     {key: 'neural-link',     state: 'active', resident: [], required: [], owned: ['GH_TOKEN']}]
            ]),
            prove            : async (_gen, _name, _val, _port) => ({verdict: 'proved'}),
            revoke           : (id, reason, opts) => revokedSeats.push({id, reason, opts}),
            revokeServerGrant: (id, key, reason, opts) => revokedServers.push({id, key, reason, opts}),
            handoff          : async ({verifySeats}) => {
                await verifySeats(line => witnessLog.push(line));
                return {sealed: true};
            }
        };

        const handoffOk = await FleetLifecycleService.handoffRuntimeCustody({
            tenantService: {},
            verifyRuntime: async () => runtimeObj,
            readGrants   : async () => ({ok: true})
        });

        // 2b. Partial server revocation when one server proof fails
        const witnessPartial = [];
        let proveCount = 0;
        FleetLifecycleService.launchAdmission.prove = async () => ({verdict: ++proveCount === 1 ? 'proved' : 'failed'});
        FleetLifecycleService.launchAdmission.handoff = async ({verifySeats}) => {
            await verifySeats(line => witnessPartial.push(line));
            return {sealed: true};
        };
        await FleetLifecycleService.handoffRuntimeCustody({
            tenantService: {},
            verifyRuntime: async () => runtimeObj,
            readGrants   : async () => ({ok: true})
        });

        // 2c. Recovery under guard for gone codex-desktop seat with unresolved cleanup + gone clean seat
        const cdHome = path.join(rootDir, 'cd', 'harness', 'codex-desktop');
        resetService({
            cd   : {id: 'cd',    githubUsername: 'cd-bot', harnessType: 'codex-desktop',  forge: 'github', mcpServers: {}, metadata: {}},
            clean: {id: 'clean', githubUsername: 'cl-bot', harnessType: 'claude-desktop', forge: 'github', mcpServers: {}, metadata: {}}
        }, rootDir);
        FleetLifecycleService.processSignalFn  = () => { throw Object.assign(new Error('no proc'), {code: 'ESRCH'}) };
        FleetLifecycleService.processInspectFn = () => null;
        let persistedRecover = 0;
        FleetLifecycleService.launchAdmission = {
            continuityPhase: 'ready',
            journalFailed  : false,
            journal        : {
                previous: {
                    handoffProved: false,
                    snapshot     : {
                        generations: [],
                        seats      : [
                            {
                                state: 'stopped', ownershipUnresolved: true, cleanupUnresolved: true,
                                start: {
                                    agentId: 'cd', harnessType: 'codex-desktop', instanceHome: cdHome, pid: 7001,
                                    startedAt: '2026-10-01T09:00:00.000Z', launchCommand: '/app/ChatGPT',
                                    profileArg: '--user-data-dir=' + cdHome + '/electron-profile',
                                    runtime: pin, admissionGeneration: 'g-cd'
                                }
                            },
                            {
                                state: 'running', ownershipUnresolved: false, cleanupUnresolved: false,
                                start: {
                                    agentId: 'clean', harnessType: 'claude-desktop', instanceHome, pid: 7002,
                                    startedAt: '2026-10-01T09:00:00.000Z', launchCommand: process.execPath,
                                    profileArg, runtime: pin, admissionGeneration: 'g-cl'
                                }
                            }
                        ]
                    }
                }
            },
            recover         : async () => ['recovered-ok'],
            persistAdmission: () => { persistedRecover++ }
        };
        const recoverDisp = await FleetLifecycleService.recoverRuntimeCustodyUnderGuard({verifyRuntime: async () => null}, null);
        out.f2 = {
            handoffOk,
            witnessLog,
            witnessPartial,
            revokedSeats,
            revokedServers,
            liveChildUnresolved: FleetLifecycleService.processes.get('seat')?.runtimeUnresolved ?? null,
            recoverDisp,
            persistedRecover,
            recoveredCd: {
                state              : FleetLifecycleService.processes.get('cd').state,
                ownershipUnresolved: FleetLifecycleService.processes.get('cd').ownershipUnresolved,
                cleanupUnresolved  : FleetLifecycleService.processes.get('cd').cleanupUnresolved,
                electronProfile    : FleetLifecycleService.processes.get('cd').electronProfile,
                launchCommand      : FleetLifecycleService.processes.get('cd').launchCommand
            },
            recoveredClean: {
                state              : FleetLifecycleService.processes.get('clean').state,
                ownershipUnresolved: FleetLifecycleService.processes.get('clean').ownershipUnresolved,
                runtimeUnresolved  : FleetLifecycleService.processes.get('clean').runtimeUnresolved,
                failureReason      : FleetLifecycleService.processes.get('clean').failureReason
            }
        };
    }

    // =========================================================================
    // F3: Codex Desktop Crashpad capability & cleanup + ALWAYS persist on reject
    // =========================================================================
    {
        const rootDir = path.join(scratch, 'f3-agents');
        const agents  = {
            cd: {id: 'cd', githubUsername: 'cd-bot', harnessType: 'codex-desktop', forge: 'github', mcpServers: {}, metadata: {}}
        };
        const errors  = [];
        console.error = (...args) => errors.push(args.map(a => a instanceof Error ? a.message : String(a)).join(' '));

        resetService(agents, rootDir);
        FleetLifecycleService.harnessBinaryPaths = {'codex-desktop': process.execPath, codex: process.execPath};

        // 3a. Capability refused -> unavailable
        FleetLifecycleService.codexDesktopCapabilityProbeFn = () => ({available: false, reason: 'updater-disable-predicate-missing'});
        let capErr = null;
        try { FleetLifecycleService.start('cd', {cwd: checkout}) } catch (e) { capErr = e.message }
        const unavailableStatus = FleetLifecycleService.status('cd');

        // 3b. Cleanup rejected -> failed, cleanupUnresolved: true, AND persistAdmission called!
        let persistCount = 0;
        FleetLifecycleService.launchAdmission.journal          = {};
        FleetLifecycleService.launchAdmission.persistAdmission = () => { persistCount++ };
        FleetLifecycleService.codexDesktopCapabilityProbeFn    = () => ({available: true, crashpadExecutable: '/app/browser_crashpad_handler'});
        FleetLifecycleService.spawnFn                          = () => makeFakeChild(8101);
        let cleanupMode = 'caller';
        FleetLifecycleService.codexDesktopCleanupFn = async () => {
            if (cleanupMode === 'caller') throw new Error('cleanupCodexDesktopCrashpad: 1 exact-profile helper process(es) (pid 99) survived SIGKILL.');
            if (cleanupMode === 'eperm')  throw Object.assign(new Error('kill EPERM'), {code: 'EPERM'});
            if (cleanupMode === 'opaque') throw new Error('secret internal path');
            return {terminated: [], escalated: []};
        };

        FleetLifecycleService.start('cd', {cwd: checkout});
        const rec = FleetLifecycleService.processes.get('cd');
        rec.runtimeStart = {agentId: 'cd'}; // triggers persistRuntimeState!
        const beforeStopPersist = persistCount;
        const stopCaller = await FleetLifecycleService.stop('cd');
        const afterCallerPersist = persistCount;
        const statusCaller = FleetLifecycleService.status('cd');

        cleanupMode = 'eperm';
        const stopEperm = await FleetLifecycleService.stop('cd');
        const afterEpermPersist = persistCount;
        const statusEperm = FleetLifecycleService.status('cd');

        cleanupMode = 'opaque';
        const stopOpaque = await FleetLifecycleService.stop('cd');
        const afterOpaquePersist = persistCount;
        const statusOpaque = FleetLifecycleService.status('cd');

        cleanupMode = 'ok';
        const stopOk = await FleetLifecycleService.stop('cd');
        const afterOkPersist = persistCount;
        const statusOk = FleetLifecycleService.status('cd');

        // 3c. Missing crashpadExecutable on exit -> failed + persisted
        const missingRec = {
            id: 'cd-missing', state: 'running', electronProfile: '/p', crashpadExecutable: null,
            runtimeStart: {agentId: 'cd-missing'}, finalizePromise: null, stopRequested: true
        };
        await FleetLifecycleService.finalizeExitedProcess(missingRec, {code: 0, signal: null});
        const afterMissingPersist = persistCount;

        console.error = origError;
        out.f3 = {
            capErr,
            unavailableState : unavailableStatus.state,
            unavailableReason: unavailableStatus.failureReason,
            stopCaller,
            reasonCaller     : statusCaller.failureReason,
            stopEperm,
            reasonEperm      : statusEperm.failureReason,
            stopOpaque,
            reasonOpaque     : statusOpaque.failureReason,
            stopOk,
            reasonOk         : statusOk.failureReason,
            persistDeltas    : [
                afterCallerPersist  - beforeStopPersist,
                afterEpermPersist   - afterCallerPersist,
                afterOpaquePersist  - afterEpermPersist,
                afterOkPersist      - afterOpaquePersist,
                afterMissingPersist - afterOkPersist
            ],
            missingRec: {state: missingRec.state, cleanupUnresolved: missingRec.cleanupUnresolved, failureReason: missingRec.failureReason},
            errorLogCount: errors.length
        };
    }

    // =========================================================================
    // F4: harnessGenerationLaunch / harnessGenerationBinaryPath / receiver override / status / routes
    // =========================================================================
    {
        const rootDir = path.join(scratch, 'f4-agents');
        const agents  = {
            gui: {id: 'gui', githubUsername: 'gui-bot', harnessType: 'claude-desktop', forge: 'github', mcpServers: {}, metadata: {}}
        };
        resetService(agents, rootDir);
        FleetLifecycleService.harnessBinaryPaths = {
            'codex-desktop': '/Applications/Codex.app/Contents/MacOS/Codex',
            codex          : '/Applications/Codex.app/Contents/Resources/codex',
            antigravity    : '/Applications/Antigravity.app/Contents/MacOS/Electron'
        };

        const genCodex = {
            family: 'codex-desktop', id: 'a'.repeat(64),
            appBundle: '/store/codex-desktop/aaa/Codex.app',
            binaryPath: '/store/codex-desktop/aaa/Codex.app/Contents/MacOS/Codex',
            shortVersion: '1.2.3', buildVersion: '123'
        };
        const genAg = {
            family: 'antigravity', id: 'b'.repeat(64),
            appBundle: '/store/antigravity/bbb/Antigravity.app',
            binaryPath: '/store/antigravity/bbb/Antigravity.app/Contents/MacOS/Electron',
            shortVersion: '2.0.0', buildVersion: '200'
        };

        // Ordinary path: direct 2-arg method + launch descriptor
        const directCodexBin = FleetLifecycleService.harnessGenerationBinaryPath(genCodex, 'codex');
        const launchCodex    = FleetLifecycleService.harnessGenerationLaunch('codex-desktop', genCodex);
        const launchAg       = FleetLifecycleService.harnessGenerationLaunch('antigravity', genAg);

        // Receiver override path: subclass / Object.create override on harnessGenerationBinaryPath
        const overrideCalls = [];
        const receiver      = Object.create(FleetLifecycleService);
        receiver.harnessGenerationBinaryPath = (gen, binaryFamily) => {
            overrideCalls.push({id: gen.id, binaryFamily});
            return '/override/codex-cli'
        };
        const overrideCodexLaunch = receiver.harnessGenerationLaunch('codex-desktop', genCodex);
        const overrideAgLaunch    = receiver.harnessGenerationLaunch('antigravity', genAg);

        // Outside-bundle codex CLI must refuse via both launch and direct 2-arg call
        FleetLifecycleService.harnessBinaryPaths.codex = '/usr/local/bin/codex';
        let outsideErr = null, outsideDirectErr = null;
        try { FleetLifecycleService.harnessGenerationLaunch('codex-desktop', genCodex) } catch (e) { outsideErr = e.message }
        try { FleetLifecycleService.harnessGenerationBinaryPath(genCodex, 'codex') } catch (e) { outsideDirectErr = e.message }

        const acqCtx = FleetLifecycleService.harnessAcquisitionContext('antigravity');

        // status(!record) vs status(record) exact key sets!
        const statusMissing = FleetLifecycleService.status('nobody');
        FleetLifecycleService.processes.set('gui', {
            id: 'gui', state: 'running', adopted: false, pid: 9001, startedAt: '2026-10-01T09:00:00.000Z',
            exitCode: null, exitedAt: null, stderrBytes: 12, instanceHome: null, authHome: null,
            launchCommand: null, authCommand: null, binaryVersion: null, failureReason: null,
            cleanupUnresolved: false, wakeRoute: null, rotationRoute: null, repos: null,
            harnessType: 'claude-desktop', runtimeGeneration: null, harnessGeneration: null, windowPlacement: null
        });
        const statusPresent = FleetLifecycleService.status('gui');

        // setWakeRoute + setRotationRoute + OpenCode wakeRoute.hookPath guard
        const launchKey = {pid: 9001, startedAt: '2026-10-01T09:00:00.000Z'};
        const wakeOk    = FleetLifecycleService.setWakeRoute('gui', {state: 'ready', reason: null, adapter: 'ax', secret: 'drop'}, launchKey);
        const wakeStale = FleetLifecycleService.setWakeRoute('gui', {state: 'unarmed', reason: 'late'}, {pid: 9999, startedAt: launchKey.startedAt});
        const rotOk     = FleetLifecycleService.setRotationRoute('gui', {state: 'ready', reason: null, adapter: 'rot', secret: 'drop'}, launchKey);
        const rotStale  = FleetLifecycleService.setRotationRoute('gui', {state: 'unarmed', reason: 'late'}, {pid: 9999, startedAt: launchKey.startedAt});
        const guiRoutes = {wake: FleetLifecycleService.status('gui').wakeRoute, rotation: FleetLifecycleService.status('gui').rotationRoute};

        FleetLifecycleService.processes.set('oc', {
            id: 'oc', state: 'running', pid: 9002, startedAt: '2026-10-01T09:00:00.000Z',
            wakeRoute: {state: 'ready', reason: null, hookPath: '/hook.mjs', port: 4321}
        });
        const ocBlocked = FleetLifecycleService.setWakeRoute('oc', {state: 'unarmed', reason: 'overwrite'}, {pid: 9002, startedAt: '2026-10-01T09:00:00.000Z'});
        const ocRoute   = FleetLifecycleService.status('oc').wakeRoute;

        out.f4 = {
            directCodexBin,
            launchCodex,
            launchAg,
            overrideCalls,
            overrideCodexLaunch,
            overrideAgLaunch,
            outsideErr,
            outsideDirectErr,
            acqInstalledBundle    : acqCtx.installedBundle,
            missingKeys           : Object.keys(statusMissing).sort(),
            presentKeys           : Object.keys(statusPresent).sort(),
            missingHasRuntimeGen  : Object.hasOwn(statusMissing, 'runtimeGeneration'),
            presentHasRuntimeGen  : Object.hasOwn(statusPresent, 'runtimeGeneration'),
            statusMissing,
            wakeOk, wakeStale, rotOk, rotStale,
            guiRoutes,
            ocBlocked,
            ocRoute
        };
    }

    process.stdout.write(JSON.stringify(normalize(out)));
} finally {
    console.warn  = origWarn;
    console.error = origError;
    console.info  = origInfo;
    fs.rmSync(scratch, {recursive: true, force: true});
}
`;

function runProbe(treeDir, runnerPath) {
    const planeDir = fs.mkdtempSync(path.join(os.tmpdir(), 'fleet-2762-plane-'));
    try {
        const resolverPath = path.join(treeDir, 'test/playwright/configTemplateResolver.mjs');
        const stdout = execFileSync(process.execPath, ['--import', resolverPath, runnerPath, treeDir], {
            cwd      : treeDir,
            encoding : 'utf8',
            maxBuffer: 16 * 1024 * 1024,
            env      : {
                ...process.env,
                UNIT_TEST_MODE     : '1',
                NEO_PLANE_ID       : 'witness-2762',
                NEO_PLANE_DATA_ROOT: planeDir
            }
        });
        return JSON.parse(stdout);
    } finally {
        fs.rmSync(planeDir, {recursive: true, force: true});
    }
}

function diffValues(a, b, prefix = '') {
    if (isDeepStrictEqual(a, b)) return [];
    if (typeof a !== typeof b || a === null || b === null || typeof a !== 'object') {
        return [`${prefix || '<root>'}: base=${JSON.stringify(a)} !== head=${JSON.stringify(b)}`];
    }
    if (Array.isArray(a) !== Array.isArray(b)) {
        return [`${prefix || '<root>'}: array mismatch`];
    }
    if (Array.isArray(a)) {
        const diffs = [];
        const len   = Math.max(a.length, b.length);
        for (let i = 0; i < len; i++) diffs.push(...diffValues(a[i], b[i], `${prefix}[${i}]`));
        return diffs;
    }
    const keys  = new Set([...Object.keys(a), ...Object.keys(b)]);
    const diffs = [];
    for (const key of [...keys].sort()) {
        if (!Object.hasOwn(a, key))      diffs.push(`${prefix}.${key}: missing in base`);
        else if (!Object.hasOwn(b, key)) diffs.push(`${prefix}.${key}: missing in head`);
        else diffs.push(...diffValues(a[key], b[key], prefix ? `${prefix}.${key}` : key));
    }
    return diffs;
}

const PLANTED_MUTANTS = [
    {
        id     : 'M1_F1_refusal_remedy_dropped',
        file   : 'ai/services/fleet/seatWindowRect.mjs',
        find   : "console.warn(`[${source}] seat '${seatId}' window ${action} refused: ${refusal?.reason}${remedy ? ` (${remedy})` : ''}.`)",
        replace: "console.warn(`[${source}] seat '${seatId}' window ${action} refused: ${refusal?.reason}.`)"
    },
    {
        id     : 'M2_F2_live_child_handoff_adopted_true',
        file   : 'ai/services/fleet/runtimeGenerationRecovery.mjs',
        find   : 'lifecycle.matchesRuntimeStart(record, start, {adopted: false})',
        replace: 'lifecycle.matchesRuntimeStart(record, start, {adopted: true})'
    },
    {
        id     : 'M3_F3_skip_persist_on_rejected_cleanup',
        file   : 'ai/services/fleet/FleetLifecycleService.mjs',
        find   : "        else    Object.assign(record, {state: 'failed', exitReason: null, failureReason, cleanupUnresolved: true});\n        this.persistRuntimeState(record);",
        replace: "        else    { Object.assign(record, {state: 'failed', exitReason: null, failureReason, cleanupUnresolved: true}); return; }\n        this.persistRuntimeState(record);"
    },
    {
        id     : 'M4_F4_status_missing_emits_runtimeGeneration',
        file   : 'ai/services/fleet/FleetLifecycleService.mjs',
        find   : '...(record ? {runtimeGeneration: this.runtimeGenerationOf(record)} : null),',
        replace: 'runtimeGeneration: record ? this.runtimeGenerationOf(record) : null,'
    },
    {
        id     : 'M5_F4_opencode_hookPath_guard_removed',
        file   : 'ai/services/fleet/FleetLifecycleService.mjs',
        find   : "if (!record || (field === 'wakeRoute' && record.wakeRoute?.hookPath)) return false;",
        replace: 'if (!record) return false;'
    },
    {
        id     : 'M6_F4_codex_desktop_cli_not_rerooted',
        file   : 'ai/services/fleet/FleetLifecycleService.mjs',
        find   : "binaryPath       : harnessType === 'codex-desktop' ? this.harnessGenerationBinaryPath(generation, 'codex') : generation.binaryPath,",
        replace: 'binaryPath       : generation.binaryPath,'
    },
    {
        id     : 'M7_F4_codex_desktop_bypasses_receiver_dispatch',
        file   : 'ai/services/fleet/FleetLifecycleService.mjs',
        find   : "binaryPath       : harnessType === 'codex-desktop' ? this.harnessGenerationBinaryPath(generation, 'codex') : generation.binaryPath,",
        replace: "binaryPath       : harnessType === 'codex-desktop' ? harnessGenerationBinaryPath({generation, binaryFamily: 'codex', configuredBinaryPath: this.getHarnessBinaryPath('codex')}) : generation.binaryPath,"
    }
];

function main() {
    const {repo, base} = parseCli(process.argv.slice(2));
    const runnerDir    = fs.mkdtempSync(path.join(os.tmpdir(), 'fleet-2762-runner-'));
    const runnerPath   = path.join(runnerDir, 'probe.mjs');
    fs.writeFileSync(runnerPath, PROBE_RUNNER_SOURCE);

    let baseTree = null, headTree = null;
    try {
        baseTree = materializeTree(repo, 'base', base);
        headTree = materializeTree(repo, 'head', base);

        const baseOut = runProbe(baseTree, runnerPath);
        const headOut = runProbe(headTree, runnerPath);
        const diffs   = diffValues(baseOut, headOut);

        console.log(`[diffharness] base=${base} vs head(worktree)`);
        console.log(`[diffharness] unexpected diffs: ${diffs.length}`);
        for (const d of diffs) console.log(`  DIFF: ${d}`);

        let convicted = 0;
        for (const mutant of PLANTED_MUTANTS) {
            const mutTree = materializeTree(repo, 'mut', base);
            try {
                const target = path.join(mutTree, mutant.file);
                const src    = fs.readFileSync(target, 'utf8');
                if (!src.includes(mutant.find)) {
                    throw new Error(`Mutant ${mutant.id} target pattern not found in ${mutant.file}`);
                }
                fs.writeFileSync(target, src.replace(mutant.find, mutant.replace));
                let mutDiffs;
                try {
                    const mutOut = runProbe(mutTree, runnerPath);
                    mutDiffs     = diffValues(baseOut, mutOut);
                } catch (err) {
                    mutDiffs = [`threw: ${err.message}`];
                }
                const caught = mutDiffs.length > 0;
                if (caught) convicted++;
                console.log(`[mutant] ${mutant.id}: ${caught ? 'CONVICTED' : 'SURVIVED'} (${mutDiffs.length} diff(s))`);
                if (mutant.id === 'M7_F4_codex_desktop_bypasses_receiver_dispatch') {
                    for (const d of mutDiffs) console.log(`  M7_DIFF: ${d}`);
                }
            } finally {
                fs.rmSync(mutTree, {recursive: true, force: true});
            }
        }

        console.log(`[summary] diffs=${diffs.length}, mutants_convicted=${convicted}/${PLANTED_MUTANTS.length}`);
        if (diffs.length !== 0 || convicted !== PLANTED_MUTANTS.length) {
            process.exitCode = 1;
        }
    } finally {
        if (baseTree) fs.rmSync(baseTree, {recursive: true, force: true});
        if (headTree) fs.rmSync(headTree, {recursive: true, force: true});
        fs.rmSync(runnerDir, {recursive: true, force: true});
    }
}

main();
```

</details>

Authored by Maryam (Gemini 4 Neon, reasoning: xhigh, Antigravity). Session 486f1cef-0731-4afc-a044-0a248b99a38e. 🧭



