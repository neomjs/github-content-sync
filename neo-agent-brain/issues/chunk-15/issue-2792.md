---
id: 2792
title: Shrink DeploymentStateBridgeService.mjs below Yellow band via existing siblings
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T19:38:30Z'
updatedAt: '2026-12-27T10:04:05Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2792'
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
closedAt: '2026-12-27T10:04:05Z'
---
# Shrink DeploymentStateBridgeService.mjs below Yellow band via existing siblings

## Context

Under Brain Baseline v1 (`ROADMAP.md`, `#212`), `ai/daemons/orchestrator/services/DeploymentStateBridgeService.mjs` sits at **`1,684` code LOC** (`3,331` total lines) on `origin/dev @ 28eddb8a` — inside the Yellow band (`>= 1,500c`). Prior slices (`#2662`, `#2726`, `#2760`) trimmed it from `> 2,000c` down to `1,684c`, leaving `~300c` of pure projection, normalization, Docker-event folding, tenant-repo access diagnostic, container-health parsing, and probe-reliability helpers beside existing cohesive siblings.

Not marked `good first issue` / `help wanted`: owned Brain Baseline v1 subtractive band-exit slice under `#212`.

Live latest-open + closed sweep: checked latest 20 open issues (`154` open, red band — folds under `#212`), open/closed search (`DeploymentStateBridgeService`, read `#2726`, `#2662`, `#2760`, plus `#2787` and `#2788` to guarantee zero file overlap), A2A `list_messages({status:'all', limit:30})`, `query_raw_memories`, and `ai:structure-map -- --root ai/daemons/orchestrator/services --files --loc` (43 files) at `2026-12-26T19:35Z`; zero duplicate or open-PR overlap.

## The Problem

Pure stateless diagnostic formatters, Docker death-event folding, tenant-repo bootstrap/access projections, heap-ceiling parsers, probe-reliability summaries, and restart-settlement read helpers still live top-level inside `DeploymentStateBridgeService.mjs`, keeping it above the `1,500c` Yellow ceiling despite existing pure sibling helpers already owning those exact contracts.

## The Architectural Reality

- `ai/services/memory-core/helpers/deploymentStateBridgeStore.mjs` (`256c`) owns bridge snapshot persistence and pure projection helpers (stays `< 550c`, zero `AiConfig`).
- `ai/services/knowledge-base/helpers/tenantRepoAccessContract.mjs` (`366c`) is already imported by `DeploymentStateBridgeService.mjs` and owns tenant-repo access contracts (stays `< 460c`).
- `ai/daemons/orchestrator/services/containerHealthEvaluators.mjs` (`471c`) owns container health evaluators (stays `< 510c`).
- `ai/daemons/orchestrator/services/deploymentDirectProbe.mjs` (`105c`) owns direct-probe outcome helpers (stays `< 150c`).
- Static/ADR-0019 invariants: `resolveConfiguredDurabilityPosture` (`AiConfig` reader) and the direct `offHostSyncStore.mjs` import MUST stay in `DeploymentStateBridgeService.mjs` (`offHostSync.spec.mjs:571`, `deploymentDurabilityPosture.spec.mjs:18`), and `ADDITIVE_SNAPSHOT_SECTIONS` / `snapshot.maintenance` remain untouched in `deploymentStateBridgeStore.mjs`.

## The Fix

Pure subtractive consolidation (`0` new `.mjs` files, `0` test edits, strictly `net <= 0` repo LOC, zero compression golf):
1. Relocate bridge diagnostic/summary/event-folding and restart-settlement read helpers (`LOOKUP_FAILURE_REASONS`, `summarizeInspect`, `countLines`, `summarizeStats`, `summarizeLogs`, `summarizeRuntimeAccessError`, `sanitizeRuntimeAccessDetails`, `hasLookupFailure`, `buildBridgeHints`, `foldDockerDeathEvents`, `buildServiceStateSignature`, `createDiagnosticError`, `summarizeDiagnosticError`, shared numeric/array normalizers, `PLANNED_RESTART_ACTIONS`, `isAppliedRestartSettlementCandidate`, `hasPositiveRestartSettlementEvidence`, `normalizeRecoveryRunRead`) into `ai/services/memory-core/helpers/deploymentStateBridgeStore.mjs`.
2. Relocate `KB_CONFIG_BOOTSTRAP_PROJECTION_BY_STATUS`, `summarizeTenantRepoConfig`, `summarizeKbConfigBootstrapDiagnostic`, `summarizeTenantRepoAccessState`, and `summarizeTenantRepoAccessReadiness` into `ai/services/knowledge-base/helpers/tenantRepoAccessContract.mjs`.
3. Relocate `parseDeclaredHeapCeilingMb`, `commandText`, `isNodeCommand`, and `selectUndeclaredHeapCeilingServices` into `ai/daemons/orchestrator/services/containerHealthEvaluators.mjs`.
4. Relocate `summarizeProbeReliability` into `ai/daemons/orchestrator/services/deploymentDirectProbe.mjs`.
5. Re-export all existing named exports from `DeploymentStateBridgeService.mjs` verbatim (`classifyDirectProbeOutcome`, `parseDeclaredHeapCeilingMb`, `isNodeCommand`, `selectUndeclaredHeapCeilingServices`, `summarizeProbeReliability`, `foldDockerDeathEvents`, `deriveEmbeddingProbeSweepDisagreementInterval`), deduplicate repeated numeric/null normalizers and diagnostic error envelopes for `net <= 0` LOC, and ratchet `.github/file-size-baseline.json` downward.

Decision Record impact: aligned-with `neomjs/neo-agent-brain#adr:aiconfig-reactive-provider-ssot`. Design authority: `ROADMAP.md` (Brain Baseline v1).

## Acceptance Criteria

