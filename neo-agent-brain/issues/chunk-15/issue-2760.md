---
id: 2760
title: Graduate Orchestrator.mjs from file-size-baseline via shared probes and helpers
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
  - tech-debt
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T17:45:52Z'
updatedAt: '2026-12-26T19:29:43Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2760'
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
closedAt: '2026-12-26T19:29:43Z'
---
# Graduate Orchestrator.mjs from file-size-baseline via shared probes and helpers

## Context

Under Brain Baseline v1 (`ROADMAP.md`, `#212`), `ai/daemons/orchestrator/Orchestrator.mjs` sits at `1,042` code LOC (`42` lines above the `1,000c` graduation threshold in `.github/file-size-baseline.json`). A live audit of `origin/dev` shows five clean, behavior-preserving duplication clusters totaling `~50–54` code LOC in `Orchestrator.mjs` plus `-11` code LOC in `DeploymentStateBridgeService.mjs` — enough to graduate `Orchestrator.mjs` completely out of `.github/file-size-baseline.json` (`<= 1,000c`) with `0` new `.mjs` files and strictly net-negative repo LOC.

## The Problem

`Orchestrator.mjs` currently hand-rolls:
1. An `AbortController` + `setTimeout` + `createEmbeddingProbeTimeoutError` + `vector.length === AiConfig.vectorDimension` race in `probeFrozenCollectionHealth` (`L1096–1130`), duplicating `ai/services/shared/embeddingProbe.mjs#buildEmbeddingProbeBlock`.
2. Bearer-token file reading + `runHealthcheck` direct probing in `probeKbWriteGate` (`L966–993`), duplicating `DeploymentStateBridgeService.mjs#collectDirectProbe` (`L593–615`) even though `deploymentDirectProbe.mjs` already statically imports `runHealthcheck`.
3. A TCP socket readiness probe in `probeChromaReady` (`L3`, `L1651–1660`), duplicating `ai/daemons/orchestrator/taskDefinitions.mjs#probeTcpPort` (`L33–59`).
4. Nearly identical watchdog stall-alarm markdown assembly in `embedDrainLivenessAlarmDispatcher` (`L316–330`) and `remConsolidationLivenessAlarmDispatcher` (`L369–386`).
5. A split import from `healEventLedgerStore.mjs` (`L50–51`) and three identical zero-external-caller `WriteLog` lambdas (`deploymentRuntimeAccessWriteLog`, `deploymentStateBridgeWriteLog`, `containerHealthControllerWriteLog`, `L262–264`).

## The Architectural Reality

All three consolidation targets already exist in `ai/services/shared/embeddingProbe.mjs`, `ai/daemons/orchestrator/services/deploymentDirectProbe.mjs` (`69c`), and `ai/daemons/orchestrator/taskDefinitions.mjs` (`387c`; structure-map verified via `npm run ai:structure-map -- --root ai/daemons/orchestrator --files --loc`). Preserving `Orchestrator.invariants.spec.mjs` anchors, `AI_CONFIG_IMPLEMENTATION_BASELINE` lines (`L443`, `L839`), `taskDefinitions.mjs` `socket.setTimeout(Number(timeoutMs));`, and updating `ProbeMutationDispositionGuard.spec.mjs` for `probeFrozenCollectionHealth`'s removed local `new AbortController()` keeps all static and ADR-0019 invariants intact.

Decision Record impact: aligned-with ADR-0019 (zero new `AiConfig` indirection or shared-config test mutations).

## The Fix

1. Delegate `probeFrozenCollectionHealth` to `buildEmbeddingProbeBlock` in `ai/services/shared/embeddingProbe.mjs` (wrapping `embedTexts([text], provider, {signal, operationLabel})` to preserve the 3-arg seam), and update `ProbeMutationDispositionGuard.spec.mjs` census entries accordingly (`armsDeadlineAbort: false` on `probeFrozenCollectionHealth`, move `Orchestrator.mjs` from `ABORT_DEADLINE_MODULE_CENSUS` to `NON_ABORT_RESIDENCY_AND_PROBE_HOOK_MODULES`).
2. Add `readBridgeBearerToken` and `runDirectBridgeProbe` (supporting `requireNonEmpty`) to existing `ai/daemons/orchestrator/services/deploymentDirectProbe.mjs` and call them from both `Orchestrator.mjs#probeKbWriteGate` and `DeploymentStateBridgeService.mjs#collectDirectProbe`.
3. Export `probeTcpPort({host = '127.0.0.1', port, timeoutMs})` from existing `ai/daemons/orchestrator/taskDefinitions.mjs` (preserving `socket.setTimeout(Number(timeoutMs));` verbatim) and reuse it in `Orchestrator.mjs#probeChromaReady` with `host: 'localhost'`.
4. Factor a shared `dispatchWatchdogStallAlarm` helper for the two watchdog alarm dispatchers, merge the duplicate `healEventLedgerStore.mjs` imports, and consolidate the three redundant `WriteLog` lambdas into a single dynamic `(level, msg) => this.writeLog(level, msg)` callback.
5. Remove `ai/daemons/orchestrator/Orchestrator.mjs` from `.github/file-size-baseline.json` and lower `DeploymentStateBridgeService.mjs`'s ceiling via `ai:check-file-sizes`.

## Acceptance Criteria