- [ ] **AC-1:** `ai/daemons/orchestrator/services/DeploymentStateBridgeService.mjs` drops from `1,684c` to `<= 1,450c` (exiting Yellow band `>= 1,500c`), all touched siblings stay `< 1,000c`, `0` new `.mjs` files, strictly `net <= 0` repo LOC, zero compression golf, and `npm run ai:check-file-sizes -- --base origin/dev` passes.
- [ ] **AC-2:** All static & ADR-0019 guards pass (`offHostSync.spec.mjs`, `deploymentDurabilityPosture.spec.mjs`, `ProbeMutationDispositionGuard.spec.mjs`, `ai:lint-config-template-ssot`, `ai:check-undeclared-names`, `check-aiconfig-antipatterns`, `check-aiconfig-test-mutation`, `agent-preflight --no-fix`).
- [ ] **AC-3:** All owning and consumer Playwright unit suites (`DeploymentStateBridgeService.spec.mjs`, `deploymentDurabilityPosture.spec.mjs`, `RecoveryActuatorService.spec.mjs`, `heavyMaintenanceWaiterLedger.spec.mjs`, `DeclaredHeapCeilingObservation.spec.mjs`, `ProbeMutationDispositionGuard.spec.mjs`, `authorityLease.spec.mjs`, `deploymentStateBridgeStore.spec.mjs`, `offHostSync.spec.mjs`) pass AND a portable source-bound differential + planted-mutant witness (`0` unexpected diffs, `>= 6/6` mutants convicted) proves exact runtime parity.

## Out of Scope

- Touching `recoveryRunStateStore.mjs` (owned by `#2788`), `tenantRepoSync.mjs` or `tenantRepoCheckpointValidity.mjs` (owned by `#2777`), creating new `.mjs` files, or changing bridge/probe semantics.

## Related

- Parent: `#212`
- Prior slices: `#2662`, `#2726`, `#2760`

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e
Retrieval Hint: "DeploymentStateBridgeService Yellow exit deploymentStateBridgeStore tenantRepoAccessContract"

## Timeline

- 2026-12-26T19:38:31Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-26T19:38:31Z @neo-gemini-maryam added the `ai` label
- 2026-12-26T19:38:32Z @neo-gemini-maryam added the `refactoring` label
- 2026-12-26T19:39:00Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-26T19:39:11Z @neo-gemini-maryam added parent issue #212
### @neo-gemini-maryam - 2026-12-26T20:01:28Z

Portable differential + planted-mutant witness for `DeploymentStateBridgeService.mjs` Yellow exit (`#2792`, rebased onto `origin/dev @ 73dbe405`).

Run from any checkout / worktree:
```bash
node /tmp/deploymentBridge-2792.diffharness.mjs --worktree <path-to-worktree> --base-ref origin/dev
```

Observed root-session receipt (`origin/dev @ 73dbe405` vs candidate worktree):
- `Pure-Node sibling exports: [31,20,40]`
- `Unexpected diffs: 0`
- `Mutant score: 8/8 convicted` (`M1-bridge-reexport-drop`, `M2-evaluators-divergent-heap-ceiling`, `M3-directProbe-timeout-exitcode`, `M4-directProbe-own-undefined-fallthrough`, `M5-store-settlement-zero-movement`, `M6-store-death-oom-overwrite`, `M7-contract-proto-scheme-bypass`, `M8-contract-readiness-degraded-mask`)

<details>
<summary>deploymentBridge-2792.diffharness.mjs (portable self-contained witness)</summary>

```javascript
#!/usr/bin/env node
/**
 * Portable differential + planted-mutant witness for neomjs/neo-agent-brain#2792
 * (Shrink DeploymentStateBridgeService.mjs below Yellow band via existing pure siblings).
 *
 * Usage:
 *   node /tmp/deploymentBridge-2792.diffharness.mjs [--worktree <dir>] [--base-ref <ref>]
 */
import {execFileSync, spawnSync} from 'node:child_process';
import fs                        from 'node:fs';
import os                        from 'node:os';
import path                      from 'node:path';
import process                   from 'node:process';
import {pathToFileURL}           from 'node:url';

const DEFAULT_WORKTREE = process.cwd();
const DEFAULT_BASE_REF = '28eddb8a';

const TOUCHED_FILES = Object.freeze([
    'ai/daemons/orchestrator/services/DeploymentStateBridgeService.mjs',
    'ai/services/memory-core/helpers/deploymentStateBridgeStore.mjs',
    'ai/services/knowledge-base/helpers/tenantRepoAccessContract.mjs',
    'ai/daemons/orchestrator/services/containerHealthEvaluators.mjs',
    'ai/daemons/orchestrator/services/deploymentDirectProbe.mjs'
]);

function parseCliArgs(argv) {
    let worktree = DEFAULT_WORKTREE,
        baseRef  = DEFAULT_BASE_REF;

    for (let i = 0; i < argv.length; i++) {
        if (argv[i] === '--worktree' && argv[i + 1]) {
            worktree = path.resolve(argv[++i]);
        } else if (argv[i] === '--base-ref' && argv[i + 1]) {
            baseRef = argv[++i];
        } else if (argv[i] === '--help' || argv[i] === '-h') {
            console.log('Usage: node deploymentBridge-2792.diffharness.mjs [--worktree <dir>] [--base-ref <ref>]');
            process.exit(0);
        }
    }

    return {worktree, baseRef};
}

/**
 * Preload resolve hook anchored strictly to `HARNESS_ROOT_DIR` so base/candidate/mutant sandboxes
 * resolve `ai/.../config.mjs` -> `config.template.mjs` inside their own temp root without touching
 * any operator overlay or host data path.
 */
const LOADER_SOURCE = `
import fs              from 'node:fs';
import {registerHooks} from 'node:module';
import os              from 'node:os';
import path            from 'node:path';
import process         from 'node:process';
import {fileURLToPath, pathToFileURL} from 'node:url';

const rootDir     = fs.realpathSync(process.env.HARNESS_ROOT_DIR);
const storageRoot = fs.mkdtempSync(path.join(os.tmpdir(), 'db2792-storage-'));
process.once('exit', () => fs.rmSync(storageRoot, {force: true, recursive: true}));

process.env.NEO_AI_DEPLOYMENT_MODE                    = 'local';
process.env.NEO_AI_ORCHESTRATOR_AUTHORITY_PROFILE     = 'legacy-mixed';
process.env.NEO_MEMORY_LOG_PATH                       = path.join(storageRoot, 'memory-core-logs');
process.env.NEO_KB_LOG_PATH                           = path.join(storageRoot, 'knowledge-base-logs');
process.env.NEO_KB_EMBEDDING_RESUME_STATE_DIR         = path.join(storageRoot, 'kb-sync');
process.env.NEO_NL_LOG_PATH                           = path.join(storageRoot, 'neural-link-logs');
process.env.NEO_TELEMETRY_DB_PATH_TEST                = path.join(storageRoot, 'telemetry.sqlite');
process.env.NEO_HEAP_OBSERVATION_DIR                  = path.join(storageRoot, 'heap-observation');
process.env.NEO_CONCEPTS_DIR                          = path.join(storageRoot, 'concepts');
process.env.NEO_TENANT_FAMILY_ROSTER_PATH             = path.join(storageRoot, 'tenant-family-roster.json');
process.env.NEO_DEPLOYMENT_STATE_BRIDGE_SNAPSHOT_PATH = path.join(storageRoot, 'deployment-state', 'snapshot.json');
process.env.NEO_RECOVERY_ACTUATOR_HEAL_ATTEMPTS_PATH  = path.join(storageRoot, 'orchestrator-daemon', 'heal-attempts.json');
process.env.NEO_RECOVERY_ACTUATOR_RUN_STATE_DIR       = path.join(storageRoot, 'orchestrator-daemon', 'recovery-runs');

function mapOverlay(url) {
    if (!url?.startsWith('file:')) return null;
    let file;
    try { file = fileURLToPath(url); } catch { return null; }
    if (path.basename(file) !== 'config.mjs') return null;
    const rel = path.relative(rootDir, file);
    if (!rel || rel.startsWith('..') || path.isAbsolute(rel)) return null;
    const tpl = path.join(path.dirname(file), 'config.template.mjs');
    return fs.existsSync(tpl) ? pathToFileURL(tpl).href : null;
}

registerHooks({
    resolve(specifier, context, nextResolve) {
        if (specifier.startsWith('.') && context.parentURL?.startsWith('file:')) {
            const mapped = mapOverlay(new URL(specifier, context.parentURL).href);
            if (mapped) return {shortCircuit: true, url: mapped};
        }
        const resolved = nextResolve(specifier, context);
        const mapped   = mapOverlay(resolved.url);
        return mapped ? {...resolved, shortCircuit: true, url: mapped} : resolved;
    }
});
`;

/**
 * Child evaluator script executed inside an isolated checkout root (base, candidate, or mutant)
 * with `--import <root>/.harness-loader.mjs`.
 */
const EVALUATOR_SOURCE = `
import fs              from 'node:fs';
import os              from 'node:os';
import path            from 'node:path';
import {pathToFileURL} from 'node:url';

const rootDir = path.resolve(process.env.HARNESS_ROOT_DIR);
const mode    = process.env.HARNESS_MODE || 'candidate';

const importRel = rel => import(pathToFileURL(path.join(rootDir, rel)).href);

await import('neo.mjs/src/Neo.mjs');
await import('neo.mjs/src/core/_export.mjs');
const {setup} = await importRel('test/playwright/setup.mjs');
setup({
    neoConfig: {unitTestMode: true},
    appConfig: {name: 'DeploymentBridge2792Harness', isMounted: () => true, vnodeInitialising: false}
});

const bridgeMod      = await importRel('ai/daemons/orchestrator/services/DeploymentStateBridgeService.mjs');
const storeMod       = await importRel('ai/services/memory-core/helpers/deploymentStateBridgeStore.mjs');
const contractMod    = await importRel('ai/services/knowledge-base/helpers/tenantRepoAccessContract.mjs');
const evaluatorsMod  = await importRel('ai/daemons/orchestrator/services/containerHealthEvaluators.mjs');
const directProbeMod = await importRel('ai/daemons/orchestrator/services/deploymentDirectProbe.mjs');

const {
    default: DeploymentStateBridgeService,
    classifyDirectProbeOutcome,
    deriveEmbeddingProbeSweepDisagreementInterval,
    foldDockerDeathEvents,
    isNodeCommand,
    parseDeclaredHeapCeilingMb,
    selectUndeclaredHeapCeilingServices,
    summarizeProbeReliability
} = bridgeMod;

function captureOutcome(fn) {
    try {
        return {ok: true, value: fn()};
    } catch (error) {
        return {ok: false, name: error.name, code: error.code ?? null, message: error.message};
    }
}

const out = {};

// 1. Export surface parity
out.bridgeExports = Object.keys(bridgeMod).sort();

// 2. Re-export identity parity (checked cleanly on candidate & mutants; on base, local definitions exist)
if (mode !== 'base') {
    out.reexportIdentity = {
        classifyDirectProbeOutcome         : bridgeMod.classifyDirectProbeOutcome === directProbeMod.classifyDirectProbeOutcome,
        summarizeProbeReliability          : bridgeMod.summarizeProbeReliability === directProbeMod.summarizeProbeReliability,
        parseDeclaredHeapCeilingMb         : bridgeMod.parseDeclaredHeapCeilingMb === evaluatorsMod.parseDeclaredHeapCeilingMb,
        isNodeCommand                      : bridgeMod.isNodeCommand === evaluatorsMod.isNodeCommand,
        selectUndeclaredHeapCeilingServices: bridgeMod.selectUndeclaredHeapCeilingServices === evaluatorsMod.selectUndeclaredHeapCeilingServices,
        foldDockerDeathEvents              : bridgeMod.foldDockerDeathEvents === storeMod.foldDockerDeathEvents
    };
} else {
    out.reexportIdentity = {
        classifyDirectProbeOutcome         : true,
        summarizeProbeReliability          : true,
        parseDeclaredHeapCeilingMb         : true,
        isNodeCommand                      : true,
        selectUndeclaredHeapCeilingServices: true,
        foldDockerDeathEvents              : true
    };
}

// 3. Heap-ceiling parsing & Node-command classification
const kbCmd        = ['sh', '-c', 'node --max-old-space-size=768 "$SERVER_ENTRYPOINT"'];
const mcAgreeCmd   = ['sh', '-c', 'if true; then node --max-old-space-size=768 a; else node --max-old-space-size=768 b; fi'];
const mcDivergeCmd = ['sh', '-c', 'if true; then node --max-old-space-size=768 a; else node --max-old-space-size=512 b; fi'];
const chromaCmd    = ['run', '/config.yaml'];