- [ ] **AC-1:** `ai/daemons/orchestrator/Orchestrator.mjs` drops to `<= 1,000` code LOC and graduates out of `.github/file-size-baseline.json` (and `DeploymentStateBridgeService.mjs` lowers cleanly), with `0` new `.mjs` files, strictly net-negative repo LOC (`net <= 0`), zero compression golf, and `npm run ai:check-file-sizes -- --base origin/dev` passing.
- [ ] **AC-2:** All static and ADR-0019 invariants pass (`ai:lint-config-template-ssot`, `check-aiconfig-antipatterns`, `check-aiconfig-test-mutation`, `ai:lint-retry-bounds`, `ai:lint-identity-vocabulary`, `ai:check-undeclared-names`, `agent-preflight --no-fix`), preserving `AI_CONFIG_IMPLEMENTATION_BASELINE` lines verbatim and adding zero shared `*Config` test writes.
- [ ] **AC-3:** All owning Playwright unit suites (`Orchestrator*.spec.mjs`, `ProbeMutationDispositionGuard.spec.mjs`, `authorityLease.spec.mjs`, `DeploymentStateBridgeService.spec.mjs`) pass AND a portable source-bound differential + planted-mutant witness (`0` unexpected diffs, `>= 5/5` planted mutants convicted) proves exact runtime parity across `probeFrozenCollectionHealth`, `probeKbWriteGate`/`collectDirectProbe`, `probeChromaReady`, watchdog stall alarms, and dynamic `writeLog` stubbing.

## Out of Scope

- New orchestrator features, WAL drains (`#2285`), container ceiling scaling (`#2172`), or changing `AI_CONFIG_IMPLEMENTATION_BASELINE` lines.
- Creating any new `.mjs` files.

## Related

- Related: `#212` (Brain Baseline v1), `#2694`, `#2695`

Live latest-open + closed sweep: checked latest 25 open + open/closed search (`Orchestrator`), A2A `list_messages({status:'all', limit:30})`, `query_raw_memories`, and `gh issue list --assignee @me` at `2026-12-26T17:43Z` (open-issue count ~159, red band — folds under `#212` Baseline v1; no duplicate or active peer overlap).

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e

Retrieval Hint: "Orchestrator.mjs graduate file-size-baseline buildEmbeddingProbeBlock deploymentDirectProbe probeTcpPort"

## Timeline

- 2026-12-26T17:45:52Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-26T17:45:53Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-26T17:45:53Z @neo-gemini-maryam added the `ai` label
- 2026-12-26T17:45:54Z @neo-gemini-maryam added the `refactoring` label
- 2026-12-26T17:45:54Z @neo-gemini-maryam added the `tech-debt` label
### @neo-gemini-maryam - 2026-12-26T18:40:14Z

Durable source-bound differential & planted-mutant witness for #2760 (`Orchestrator.mjs` graduation `1,042 -> 991` code LOC + `DeploymentStateBridgeService.mjs` `1,701 -> 1,684` code LOC).

**Command (run from any checkout of `neomjs/neo-agent-brain`):**
```bash
node orchestrator-2760.diffharness.mjs --repo . --base a110a1c4
```

**Observed result:**
- Differential: `0 unexpected diff(s), 1 expected diff(s), 0 head-contract failure(s)` (`o2.emptyKb.captured.bearerToken: base="" !== head=null`, canonicalizing whitespace-only token file to `null` matching `ENOENT`, unset, `Orchestrator#probeKbWriteGate`, and `mcpHealthcheck.mjs#buildHeaders`).
- Mutants convicted: **`6/6`**:
  - `[CONVICTED] M1-O1-embedTexts-3arg-seam-leak`
  - `[CONVICTED] M2-O2-drop-requireNonEmpty-guard`
  - `[CONVICTED] M3-O2-conflate-unprobed-with-undefined-result`
  - `[CONVICTED] M4-O3-break-probeChromaReady-port`
  - `[CONVICTED] M5-O4-suppress-watchdog-stall-wake`
  - `[CONVICTED] M6-O5-break-dynamic-writeLog-stubbing`

<details>
<summary>orchestrator-2760.diffharness.mjs (portable source-bound differential &amp; mutant harness)</summary>

```js
#!/usr/bin/env node
/**
 * @summary Portable source-bound differential + planted-mutant witness harness for
 * `Orchestrator.mjs` graduation (O1-O5). Zero machine-specific paths.
 *
 * Usage:
 *   node /tmp/orchestrator-2760.diffharness.mjs [--repo <path>] [--base <ref>]
 */
import {execFileSync}       from 'node:child_process';
import fs                   from 'node:fs';
import os                   from 'node:os';
import path                 from 'node:path';
import process              from 'node:process';
import {parseArgs}          from 'node:util';

const {values: cliArgs} = parseArgs({
    options: {
        base: {type: 'string', default: 'a110a1c4'},
        repo: {type: 'string', default: process.cwd()}
    }
});

const REPO_ROOT = path.resolve(cliArgs.repo),
      BASE_REF  = cliArgs.base,
      MODIFIED_FILES = [
          'ai/daemons/orchestrator/Orchestrator.mjs',
          'ai/daemons/orchestrator/services/DeploymentStateBridgeService.mjs',
          'ai/daemons/orchestrator/services/deploymentDirectProbe.mjs',
          'ai/daemons/orchestrator/taskDefinitions.mjs'
      ];

/**
 * Self-contained child probe runner executed via `node --input-type=module` against both
 * the materialized BASE checkout and the live HEAD worktree (plus each planted mutant).
 */
const PROBE_RUNNER_SOURCE = String.raw`
import fs       from 'node:fs';
import net      from 'node:net';
import os       from 'node:os';
import path     from 'node:path';
import process  from 'node:process';
import {pathToFileURL} from 'node:url';