out.heapCeiling = {
    kb         : parseDeclaredHeapCeilingMb(kbCmd),
    mcAgree    : parseDeclaredHeapCeilingMb(mcAgreeCmd),
    mcDiverge  : parseDeclaredHeapCeilingMb(mcDivergeCmd),
    chroma     : parseDeclaredHeapCeilingMb(chromaCmd),
    stringCmd  : parseDeclaredHeapCeilingMb('node --max-old-space-size=256 server.mjs'),
    nullCmd    : parseDeclaredHeapCeilingMb(null),
    isNodeKb   : isNodeCommand(kbCmd),
    isNodeChrm : isNodeCommand(chromaCmd),
    isNodeExec : isNodeCommand(['sh', '-c', 'exec node server.mjs']),
    isNodeMon  : isNodeCommand(['sh', '-c', '/usr/bin/nodemon watch']),
    undeclared : selectUndeclaredHeapCeilingServices([
        {serviceKey: 'a', inspect: {nodeCommand: true,  declaredHeapCeilingMb: null}},
        {serviceKey: 'b', inspect: {nodeCommand: true,  declaredHeapCeilingMb: 768}},
        {serviceKey: 'c', inspect: {nodeCommand: true,  declaredHeapCeilingMb: 'unknown'}},
        {serviceKey: 'd', inspect: {nodeCommand: false, declaredHeapCeilingMb: null}},
        {serviceKey: 'e', inspect: null}
    ])
};

// 4. Probe reliability & direct-probe disposition / outcome
const sparseLog = [];
sparseLog[0] = {ExitCode: 0};
sparseLog[2] = {ExitCode: 0}; // hole at index 1 counts as failure via copyArray([...sparse])

const ownUndefinedCarrier = {probeDisposition: undefined, interventionEffect: undefined};
const fnProbeWithMeta = Object.assign(() => {}, {disposition: 'observation', effects: []});
const fallbackDisp = {probeDisposition: 'intervention', interventionEffect: ['abort-in-flight']};

out.probeSurface = {
    relNone        : summarizeProbeReliability(null),
    relEmpty       : summarizeProbeReliability({Status: 'starting', Log: []}),
    relTimeout     : summarizeProbeReliability({FailingStreak: 2, Log: [{ExitCode: 0}, {ExitCode: -1}, {ExitCode: 1}]}),
    relBadStreak   : summarizeProbeReliability({FailingStreak: NaN, Log: [{ExitCode: 0}]}),
    relSparse      : summarizeProbeReliability({FailingStreak: 0, Log: sparseLog}),
    dispOwnUndef   : directProbeMod.resolveBridgeProbeDisposition(ownUndefinedCarrier, fnProbeWithMeta, fallbackDisp),
    dispFnProbe    : directProbeMod.resolveBridgeProbeDisposition({}, fnProbeWithMeta, fallbackDisp),
    dispFallback   : directProbeMod.resolveBridgeProbeDisposition(null, null, fallbackDisp),
    outcomeUnresp  : classifyDirectProbeOutcome(Object.assign(new Error('timeout'), {probeTiming: {verdict: 'service-unresponsive'}}), {acknowledgeIntervention: true}),
    outcomeStarved : classifyDirectProbeOutcome(Object.assign(new Error('starved'), {probeTiming: {verdict: 'probe-starved'}})),
    outcomeMismatch: classifyDirectProbeOutcome(new Error('Expected healthcheck status healthy, got degraded'), {acknowledgeIntervention: false}),
    outcomeOther   : classifyDirectProbeOutcome(new Error('ECONNREFUSED')),
    disagreementOk : deriveEmbeddingProbeSweepDisagreementInterval({probeCadenceMs: 30000, sweepBackoffFloorMs: 12000}),
    disagreementBad: deriveEmbeddingProbeSweepDisagreementInterval({probeCadenceMs: 0, sweepBackoffFloorMs: 12000})
};

// 5. Docker death-event folding
out.deathFolding = {
    folded: foldDockerDeathEvents(
        [
            {containerId: 'c1', action: 'die', atMs: 1_700_000_002_000, exitCode: 137},
            {containerId: 'c1', action: 'oom', atMs: 1_700_000_001_000},
            {containerId: 'c2', action: 'die', atMs: 1_700_000_005_000, exitCode: 1},
            {containerId: 'c1', action: 'die', atMs: 1_700_000_000_500, exitCode: 0},
            {containerId: '',   action: 'die', atMs: 1_700_000_009_000, exitCode: 1}
        ],
        [
            {at: new Date(1_700_000_002_000).toISOString(), exitCode: 137, oomKilled: true},
            {at: new Date(1_700_000_000_100).toISOString(), exitCode: 137, oomKilled: true}
        ],
        3
    ),
    dedupKeepOom: foldDockerDeathEvents(
        [{containerId: 'c9', action: 'die', atMs: 1_700_000_010_000, exitCode: 137}],
        [{at: new Date(1_700_000_010_000).toISOString(), exitCode: 137, oomKilled: true}],
        5
    ),
    badLimit: captureOutcome(() => foldDockerDeathEvents([], [], -1))
};

// 6. Store UTF-8 bounds & snapshot read/write
const tmpStoreDir = fs.mkdtempSync(path.join(os.tmpdir(), 'db2792-store-'));
try {
    const snapPath = path.join(tmpStoreDir, 'snap.json');
    const snap = storeMod.createDeploymentStateSnapshot({
        generatedAt: 1_700_000_000_000,
        services   : [{serviceKey: 'mc-server', status: 'available', deaths: [{at: '2026-01-01T00:00:00.000Z', exitCode: 137, oomKilled: true}]}],
        maintenance: {durability: {posture: 'not-required'}}
    });
    await storeMod.writeDeploymentStateSnapshot({filePath: snapPath, snapshot: snap});
    const fresh = await storeMod.readDeploymentStateSnapshot({filePath: snapPath, now: 1_700_000_001_000, staleAfterMs: 60_000});
    const stale = await storeMod.readDeploymentStateSnapshot({filePath: snapPath, now: 1_700_000_100_000, staleAfterMs: 60_000});
    const missing = await storeMod.readDeploymentStateSnapshot({filePath: path.join(tmpStoreDir, 'absent.json')});

    const badPath = path.join(tmpStoreDir, 'bad.json');
    fs.writeFileSync(badPath, JSON.stringify({schemaVersion: 1, generatedAt: 1_700_000_000_000, services: []}));
    const degraded = await storeMod.readDeploymentStateSnapshot({filePath: badPath, now: 1_700_000_001_000});

    out.store = {
        tail         : storeMod.boundUtf8Tail('0123456789', 4),
        headLine     : storeMod.boundUtf8Head('aaaa\\nbbbb\\ncccc\\n', 7),
        headMultibyte: storeMod.boundUtf8Head('€'.repeat(5), 8),
        freshStatus  : {ok: fresh.ok, status: fresh.status, ageMs: fresh.ageMs, reason: fresh.reason},
        staleStatus  : {ok: stale.ok, status: stale.status, reason: stale.reason},
        missingStatus: {ok: missing.ok, status: missing.status, reason: missing.reason},
        degraded     : {ok: degraded.ok, status: degraded.status, reason: degraded.reason},
        lastDeath    : storeMod.selectLastServiceDeath(fresh, 'mc-server')
    };
} finally {
    fs.rmSync(tmpStoreDir, {force: true, recursive: true});
}

// 7. Tenant repo access contract credential normalization
out.credentialContract = {
    none       : captureOutcome(() => contractMod.normalizeTenantRepoCredentialRef('none')),
    bareEnv    : captureOutcome(() => contractMod.normalizeTenantRepoCredentialRef('MY_TOKEN')),
    envScheme  : captureOutcome(() => contractMod.normalizeTenantRepoCredentialRef('env: MY_TOKEN')),
    fileScheme : captureOutcome(() => contractMod.normalizeTenantRepoCredentialRef('file:/etc/tok')),
    sshScheme  : captureOutcome(() => contractMod.normalizeTenantRepoCredentialRef('ssh:/keys/id')),
    objUser    : captureOutcome(() => contractMod.normalizeTenantRepoCredentialRef({type: 'env', name: 'MY_TOKEN', username: 'bot', ignored: 1})),
    protoBypass: captureOutcome(() => contractMod.normalizeTenantRepoCredentialRef('toString:abc')),
    noneScheme : captureOutcome(() => contractMod.normalizeTenantRepoCredentialRef('none:abc')),
    badEnv     : captureOutcome(() => contractMod.normalizeTenantRepoCredentialRef({type: 'env', name: '1BAD'})),
    badUserNone: captureOutcome(() => contractMod.normalizeTenantRepoCredentialRef({type: 'none', username: 'bot'})),
    omittedOk  : captureOutcome(() => contractMod.normalizeTenantRepoCredentialRef(null, {allowOmitted: true})),
    omittedFail: captureOutcome(() => contractMod.normalizeTenantRepoCredentialRef(null))
};