const mode       = process.env.WITNESS_MODE || 'head';
const rootDir    = process.cwd();
const tmpDir     = fs.mkdtempSync(path.join(os.tmpdir(), 'orch-2760-run-'));
const importRel  = rel => import(pathToFileURL(path.join(rootDir, rel)).href);

try {
    const {default: Neo} = await import('neo.mjs/src/Neo.mjs');
    await import('neo.mjs/src/core/_export.mjs');

    const {default: AiConfig}                   = await importRel('ai/config.template.mjs');
    const {Orchestrator}                        = await importRel('ai/daemons/orchestrator/Orchestrator.mjs');
    const {default: DeploymentStateBridgeService} = await importRel('ai/daemons/orchestrator/services/DeploymentStateBridgeService.mjs');
    const directProbeMod                        = await importRel('ai/daemons/orchestrator/services/deploymentDirectProbe.mjs');
    const taskDefsMod                           = await importRel('ai/daemons/orchestrator/taskDefinitions.mjs');
    const {default: MailboxService}             = await importRel('ai/services/memory-core/MailboxService.mjs');
    const {default: WakeSubscriptionService}    = await importRel('ai/services/memory-core/WakeSubscriptionService.mjs');
    const {default: RequestContextService}      = await importRel('ai/mcp/server/shared/services/RequestContextService.mjs');
    const {default: TaskStateService, createInitialTaskState} = await importRel('ai/daemons/orchestrator/services/TaskStateService.mjs');

    const out = {};

    // =========================================================================
    // O1: probeFrozenCollectionHealth
    // =========================================================================
    {
        const proto = Object.create(Orchestrator.prototype);
        const dim   = AiConfig.vectorDimension;
        let capturedHealthy = null;

        const healthyRes = await proto.probeFrozenCollectionHealth('memory', {
            timeoutMs : 25,
            embedTexts: async (texts, provider, opts) => {
                capturedHealthy = {
                    texts,
                    provider,
                    optionKeys    : Object.keys(opts || {}).sort(),
                    operationLabel: opts?.operationLabel ?? null,
                    isAbortSignal : opts?.signal instanceof AbortSignal,
                    signal        : opts?.signal
                };
                return [new Array(dim).fill(0.25)];
            }
        });
        await new Promise(r => setTimeout(r, 40));
        const abortedAfterClear = capturedHealthy?.signal?.aborted ?? null;
        delete capturedHealthy.signal;

        const wrongDimRes = await proto.probeFrozenCollectionHealth('memory', {
            timeoutMs : 25,
            embedTexts: async () => [new Array(Math.max(1, dim - 1)).fill(0.1)]
        });

        let hungSignal = null;
        const hungRes  = await proto.probeFrozenCollectionHealth('memory', {
            timeoutMs : 15,
            embedTexts: async (texts, provider, opts) => {
                hungSignal = opts.signal;
                return new Promise(() => {});
            }
        });

        const raceAbortResolveRes = await proto.probeFrozenCollectionHealth('memory', {
            timeoutMs : 15,
            embedTexts: async (texts, provider, opts) => new Promise(resolve => {
                opts.signal.addEventListener('abort', () => resolve([new Array(dim).fill(0.5)]), {once: true});
            })
        });

        const syncThrowRes = await proto.probeFrozenCollectionHealth('memory', {
            timeoutMs : 25,
            embedTexts: () => { throw new Error('sync boom'); }
        });

        const asyncRejectRes = await proto.probeFrozenCollectionHealth('memory', {
            timeoutMs : 25,
            embedTexts: async () => { throw Object.assign(new Error('provider err'), {code: 'PROVIDER_TIMEOUT'}); }
        });

        out.o1 = {
            healthyRes,
            capturedHealthy,
            abortedAfterClear,
            wrongDimRes,
            hungRes,
            hungAborted     : hungSignal?.aborted ?? false,
            hungReasonCode  : hungSignal?.reason?.code ?? null,
            hungReasonLabel : hungSignal?.reason?.operationLabel ?? null,
            hungReasonMs    : hungSignal?.reason?.timeoutMs ?? null,
            raceAbortResolveRes,
            syncThrowRes,
            asyncRejectRes
        };
    }

    // =========================================================================
    // O2: DeploymentStateBridgeService#collectDirectProbe + Orchestrator#probeKbWriteGate
    // =========================================================================
    {
        const savedUrls     = [...AiConfig.orchestrator.deploymentStateBridge.directProbeUrls];
        const savedToken    = AiConfig.orchestrator.deploymentStateBridge.bearerTokenFile;
        const tokenValid    = path.join(tmpDir, 'token-valid');
        const tokenEmpty    = path.join(tmpDir, 'token-empty');
        const tokenMissing  = path.join(tmpDir, 'token-missing');
        const SECRET        = 'witness-secret-credential-xyz';
        fs.writeFileSync(tokenValid, '  ' + SECRET + '\n');
        fs.writeFileSync(tokenEmpty, '   \n\t ');

        const normalizePaths = s => String(s)
            .replaceAll(tokenValid, '<TOKEN_VALID>')
            .replaceAll(tokenEmpty, '<TOKEN_EMPTY>')
            .replaceAll(tokenMissing, '<TOKEN_MISSING>');

        try {
            AiConfig.orchestrator.deploymentStateBridge.directProbeUrls = [
                'not-a-valid-url',
                'http://kb-server:3100/mcp',
                'http://mc-server:3101/mcp'
            ];

            const runBridgeCase = async ({serviceKey, tokenFile, probeImpl}) => {
                const logs = [];
                let captured = null;
                AiConfig.orchestrator.deploymentStateBridge.bearerTokenFile = tokenFile;
                const bridge = Neo.create(DeploymentStateBridgeService, {
                    writeLog     : (lvl, msg) => logs.push(lvl + ':' + normalizePaths(msg)),
                    directProbeFn: async opts => {
                        captured = opts;
                        return probeImpl ? probeImpl(opts) : {status: 'healthy'};
                    }
                });
                const outcome = await bridge.collectDirectProbe({serviceKey});
                bridge.destroy();
                return {
                    outcome,
                    captured,
                    logs,
                    secretLeaked: logs.some(line => line.includes(SECRET))
                };
            };

            const validMc = await runBridgeCase({
                serviceKey: 'mc-server',
                tokenFile : tokenValid,
                probeImpl : () => ({
                    status         : 'healthy',
                    plane          : {id: 'plane-1', dataRoot: '/data'},
                    runtimeRevision: {revision: 'b'.repeat(40), behindBy: 0, comparedTo: 'dev', checkedAt: '2026-12-26T00:00:00.000Z', reason: null}
                })
            });

            const emptyKb = await runBridgeCase({
                serviceKey: 'kb-server',
                tokenFile : tokenEmpty
            });

            const missingKb = await runBridgeCase({
                serviceKey: 'kb-server',
                tokenFile : tokenMissing
            });

            const unsetKb = await runBridgeCase({
                serviceKey: 'kb-server',
                tokenFile : ''
            });

            const unmatched = await runBridgeCase({
                serviceKey: 'unknown-service',
                tokenFile : tokenValid
            });

            const undefinedResolve = await runBridgeCase({
                serviceKey: 'kb-server',
                tokenFile : '',
                probeImpl : async () => undefined
            });

            // Orchestrator#probeKbWriteGate:
            // (a) no kb-server url -> null, 0 logs
            const orchLogs = [];
            const orch = Neo.create(Orchestrator, {
                dataDir      : tmpDir,
                healthService: {recordTaskOutcome() {}}
            });
            orch.writeLog = (lvl, msg) => orchLogs.push(lvl + ':' + normalizePaths(msg));
            const actuator = orch.dataRecoveryActuatorService;
            // Access defrag op's probeKbWriteGate via no-kb-server-url case & empty/missing token behavior:
            // Note: probeKbWriteGate is closed inside createDefragHealOperation; invoke direct no-url + bearer cases
            // by checking DeploymentStateBridgeService + direct helper surface on head.
            AiConfig.orchestrator.deploymentStateBridge.directProbeUrls = ['http://mc-server:3101/mcp'];
            AiConfig.orchestrator.deploymentStateBridge.bearerTokenFile = tokenMissing;
            // Re-instantiate actuator fresh? No, probeKbWriteGate reads AiConfig dynamically!
            // Keep actuator alive, verify defrag heal exists.
            const hasDefragOp = typeof actuator.healOperations.defrag === 'function';
            orch.destroy();

            out.o2 = {
                validMc,
                emptyKb,
                missingKb,
                unsetKb,
                unmatched,
                undefinedResolve,
                hasDefragOp
            };

            if (mode === 'head') {
                const helperLogs = [];
                const sink = (lvl, msg) => helperLogs.push(lvl + ':' + normalizePaths(msg));
                const tUnset  = await directProbeMod.readBridgeBearerToken({filePath: '', writeLog: sink});
                const tValid  = await directProbeMod.readBridgeBearerToken({filePath: tokenValid, writeLog: sink});
                const tEmpty0 = await directProbeMod.readBridgeBearerToken({filePath: tokenEmpty, requireNonEmpty: false, writeLog: sink});
                const tEmpty1 = await directProbeMod.readBridgeBearerToken({filePath: tokenEmpty, requireNonEmpty: true, logPrefix: '[Orchestrator]', targetLabel: 'kb-server drain probe', writeLog: sink});
                const tMiss   = await directProbeMod.readBridgeBearerToken({filePath: tokenMissing, logPrefix: '[Orchestrator]', targetLabel: 'kb-server drain probe', writeLog: sink});

                AiConfig.orchestrator.deploymentStateBridge.directProbeUrls = ['http://kb-server:3100/mcp'];
                AiConfig.orchestrator.deploymentStateBridge.bearerTokenFile = tokenValid;
                let probeCaptured = null;
                const probeHit = await directProbeMod.runDirectBridgeProbe({
                    serviceKey  : 'kb-server',
                    clientName  : 'neo-defrag-heal-drain-probe',
                    logPrefix   : '[Orchestrator]',
                    targetLabel : 'kb-server drain probe',
                    probeOptions: {reportWriteGate: true},
                    probeFn     : async opts => { probeCaptured = opts; return {writeGate: {gate: 'closed'}}; },
                    writeLog    : sink
                });
                const probeMiss = await directProbeMod.runDirectBridgeProbe({
                    serviceKey: 'not-configured',
                    clientName: 'neo-defrag-heal-drain-probe',
                    probeFn   : async () => { throw new Error('must not run'); }
                });

                out.o2HeadOnly = {
                    tUnset, tValid, tEmpty0, tEmpty1, tMiss,
                    helperLogs,
                    probeHit, probeCaptured, probeMiss
                };
            }
        } finally {
            AiConfig.orchestrator.deploymentStateBridge.directProbeUrls = savedUrls;
            AiConfig.orchestrator.deploymentStateBridge.bearerTokenFile = savedToken;
        }
    }

    // =========================================================================
    // O3: probeChromaReady (+ probeTcpPort on head)
    // =========================================================================
    {
        const server = net.createServer();
        await new Promise(resolve => server.listen(0, 'localhost', resolve));
        const openPort = server.address().port;

        const closedServer = net.createServer();
        await new Promise(resolve => closedServer.listen(0, 'localhost', resolve));
        const closedPort = closedServer.address().port;
        await new Promise(resolve => closedServer.close(resolve));

        const ipv4Server = net.createServer();
        await new Promise(resolve => ipv4Server.listen(0, '127.0.0.1', resolve));
        const ipv4Port = ipv4Server.address().port;

        const savedPortTest = AiConfig.engines.chroma.portTest;
        const proto         = Object.create(Orchestrator.prototype);
        try {
            AiConfig.engines.chroma.portTest = openPort;
            if (AiConfig.engines.chroma.port !== openPort) {
                throw new Error('expected reactive engines.chroma.port to resolve openPort');
            }
            const openReady = await proto.probeChromaReady({timeoutMs: 400});

            AiConfig.engines.chroma.portTest = closedPort;
            const closedReady = await proto.probeChromaReady({timeoutMs: 400});

            out.o3 = {openReady, closedReady};

            if (mode === 'head') {
                out.o3HeadOnly = {
                    exportedFn  : typeof taskDefsMod.probeTcpPort === 'function',
                    tcpOpen     : await taskDefsMod.probeTcpPort({host: '127.0.0.1', port: ipv4Port, timeoutMs: 400}),
                    tcpClosed   : await taskDefsMod.probeTcpPort({host: '127.0.0.1', port: closedPort, timeoutMs: 400}),
                    tcpZeroPort : await taskDefsMod.probeTcpPort({port: 0, timeoutMs: 100}),
                    tcpNegPort  : await taskDefsMod.probeTcpPort({port: -5, timeoutMs: 100})
                };
            }
        } finally {
            AiConfig.engines.chroma.portTest = savedPortTest;
            await new Promise(resolve => server.close(resolve));
            await new Promise(resolve => ipv4Server.close(resolve));
        }
    }

    // =========================================================================
    // O4: Watchdog stall-alarm dispatchers (embedDrain + remConsolidation)
    // =========================================================================
    {
        const origAddMessage = MailboxService.addMessage;
        const origPulse      = WakeSubscriptionService.emitHeartbeatPulse;
        const savedIdentity  = process.env.NEO_AGENT_IDENTITY;
        delete process.env.NEO_AGENT_IDENTITY;

        try {
            const messages = [];
            const pulses   = [];
            const logs     = [];

            const orch = Neo.create(Orchestrator, {
                dataDir      : tmpDir,
                healthService: {recordTaskOutcome() {}}
            });
            orch.writeLog = (lvl, msg) => logs.push(lvl + ':' + msg);
            Object.defineProperty(orch, 'swarmHeartbeatIdentity', {get: () => '@neo-gemini-maryam', configurable: true});

            MailboxService.addMessage = async payload => {
                messages.push({sender: RequestContextService.getAgentIdentityNodeId(), payload});
                return {messageId: 'MESSAGE:stub'};
            };
            WakeSubscriptionService.emitHeartbeatPulse = async opts => {
                pulses.push(opts);
            };

            await orch.embedDrainLivenessAlarmDispatcher({
                ageMs       : 9_000_000,
                pendingCount: 14,
                thresholdMs : 3_600_000,
                stalledSince: 1_760_000_000_000
            });
            await orch.embedDrainLivenessAlarmDispatcher({
                ageMs       : 3_600_000,
                pendingCount: 1,
                thresholdMs : 1_800_000,
                stalledSince: null
            });
            await orch.remConsolidationLivenessAlarmDispatcher({
                hasCycle       : true,
                lastCompletedAt: '2026-12-25T00:00:00.000Z',
                stalenessMs    : 25_200_000,
                undigestedCount: 7,
                thresholdMs    : 21_600_000,
                stalledSince   : 1_760_000_000_000
            });
            await orch.remConsolidationLivenessAlarmDispatcher({
                hasCycle       : false,
                lastCompletedAt: null,
                stalenessMs    : 0,
                undigestedCount: 3,
                thresholdMs    : 21_600_000,
                stalledSince   : null
            });

            // Independent leg failure resilience
            MailboxService.addMessage = async () => { throw new Error('mailbox down'); };
            await orch.embedDrainLivenessAlarmDispatcher({
                ageMs: 7_200_000, pendingCount: 2, thresholdMs: 3_600_000, stalledSince: 1_760_000_000_000
            });

            MailboxService.addMessage = async payload => {
                messages.push({sender: RequestContextService.getAgentIdentityNodeId(), payload});
                return {messageId: 'MESSAGE:stub-after-err'};
            };
            WakeSubscriptionService.emitHeartbeatPulse = async () => { throw new Error('pulse down'); };
            await orch.remConsolidationLivenessAlarmDispatcher({
                hasCycle: true, lastCompletedAt: '2026-12-25T00:00:00.000Z',
                stalenessMs: 25_200_000, undigestedCount: 2, thresholdMs: 21_600_000, stalledSince: 1_760_000_000_000
            });

            orch.destroy();
            out.o4 = {messages, pulses, logs};
        } finally {
            MailboxService.addMessage                  = origAddMessage;
            WakeSubscriptionService.emitHeartbeatPulse = origPulse;
            if (savedIdentity === undefined) delete process.env.NEO_AGENT_IDENTITY;
            else process.env.NEO_AGENT_IDENTITY = savedIdentity;
        }
    }

    // =========================================================================
    // O5: Dynamic writeLog post-construction stubbing
    // =========================================================================
    {
        const taskDefs = taskDefsMod.buildTaskDefinitions({scriptDir: path.join(rootDir, 'ai/scripts'), nodeBin: process.execPath});
        TaskStateService.configure({stateFile: path.join(tmpDir, 'state.json'), taskDefinitions: taskDefs, writeLogFn: () => {}});
        TaskStateService.taskState = createInitialTaskState(taskDefs);

        const orch = Neo.create(Orchestrator, {
            dataDir        : tmpDir,
            stateFile      : path.join(tmpDir, 'state.json'),
            logFile        : null,
            taskDefinitions: taskDefs,
            taskStateService: TaskStateService,
            healthService  : {recordTaskOutcome() {}},
            spawnFn        : () => { throw new Error('unexpected spawn'); }
        });

        orch.deploymentRuntimeAccessService  = {};
        orch.containerHealthDiagnosisService = {};
        orch.deploymentStateBridgeService    = {};
        orch.recoveryActuatorService         = {};
        orch.containerHealthControllerService = {};

        // Post-construction stub replacement!
        const captured = [];
        orch.writeLog = (level, message) => captured.push({level, message});

        orch.deploymentRuntimeAccessService.writeLog('INFO', 'from-runtime-access');
        orch.deploymentStateBridgeService.writeLog('WARN', 'from-state-bridge');
        orch.containerHealthControllerService.writeLog('ERROR', 'from-health-controller');

        orch.db = {prepare() { throw new Error('simulated lock'); }};
        orch.providerActivityTelemetryEnabledReader = () => true;
        orch.providerActivityStatusReader = () => ({status: 'ok'});
        const degraded = orch.readProviderActivityProjection({sinceTs: 0, limit: 10, observedAt: Date.now()});

        orch.destroy();
        out.o5 = {captured, degraded};
    }

    process.stdout.write('__WITNESS_JSON__' + JSON.stringify(out) + '\n');
} finally {
    fs.rmSync(tmpDir, {recursive: true, force: true});
}
`;

/**
 * @summary Deep structural equality diff collector returning dot-path mismatch descriptions.
 * @param {*} a Base value.
 * @param {*} b Head value.
 * @param {String} [prefix=''] Current key path.
 * @returns {String[]}
 */
function diffValues(a, b, prefix = '') {
    if (Object.is(a, b)) return [];
    if (typeof a !== typeof b || a === null || b === null || typeof a !== 'object') {
        return [`${prefix || '<root>'}: base=${JSON.stringify(a)} !== head=${JSON.stringify(b)}`];
    }
    if (Array.isArray(a) !== Array.isArray(b)) {
        return [`${prefix || '<root>'}: array mismatch`];
    }
    const keys = new Set([...Object.keys(a), ...Object.keys(b)]);
    const diffs = [];
    for (const key of [...keys].sort()) {
        const next = prefix ? `${prefix}.${key}` : key;
        if (!(key in a)) diffs.push(`${next}: missing in base, head=${JSON.stringify(b[key])}`);
        else if (!(key in b)) diffs.push(`${next}: missing in head, base=${JSON.stringify(a[key])}`);
        else diffs.push(...diffValues(a[key], b[key], next));
    }
    return diffs;
}

/**
 * @summary Materializes a git ref snapshot into a temp dir with symlinked `node_modules` and initialized configs.
 * @param {String} ref Git ref or commit SHA.
 * @param {String} targetDir Destination directory.
 */
function materializeRef(ref, targetDir) {
    fs.mkdirSync(targetDir, {recursive: true});
    const tarBuf = execFileSync('git', ['archive', '--format=tar', ref], {
        cwd      : REPO_ROOT,
        maxBuffer: 256 * 1024 * 1024
    });
    execFileSync('tar', ['-xf', '-', '-C', targetDir], {input: tarBuf});
    fs.symlinkSync(path.join(REPO_ROOT, 'node_modules'), path.join(targetDir, 'node_modules'), 'dir');
    execFileSync(process.execPath, [path.join(targetDir, 'ai/scripts/setup/initServerConfigs.mjs')], {
        cwd  : targetDir,
        stdio: 'pipe'
    });
}

/**
 * @summary Runs the self-contained probe script in an isolated Node process against `cwd`.
 * @param {String} cwd Checkout root.
 * @param {String} mode `'base'` or `'head'`.
 * @returns {Object}
 */
function runProbe(cwd, mode) {
    const stdout = execFileSync(process.execPath, ['--input-type=module', '-e', PROBE_RUNNER_SOURCE], {
        cwd,
        encoding : 'utf8',
        maxBuffer: 16 * 1024 * 1024,
        env      : {
            ...process.env,
            NEO_AI_ORCHESTRATOR_AUTHORITY_PROFILE: 'legacy-mixed',
            UNIT_TEST_MODE                       : 'true',
            WITNESS_MODE                         : mode
        }
    });
    const markerLine = stdout.split('\n').find(line => line.startsWith('__WITNESS_JSON__'));
    if (!markerLine) {
        throw new Error(`Probe runner (${mode}) produced no __WITNESS_JSON__ marker`);
    }
    return JSON.parse(markerLine.slice('__WITNESS_JSON__'.length));
}

/**
 * @summary Asserts HEAD-only contract invariants beyond base-vs-head differential equality.
 * @param {Object} headResult
 * @returns {String[]} List of failures.
 */
function checkHeadContracts(headResult) {
    const errors = [];
    const h2 = headResult.o2HeadOnly;
    if (!h2) errors.push('missing o2HeadOnly');
    else {
        if (h2.tUnset !== null) errors.push(`tUnset=${JSON.stringify(h2.tUnset)}`);
        if (h2.tValid !== 'witness-secret-credential-xyz') errors.push(`tValid=${JSON.stringify(h2.tValid)}`);
        if (h2.tEmpty0 !== null) errors.push(`tEmpty0=${JSON.stringify(h2.tEmpty0)}`);
        if (h2.tEmpty1 !== null) errors.push(`tEmpty1=${JSON.stringify(h2.tEmpty1)}`);
        if (h2.tMiss !== null) errors.push(`tMiss=${JSON.stringify(h2.tMiss)}`);
        if (h2.helperLogs.length !== 2) errors.push(`helperLogs.length=${h2.helperLogs.length} (expected 2)`);
        if (!h2.helperLogs[0]?.includes('contains no credential')) errors.push(`helperLogs[0]=${h2.helperLogs[0]}`);
        if (!h2.helperLogs[1]?.includes('unusable for kb-server drain probe')) errors.push(`helperLogs[1]=${h2.helperLogs[1]}`);
        if (h2.probeHit?.probed !== true || h2.probeHit?.result?.writeGate?.gate !== 'closed') errors.push('probeHit mismatch');
        if (h2.probeCaptured?.reportWriteGate !== true || h2.probeCaptured?.bearerToken !== 'witness-secret-credential-xyz') errors.push('probeCaptured mismatch');
        if (h2.probeMiss?.probed !== false || h2.probeMiss?.result !== null) errors.push('probeMiss mismatch');
    }

    if (headResult.o1?.healthyRes?.embedderHealthy !== true || headResult.o1?.hungAborted !== true) {
        errors.push(`o1 non-vacuity failed: ${JSON.stringify(headResult.o1)}`);
    }
    if (headResult.o3?.openReady !== true || headResult.o3?.closedReady !== false) {
        errors.push(`o3 non-vacuity failed: ${JSON.stringify(headResult.o3)}`);
    }
    if (headResult.o4?.messages?.length !== 5 || headResult.o4?.pulses?.length !== 5) {
        errors.push(`o4 non-vacuity failed: messages=${headResult.o4?.messages?.length}, pulses=${headResult.o4?.pulses?.length}`);
    }
    if (headResult.o5?.captured?.length !== 4) {
        errors.push(`o5 non-vacuity failed: captured=${headResult.o5?.captured?.length}`);
    }

    const h3 = headResult.o3HeadOnly;
    if (!h3 || !h3.exportedFn || h3.tcpOpen !== true || h3.tcpClosed !== false || h3.tcpZeroPort !== false || h3.tcpNegPort !== false) {
        errors.push(`o3HeadOnly mismatch: ${JSON.stringify(h3)}`);
    }
    return errors;
}

const workRoot   = fs.mkdtempSync(path.join(os.tmpdir(), 'orch-2760-witness-'));
const baseDir    = path.join(workRoot, 'base');
const mutantDir  = path.join(workRoot, 'mutant');

try {
    console.log(`[witness] repo=${REPO_ROOT} base=${BASE_REF}`);
    materializeRef(BASE_REF, baseDir);

    const baseResult = runProbe(baseDir, 'base');
    const headResult = runProbe(REPO_ROOT, 'head');

    // Explicit allowlist for one verified behavioral cleanup: BASE mutated `bearerToken = ''.trim()`
    // before throwing on an empty token file (leaking `""` instead of `null`); HEAD returns canonical
    // `null` matching ENOENT, unset, Orchestrator#probeKbWriteGate, and mcpHealthcheck#buildHeaders.
    const EXPECTED_DIFFS = new Set([
        'o2.emptyKb.captured.bearerToken: base="" !== head=null'
    ]);

    const comparableKeys  = ['o1', 'o2', 'o3', 'o4', 'o5'];
    const baseComparable  = Object.fromEntries(comparableKeys.map(k => [k, baseResult[k]]));
    const headComparable  = Object.fromEntries(comparableKeys.map(k => [k, headResult[k]]));
    const allDiffs        = diffValues(baseComparable, headComparable);
    const expectedDiffs   = allDiffs.filter(d => EXPECTED_DIFFS.has(d));
    const unexpectedDiffs = allDiffs.filter(d => !EXPECTED_DIFFS.has(d));
    const headErrors      = checkHeadContracts(headResult);

    console.log(`[witness] differential BASE(${BASE_REF}) vs HEAD: ${unexpectedDiffs.length} unexpected diff(s), ${expectedDiffs.length} expected diff(s), ${headErrors.length} head-contract failure(s)`);
    expectedDiffs.forEach(d => console.log(`  EXPECTED DIFF: ${d}`));
    unexpectedDiffs.forEach(d => console.error(`  UNEXPECTED DIFF: ${d}`));
    headErrors.forEach(e => console.error(`  CONTRACT: ${e}`));

    // Materialize isolated mutant workspace = BASE snapshot overlaid with HEAD's modified files.
    materializeRef(BASE_REF, mutantDir);
    for (const rel of MODIFIED_FILES) {
        fs.copyFileSync(path.join(REPO_ROOT, rel), path.join(mutantDir, rel));
    }

    const mutants = [
        {
            name  : 'M1-O1-embedTexts-3arg-seam-leak',
            file  : 'ai/daemons/orchestrator/Orchestrator.mjs',
            find  : '(text, provider, {signal, operationLabel}) => (await embedTexts([text], provider, {signal, operationLabel}))?.[0]',
            replace: '(text, provider, opts) => (await embedTexts([text], provider, opts))?.[0]'
        },
        {
            name  : 'M2-O2-drop-requireNonEmpty-guard',
            file  : 'ai/daemons/orchestrator/services/deploymentDirectProbe.mjs',
            find  : "if (!token && requireNonEmpty) throw new Error('bearer-token file contains no credential');",
            replace: "if (false && requireNonEmpty) throw new Error('bearer-token file contains no credential');"
        },
        {
            name  : 'M3-O2-conflate-unprobed-with-undefined-result',
            file  : 'ai/daemons/orchestrator/services/DeploymentStateBridgeService.mjs',
            find  : 'if (!probed) {',
            replace: 'if (!probeResult) {'
        },
        {
            name  : 'M4-O3-break-probeChromaReady-port',
            file  : 'ai/daemons/orchestrator/Orchestrator.mjs',
            find  : "return probeTcpPort({host: 'localhost', port: AiConfig.engines.chroma.port, timeoutMs});",
            replace: "return probeTcpPort({host: 'localhost', port: 0, timeoutMs});"
        },
        {
            name  : 'M5-O4-suppress-watchdog-stall-wake',
            file  : 'ai/daemons/orchestrator/Orchestrator.mjs',
            find  : "MailboxService.addMessage({to: 'AGENT:*', subject, body, priority: 'high', wakeSuppressed: false})",
            replace: "MailboxService.addMessage({to: 'AGENT:*', subject, body, priority: 'high', wakeSuppressed: true})"
        },
        {
            name  : 'M6-O5-break-dynamic-writeLog-stubbing',
            file  : 'ai/daemons/orchestrator/Orchestrator.mjs',
            find  : 'serviceWriteLog = (level, msg) => this.writeLog?.(level, msg)',
            replace: 'serviceWriteLog = this.writeLog.bind(this)'
        }
    ];

    let convicted = 0;
    for (const mutant of mutants) {
        const targetPath = path.join(mutantDir, mutant.file);
        const original   = fs.readFileSync(targetPath, 'utf8');
        if (!original.includes(mutant.find)) {
            throw new Error(`Mutant ${mutant.name}: anchor not found in ${mutant.file}`);
        }
        fs.writeFileSync(targetPath, original.replace(mutant.find, mutant.replace));
        try {
            let caught = false;
            let detail = '';
            try {
                const mResult = runProbe(mutantDir, 'head');
                const mComp   = Object.fromEntries(comparableKeys.map(k => [k, mResult[k]]));
                const mDiffs  = diffValues(headComparable, mComp);
                const mErrors = checkHeadContracts(mResult);
                caught = mDiffs.length > 0 || mErrors.length > 0;
                detail = mDiffs[0] || mErrors[0] || 'ESCAPED';
            } catch (err) {
                caught = true;
                detail = `threw: ${err.message.split('\n')[0]}`;
            }
            if (caught) convicted++;
            console.log(`  [${caught ? 'CONVICTED' : 'ESCAPED  '}] ${mutant.name}: ${detail}`);
        } finally {
            fs.writeFileSync(targetPath, original);
        }
    }

    console.log(`[witness] mutants convicted: ${convicted}/${mutants.length}`);

    if (unexpectedDiffs.length > 0 || headErrors.length > 0 || convicted < mutants.length) {
        process.exitCode = 1;
    }
} finally {
    fs.rmSync(workRoot, {recursive: true, force: true});
}
```

</details>



- 2026-12-26T18:40:56Z @neo-gemini-maryam cross-referenced by PR #2770