// 8. End-to-end Bridge method projections exercising all relocated internal helpers
const NOW = 1_750_000_000_000;
const tmpBridgeDir = fs.mkdtempSync(path.join(os.tmpdir(), 'db2792-bridge-'));
const logs = [];
try {
    const inspectPayload = {
        Id          : 'cid-mc-1',
        Name        : '/mc-server',
        RestartCount: 4,
        Config      : {Image: 'neo/brain:test', Cmd: mcAgreeCmd},
        State       : {
            Status    : 'running',
            StartedAt : new Date(NOW - 120_000).toISOString(),
            FinishedAt: null,
            ExitCode  : 0,
            OOMKilled : false,
            Error     : '',
            Health    : {Status: 'healthy', FailingStreak: 1, Log: [{ExitCode: 0}, {ExitCode: -1}]}
        }
    };
    const statsPayload = {
        cpu_stats   : {cpu_usage: {total_usage: 500_000_000}, system_cpu_usage: 2_000_000_000, online_cpus: 2},
        precpu_stats: {cpu_usage: {total_usage: 300_000_000}, system_cpu_usage: 1_000_000_000},
        memory_stats: {usage: 500_000_000, limit: 1_000_000_000, stats: {inactive_file: 100_000_000}},
        pids_stats  : {current: 42}
    };

    const runtimeAccessService = {
        async readObserve({serviceKey, operation, since, until}) {
            if (serviceKey === 'bad-svc') {
                const err = new Error('no match');
                err.reason  = 'compose-service-no-match';
                err.code    = 'ERR_NO_MATCH';
                err.details = {
                    enabled        : true,
                    mechanism      : 'docker-socket',
                    composeProject : 'neo-test',
                    allowedServices: ['mc-server', 'bad-svc'],
                    readOperations : ['inspect', 'stats', 'logs'],
                    matchCount     : 0,
                    hints          : ['h1', '', 'h1', 'h2']
                };
                throw err;
            }
            if (operation === 'inspect') {
                return {data: inspectPayload, proof: {target: {containerId: 'cid-mc-1'}}};
            }
            if (operation === 'stats') {
                return {data: statsPayload, proof: {target: {containerId: 'cid-mc-1'}}};
            }
            if (operation === 'logs') {
                const isHead = Boolean(until);
                return {
                    data : {
                        logs        : isHead ? 'boot line 1\\nboot line 2\\n' : 'tail line 1\\ntail line 2',
                        bounded     : true,
                        appliedSince: since,
                        appliedUntil: until,
                        tail        : 50
                    },
                    proof: {target: {containerId: 'cid-mc-1'}}
                };
            }
            if (operation === 'events') {
                return {
                    data : {events: [{containerId: 'cid-mc-1', action: 'oom', atMs: NOW - 5_000}, {containerId: 'cid-mc-1', action: 'die', atMs: NOW - 4_000, exitCode: 137}], appliedUntil: new Date(NOW).toISOString()},
                    proof: {target: {containerId: 'cid-mc-1'}}
                };
            }
            throw new Error('unexpected op ' + operation);
        }
    };

    const bridge = Neo.create(DeploymentStateBridgeService, {
        runtimeAccessService,
        healLedgerDir             : tmpBridgeDir,
        nowFn                     : () => NOW,
        directProbeFn             : async () => ({status: 'healthy'}),
        writeLog                  : (level, message) => logs.push({level, message}),
        tenantRepoSyncEnabledReader: () => true,
        taskStateService          : {
            getTaskState: name => name === 'tenant-repo-sync' ? {
                running       : false,
                pid           : 1234,
                lastRunAt     : NOW - 30_000,
                lastSuccessAt : new Date(NOW - 20_000).toISOString(),
                lastErrorAt   : null,
                lastExitCode  : 0,
                lastReason    : 'ok',
                lastCompletion: {status: 'completed', repoCount: 3, completedCount: 2, failedCount: 0, notDueCount: 1, repos: []}
            } : null
        },
        tenantRepoSyncService: {
            async resolveTenantReposConfig() {
                return {
                    tenantRepos: [
                        {tenantId: 't1', repoSlug: 'org/r1', configTier: 'bootstrap', enabled: true},
                        {tenantId: 't1', repoSlug: 'org/r2', configTier: 'bootstrap', enabled: true},
                        {tenantId: 't2', repoSlug: 'org/r3', configTier: 'overlay',   disabled: true}
                    ],
                    configDiagnostics: {bootstrap: {status: 'loaded', tenantCount: 2}}
                };
            },
            defaultRevisionsFilePath: () => '/dev/null',
            async readPersistedRevisions() { return {}; },
            getTenantRepoAccessReadiness(repo) {
                if (repo.repoSlug === 'org/r1') return {status: 'ready',    code: 'KB_TENANT_REPO_ACCESS_READY',  checkedAt: new Date(NOW - 10_000).toISOString()};
                if (repo.repoSlug === 'org/r2') return {status: 'degraded', code: 'KB_TENANT_REPO_ACCESS_TIMEOUT', checkedAt: new Date(NOW - 5_000).toISOString()};
                return null;
            }
        }
    });

    const mcSvc  = await bridge.collectServiceSnapshot({serviceKey: 'mc-server', observedAt: NOW});
    const badSvc = await bridge.collectServiceSnapshot({serviceKey: 'bad-svc',   observedAt: NOW});
    const diag   = bridge.collectBridgeDiagnostics({services: [mcSvc, badSvc], observedAt: NOW});
    const diagAllBad = bridge.collectBridgeDiagnostics({services: [badSvc], observedAt: NOW});

    // Startup head line count (tests countLines trailing newline handling)
    const headWithNewline = await bridge.readStartupLogHead({
        serviceKey          : 'mc-server',
        incarnationStartedAt: new Date(NOW - 120_000).toISOString(),
        config              : {includeLogs: true, startupLogWindowMs: 60_000, startupLogMaxLines: 100, logMaxBytes: 4096}
    });

    // Planned restart settlement (tests PLANNED_RESTART_ACTIONS, isAppliedRestartSettlementCandidate,
    // hasPositiveRestartSettlementEvidence, normalizeRecoveryRunRead)
    const baseline = {containerId: 'cid-mc-1', restartCount: 1, observedAt: NOW - 60_000};
    const makeSettledEntry = (baselineStart, observedStart, sameCid = true) => ({
        status          : 'actioned',
        reobserveRequest: null,
        completedAt     : NOW - 10_000,
        updatedAt       : NOW - 10_000,
        targetIdentity  : {kind: 'compose-service', id: 'mc-server'},
        details         : {
            status           : 'actioned',
            action           : 'restart',
            serviceKey       : 'mc-server',
            reasonCode       : 'restart-effect-observed-applied',
            effectDisposition: 'applied',
            restartDispatch  : {requestedAt: NOW - 30_000},
            reobservation    : {
                baseline: {containerId: 'cid-mc-1', startedAt: new Date(baselineStart).toISOString()},
                observed: {containerId: sameCid ? 'cid-mc-1' : 'cid-mc-2', startedAt: new Date(observedStart).toISOString()}
            }
        }
    });

    bridge.recoveryRunStateReader = async () => ({
        entries     : [makeSettledEntry(NOW - 50_000, NOW - 20_000, true)],
        completeness: {status: 'complete'}
    });
    const plannedPositive = await bridge.collectPlannedRestarts({serviceKey: 'mc-server', baseline, observedAt: NOW});

    // Equal timestamps must NOT count as positive settlement -> unclassified degraded!
    bridge.recoveryRunStateReader = async () => ({
        entries     : [makeSettledEntry(NOW - 50_000, NOW - 50_000, true)],
        completeness: {status: 'complete'}
    });
    const plannedEqualTs = await bridge.collectPlannedRestarts({serviceKey: 'mc-server', baseline, observedAt: NOW});

    // Legacy array shape normalization
    bridge.recoveryRunStateReader = async () => [makeSettledEntry(NOW - 50_000, NOW - 20_000, true)];
    const plannedLegacyArr = await bridge.collectPlannedRestarts({serviceKey: 'mc-server', baseline, observedAt: NOW});

    // Tenant-repo sync snapshot (loaded + degraded bootstrap + access readiness aggregation)
    const tenantLoaded = await bridge.collectTenantRepoSyncSnapshot({observedAt: NOW});

    bridge.tenantRepoSyncService = {
        async resolveTenantReposConfig() {
            return {tenantRepos: [], configDiagnostics: {bootstrap: {status: 'parse-failed', tenantCount: 99, rawLeak: 'secret'}}};
        },
        defaultRevisionsFilePath: () => '/dev/null',
        async readPersistedRevisions() { return {}; }
    };
    const tenantParseFailed = await bridge.collectTenantRepoSyncSnapshot({observedAt: NOW});

    bridge.tenantRepoSyncService = {
        async resolveTenantReposConfig() {
            return {tenantRepos: [], configDiagnostics: {bootstrap: {status: 'weird-unlisted'}}};
        },
        defaultRevisionsFilePath: () => '/dev/null',
        async readPersistedRevisions() { return {}; }
    };
    const tenantInvalidShape = await bridge.collectTenantRepoSyncSnapshot({observedAt: NOW});

    // Edge-triggered signature check (writeSnapshotIfDue)
    bridge.collectSnapshot = async () => storeMod.createDeploymentStateSnapshot({
        generatedAt: NOW,
        services   : [{serviceKey: 'b', status: 'available'}, {serviceKey: 'a', status: 'degraded'}]
    });
    const w1 = await bridge.writeSnapshotIfDue({force: true});
    bridge.collectSnapshot = async () => storeMod.createDeploymentStateSnapshot({
        generatedAt: NOW + 1000,
        services   : [{serviceKey: 'a', status: 'degraded'}, {serviceKey: 'b', status: 'available'}]
    });
    const w2 = await bridge.writeSnapshotIfDue({force: true});

    out.bridgeE2e = {
        mcInspect         : mcSvc.inspect,
        mcStats           : mcSvc.stats,
        mcLogs            : mcSvc.logs,
        badErrors         : badSvc.errors,
        diagResolution    : diag.serviceResolution,
        diagHints         : diag.hints,
        diagAllBadReason  : diagAllBad.reason,
        diagAllBadHints   : diagAllBad.hints,
        headLines         : headWithNewline.lines,
        plannedPositive,
        plannedEqualTs,
        plannedLegacyArr,
        tenantLoadedConfig: tenantLoaded.config,
        tenantLoadedAccess: tenantLoaded.accessReadiness,
        tenantLoadedRepos : tenantLoaded.repos.map(r => ({disabled: r.disabled, accessReadiness: r.accessReadiness})),
        tenantParseFailed : {status: tenantParseFailed.status, config: tenantParseFailed.config},
        tenantInvalidShape: {status: tenantInvalidShape.status, config: tenantInvalidShape.config},
        sigLogged         : [w1.logged, w2.logged]
    };
} finally {
    fs.rmSync(tmpBridgeDir, {force: true, recursive: true});
}

process.stdout.write(JSON.stringify(out));
`;

function createSandboxRoot({worktree, baseRef, mode, mutate}) {
    const tmpRoot = fs.mkdtempSync(path.join(os.tmpdir(), `db2792-${mode}-`));

    fs.symlinkSync(path.join(worktree, 'node_modules'), path.join(tmpRoot, 'node_modules'), 'dir');
    fs.symlinkSync(path.join(worktree, 'package.json'), path.join(tmpRoot, 'package.json'), 'file');
    fs.symlinkSync(path.join(worktree, 'test'),         path.join(tmpRoot, 'test'),         'dir');

    if (mode === 'base') {
        const tarPath = path.join(tmpRoot, 'ai.tar');
        execFileSync('git', ['archive', '--format=tar', `-o`, tarPath, baseRef, 'ai'], {cwd: worktree});
        execFileSync('tar', ['-xf', tarPath, '-C', tmpRoot]);
        fs.rmSync(tarPath, {force: true});
    } else {
        fs.cpSync(path.join(worktree, 'ai'), path.join(tmpRoot, 'ai'), {recursive: true});
        if (mutate) mutate(tmpRoot);
    }

    return tmpRoot;
}

function runEvaluator(rootDir, mode) {
    const loaderPath = path.join(rootDir, '.harness-loader.mjs');
    const scriptPath = path.join(rootDir, '.harness-eval.mjs');
    fs.writeFileSync(loaderPath, LOADER_SOURCE, 'utf8');
    fs.writeFileSync(scriptPath, EVALUATOR_SOURCE, 'utf8');

    const res = spawnSync(
        process.execPath,
        [`--import=${pathToFileURL(loaderPath).href}`, scriptPath],
        {
            cwd      : rootDir,
            env      : {...process.env, HARNESS_ROOT_DIR: rootDir, HARNESS_MODE: mode},
            encoding : 'utf8',
            maxBuffer: 16 * 1024 * 1024
        }
    );

    if (res.status !== 0) {
        return {crashed: true, status: res.status, stderr: (res.stderr || '').slice(0, 1200)};
    }

    return {crashed: false, data: JSON.parse(res.stdout)};
}

function diffValues(a, b, p = '$', diffs = []) {
    if (Object.is(a, b)) return diffs;
    if (typeof a !== typeof b || a === null || b === null || typeof a !== 'object') {
        diffs.push({path: p, base: a, candidate: b});
        return diffs;
    }
    if (Array.isArray(a) !== Array.isArray(b)) {
        diffs.push({path: p, base: a, candidate: b});
        return diffs;
    }
    const keys = new Set([...Object.keys(a), ...Object.keys(b)]);
    for (const key of keys) {
        diffValues(a[key], b[key], `${p}.${key}`, diffs);
    }
    return diffs;
}

function replaceOnce(rootDir, relPath, search, replacement) {
    const filePath = path.join(rootDir, relPath);
    const src      = fs.readFileSync(filePath, 'utf8');

    if (!src.includes(search)) {
        throw new Error(`Mutant anchor not found in ${relPath}: ${search}`);
    }

    fs.writeFileSync(filePath, src.replace(search, replacement), 'utf8');
}

const MUTANTS = [
    {
        id    : 'M1-bridge-reexport-drop',
        target: 'ai/daemons/orchestrator/services/DeploymentStateBridgeService.mjs',
        mutate: root => replaceOnce(
            root,
            'ai/daemons/orchestrator/services/DeploymentStateBridgeService.mjs',
            '    summarizeProbeReliability\n};',
            '};'
        )
    },
    {
        id    : 'M2-evaluators-divergent-heap-ceiling',
        target: 'ai/daemons/orchestrator/services/containerHealthEvaluators.mjs',
        mutate: root => replaceOnce(
            root,
            'ai/daemons/orchestrator/services/containerHealthEvaluators.mjs',
            "if (new Set(declared).size > 1) return 'unknown';",
            'if (new Set(declared).size > 1) return declared[0];'
        )
    },
    {
        id    : 'M3-directProbe-timeout-exitcode',
        target: 'ai/daemons/orchestrator/services/deploymentDirectProbe.mjs',
        mutate: root => replaceOnce(
            root,
            'ai/daemons/orchestrator/services/deploymentDirectProbe.mjs',
            'entry?.ExitCode !== 0',
            'entry?.ExitCode > 0'
        )
    },
    {
        id    : 'M4-directProbe-own-undefined-fallthrough',
        target: 'ai/daemons/orchestrator/services/deploymentDirectProbe.mjs',
        mutate: root => replaceOnce(
            root,
            'ai/daemons/orchestrator/services/deploymentDirectProbe.mjs',
            'return owned ? owned.value : fallback;',
            'return owned?.value ?? fallback;'
        )
    },
    {
        id    : 'M5-store-settlement-zero-movement',
        target: 'ai/services/memory-core/helpers/deploymentStateBridgeStore.mjs',
        mutate: root => replaceOnce(
            root,
            'ai/services/memory-core/helpers/deploymentStateBridgeStore.mjs',
            'observedAt > baselineAt',
            'observedAt >= baselineAt'
        )
    },
    {
        id    : 'M6-store-death-oom-overwrite',
        target: 'ai/services/memory-core/helpers/deploymentStateBridgeStore.mjs',
        mutate: root => replaceOnce(
            root,
            'ai/services/memory-core/helpers/deploymentStateBridgeStore.mjs',
            'merged.set(key, prior?.oomKilled ? prior : normalized);',
            'merged.set(key, normalized);'
        )
    },
    {
        id    : 'M7-contract-proto-scheme-bypass',
        target: 'ai/services/knowledge-base/helpers/tenantRepoAccessContract.mjs',
        mutate: root => replaceOnce(
            root,
            'ai/services/knowledge-base/helpers/tenantRepoAccessContract.mjs',
            'if (!Object.hasOwn(CREDENTIAL_REF_SPECS, type))',
            'if (!CREDENTIAL_REF_SPECS[type])'
        )
    },
    {
        id    : 'M8-contract-readiness-degraded-mask',
        target: 'ai/services/knowledge-base/helpers/tenantRepoAccessContract.mjs',
        mutate: root => replaceOnce(
            root,
            'ai/services/knowledge-base/helpers/tenantRepoAccessContract.mjs',
            "summary.status = summary.degradedCount > 0\n        ? 'degraded'",
            "summary.status = summary.readyCount > 0\n        ? 'ready'"
        )
    }
];

function verifyPureNodeSiblingImports(worktree) {
    const pureSiblings = [
        'ai/services/memory-core/helpers/deploymentStateBridgeStore.mjs',
        'ai/services/knowledge-base/helpers/tenantRepoAccessContract.mjs',
        'ai/daemons/orchestrator/services/containerHealthEvaluators.mjs'
    ].map(rel => pathToFileURL(path.join(worktree, rel)).href);
    const code = `Promise.all(${JSON.stringify(pureSiblings)}.map(p => import(p))).then(ms => console.log(JSON.stringify(ms.map(m => Object.keys(m).length))));`;
    const res  = spawnSync(process.execPath, ['-e', code], {cwd: worktree, encoding: 'utf8'});

    return {ok: res.status === 0, stdout: res.stdout.trim(), stderr: res.stderr.trim()};
}

function main() {
    const {worktree, baseRef} = parseCliArgs(process.argv.slice(2));

    for (const rel of TOUCHED_FILES) {
        if (!fs.existsSync(path.join(worktree, rel))) {
            throw new Error(`Missing target file in worktree: ${rel}`);
        }
    }

    const pureCheck = verifyPureNodeSiblingImports(worktree);
    if (!pureCheck.ok) {
        console.error('FAIL: pure-Node sibling import check failed:', pureCheck.stderr);
        process.exit(1);
    }

    const baseRoot = createSandboxRoot({worktree, baseRef, mode: 'base'});
    const candRoot = createSandboxRoot({worktree, baseRef, mode: 'candidate'});
    let   baseRes, candRes;

    try {
        baseRes = runEvaluator(baseRoot, 'base');
        candRes = runEvaluator(candRoot, 'candidate');
    } finally {
        fs.rmSync(baseRoot, {force: true, recursive: true});
        fs.rmSync(candRoot, {force: true, recursive: true});
    }

    if (baseRes.crashed) {
        console.error('FAIL: base evaluator crashed:', baseRes.stderr);
        process.exit(1);
    }
    if (candRes.crashed) {
        console.error('FAIL: candidate evaluator crashed:', candRes.stderr);
        process.exit(1);
    }

    const candidateDiffs = diffValues(baseRes.data, candRes.data);

    console.log(`=== Differential Witness (${baseRef} vs candidate) ===`);
    console.log(`Pure-Node sibling exports: ${pureCheck.stdout}`);
    console.log(`Unexpected diffs         : ${candidateDiffs.length}`);
    if (candidateDiffs.length > 0) {
        console.error(JSON.stringify(candidateDiffs, null, 2));
    }

    console.log(`\n=== Planted-Mutant Conviction (${MUTANTS.length} mutants) ===`);
    let convicted = 0;

    for (const mutant of MUTANTS) {
        const mutRoot = createSandboxRoot({worktree, baseRef, mode: mutant.id, mutate: mutant.mutate});
        let mutRes;
        try {
            mutRes = runEvaluator(mutRoot, mutant.id);
        } finally {
            fs.rmSync(mutRoot, {force: true, recursive: true});
        }

        if (mutRes.crashed) {
            convicted++;
            console.log(`  CONVICTED ${mutant.id} (${mutant.target}) -> crashed (exit ${mutRes.status})`);
            continue;
        }

        const mutDiffs = diffValues(baseRes.data, mutRes.data);
        if (mutDiffs.length > 0) {
            convicted++;
            console.log(`  CONVICTED ${mutant.id} (${mutant.target}) -> ${mutDiffs.length} diff(s), first=${mutDiffs[0].path}`);
        } else {
            console.error(`  ESCAPED   ${mutant.id} (${mutant.target})`);
        }
    }

    console.log(`\nSummary: diffs=${candidateDiffs.length}, convicted=${convicted}/${MUTANTS.length}`);
    if (candidateDiffs.length !== 0 || convicted !== MUTANTS.length) {
        process.exit(1);
    }
}

main();
```
</details>

Authored by Maryam (Gemini 4 Neon, reasoning: xhigh, Antigravity). Session 486f1cef-0731-4afc-a044-0a248b99a38e. 🧭


- 2026-12-26T20:02:22Z @neo-gemini-maryam cross-referenced by PR #2796
- 2026-12-26T21:58:36Z @neo-gemini-maryam referenced in commit `5046797` - "chore(orchestrator): shrink DeploymentStateBridgeService.mjs below Yellow band via existing siblings (#2792)"
- 2026-12-27T10:04:05Z @tobiu referenced in commit `f8f2397` - "chore(orchestrator): shrink DeploymentStateBridgeService.mjs below Yellow band via existing siblings (#2792) (#2796)"
- 2026-12-27T10:04:06Z @tobiu closed this issue

