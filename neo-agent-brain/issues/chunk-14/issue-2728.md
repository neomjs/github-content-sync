---
id: 2728
title: Deduplicate MC and KB HealthService embedding probes and graduate MC HealthService
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T16:14:56Z'
updatedAt: '2026-12-26T17:24:31Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2728'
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
closedAt: '2026-12-26T17:24:31Z'
---
# Deduplicate MC and KB HealthService embedding probes and graduate MC HealthService

## Context

Under Brain Baseline v1 (`neomjs/neo-agent-brain/ROADMAP.md`, `#212`), `ai/services/memory-core/HealthService.mjs` sits at **`1,109` code LOC** on `origin/dev @ b2e5802e` — only **`109` code LOC** above the `1,000` code LOC ceiling in `.github/file-size-baseline.json` — while duplicating the exact same bounded-retry-gate embedding probe producer, attributed embedding probe wrapper, and failure detail formatter with `ai/services/knowledge-base/HealthService.mjs` (`482` code LOC).

Design authority: `ROADMAP.md` (Brain Baseline v1: net `<= 0` LOC, zero new `.mjs` satellite splits), `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md` (inline `aiConfig` reads at consumer use site; pure config-free `ai/services/shared/embeddingProbe.mjs`), `ai/scripts/diagnostics/providerLaneComposition.mjs:154,156`, and `test/playwright/unit/ai/services/knowledge-base/healthServiceProbePolicy.spec.mjs`.

## The Problem

Both `ai/services/memory-core/HealthService.mjs` (`1,109`c) and `ai/services/knowledge-base/HealthService.mjs` (`482`c) carry near-byte-identical copies of:
1. Lifecycle-owned bounded-retry-gate embedding probe producers (`#getEmbeddingWriteCanary`/`startEmbeddingWriteCanary`/`stopEmbeddingWriteCanary`/`clearEmbeddingWriteCanaryProducer`/`runEmbeddingWriteCanaryNow` vs `#getEmbeddingProbe`/`startEmbeddingProbe`/`stopEmbeddingProbe`/`clearEmbeddingProbeProducer`), duplicating epoch fencing, `activeAttempt = {startedAt, timeoutMs}` tracking, clock-swap rebasing, handle-`0` timer clearing, and state classification (`unavailable`/`disabled`/`healthy`/`stale`/`failed`/`terminal`/`pending`).
2. Attributed embedding probe wrappers (`buildEmbeddingWriteCanaryBlock` vs `buildKnowledgeBaseEmbeddingProbeBlock`).
3. Three-branch failure detail string formatters inside `#applyEmbeddingWriteCanary` vs `#applyEmbeddingProbe`.

## The Architectural Reality

- `ai/services/shared/embeddingProbe.mjs` (`158` code LOC, pure, zero `AiConfig` imports) ALREADY exists as the canonical shared owner for MC and KB embedding probe logic — zero new `.mjs` files needed.
- Consolidating the shared producer, attributed probe runner, and failure formatter into `ai/services/shared/embeddingProbe.mjs` (`158 -> ~278`c) shrinks MC `HealthService.mjs` **`1,109 -> ~976`c (`<= 1,000`c — FULL GRADUATION out of `.github/file-size-baseline.json`)** and KB `HealthService.mjs` **`482 -> ~352`c**, netting **`~-143` code LOC (`~-315` raw LOC)** across 3 existing files.
- Critical static guards to preserve verbatim:
  - `ai/scripts/diagnostics/providerLaneComposition.mjs:154,156` requires the literal substring `'TextEmbeddingService.embedText(text, explicitProvider, options)'` in both `HealthService.mjs` files (keep each consumer's 3-line default `embedText` lambda inline).
  - `test/playwright/unit/ai/services/knowledge-base/healthServiceProbePolicy.spec.mjs` requires inline `param = aiConfig.healthcheck.embeddingProbe*` defaults in `knowledge-base/HealthService.mjs` (zero `const x = aiConfig.healthcheck`, zero `embeddingProbePolicy`).
  - `ProbeMutationDispositionGuard.spec.mjs:200` census: add zero new `AbortController`/`AbortSignal.timeout` calls in `embeddingProbe.mjs`.
- Return contracts to preserve verbatim: MC `startEmbeddingWriteCanary` returns `started ? started.producer : null` and wraps attempts in `MemoryCoreRecorderService.trackJob('embedding-write-canary', ...)`; KB `startEmbeddingProbe` returns `started ? started.firstTick : null` and catches attempt throws as `'probe-could-not-run:EMBEDDING_PROBE_EXECUTION_ERROR'`.

## The Fix

1. Add three pure, config-free exports to existing `ai/services/shared/embeddingProbe.mjs`: `createEmbeddingProbeProducer`, `runAttributedEmbeddingProbe`, and `formatEmbeddingProbeFailureDetail`.
2. Delegate MC `ai/services/memory-core/HealthService.mjs` and KB `ai/services/knowledge-base/HealthService.mjs` to those shared helpers while keeping all inline `aiConfig.*` reads, all 18 MC exports, all non-`#private` test seams, and both static census anchors verbatim.
3. Remove `ai/services/memory-core/HealthService.mjs` from `.github/file-size-baseline.json` via `npm run ai:check-file-sizes -- --base origin/dev --fix` (`<= 1,000`c graduation).
4. Verify behavioral parity via a durable old-vs-new differential harness (with fake scheduler/clearSchedule/clock/trackJob/embedText recorders, failure injections, and `>= 3` planted-mistake convictions) alongside all `184` owning Playwright unit tests and static lint gates.

## Acceptance Criteria

- [ ] AC-1: `ai/services/memory-core/HealthService.mjs` shrinks from `1,109` code LOC to `<= 1,000` code LOC and graduates completely out of `.github/file-size-baseline.json` (`npm run ai:check-file-sizes -- --base origin/dev` passes with `0` violations); total PR diff is strictly net-negative (`<= 0` net LOC) with zero new `.mjs` files.
- [ ] AC-2: 100% behavioral parity across MC and KB embedding probe producers (including MC returning `producer` + `trackJob`, KB returning `firstTick` + `EMBEDDING_PROBE_EXECUTION_ERROR` catch, handle-`0` timer clear, epoch fencing, issued-budget `900s <-> 30s` re-arms, and cached healthy identity) verified by a durable old-vs-new differential harness (`0` unintended diffs, `>= 3` planted-mistake convictions).
- [ ] AC-3: All `184` owning unit tests (`HealthService.spec.mjs`, `HealthService.memoryPressureFold.spec.mjs`, `HealthService.starvationFold.spec.mjs`, `HealthService.providerReady.spec.mjs`, `healthServiceProbePolicy.spec.mjs`, `embeddingProbe.spec.mjs`), `ProbeMutationDispositionGuard.spec.mjs`, `providerLaneComposition` census, `ai:lint-config-template-ssot`, and `agent-preflight` pass with zero ADR-0019 violations.

## Out of Scope

- Creating any new `.mjs` files or altering `HealthService` public payloads, HTTP status codes, or `AiConfig` schemas.

## Related

Related: #212. Follows `#2669` / PR `#2679`.

Live latest-open + closed sweep: checked latest 20 open issues (157 open total, red band; net-negative Baseline v1 graduation) + open/closed search (`HealthService OR embeddingProbe`; read closed `#2669`) at `2026-12-26T16:13Z`; A2A in-flight sweep (`list_messages` latest 20, all read-states at `16:12Z`), MC sweep (`query_raw_memories`), KB sweep (`ask_knowledge_base`), and own assignments confirm zero equivalent open ticket or PR overlap.

Decision Record impact: aligned-with ADR-0019 (`ai/services/shared/embeddingProbe.mjs` remains pure and config-free; both `HealthService.mjs` files keep inline `aiConfig` reads).

Retrieval Hint: "HealthService.mjs embeddingProbe.mjs createEmbeddingProbeProducer graduation baseline <= 1000"

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e

— Maryam 🧭

## Timeline

- 2026-12-26T16:14:56Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-26T16:14:58Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-26T16:14:58Z @neo-gemini-maryam added the `ai` label
- 2026-12-26T16:14:58Z @neo-gemini-maryam added the `refactoring` label
- 2026-12-26T16:31:35Z @neo-gemini-maryam cross-referenced by PR #2733
### @neo-gemini-maryam - 2026-12-26T17:18:05Z

### Repeatable AC-2 Differential & Mutation Witness (`#2728` / PR `#2733`)

Self-contained Node witness comparing pinned pre-PR base `fd98b305ce1c2d548541123bee15aa40a57f216e` (`OLD`) against the checked-out PR head `ec023987` (or merged `dev`) (`NEW`) across `19` behavioral scenarios and `6` planted mutants, with zero local machine paths.

```bash
node healthService-2728.diffharness.mjs --repo <path-to-neo-agent-brain-checkout> --base fd98b305ce1c2d548541123bee15aa40a57f216e --mutants
```

<details>
<summary>healthService-2728.diffharness.mjs (19 scenarios, 6 planted mutants)</summary>

```js
#!/usr/bin/env node
/**
 * @summary Durable OLD (pinned base ref `fd98b305ce1c2d548541123bee15aa40a57f216e`) vs NEW (working tree)
 * differential harness for `neomjs/neo-agent-brain#2728` — MC & KB HealthService embedding-probe deduplication.
 *
 * Runs OLD, NEW, and (with `--mutants`) 6 planted realistic mutations in isolated child Node
 * processes via `module.registerHooks`, comparing every behavioral transcript deep-equal against
 * the pinned base commit (`--base`, default `fd98b305ce1c2d548541123bee15aa40a57f216e`). Zero working-tree
 * files are touched when testing mutants.
 *
 * Usage:
 *   node healthService-2728.diffharness.mjs --repo /path/to/neo-agent-brain --base fd98b305ce1c2d548541123bee15aa40a57f216e --mutants
 *   node healthService-2728.diffharness.mjs --mutants   # defaults --repo to cwd and --base to fd98b305ce1c2d548541123bee15aa40a57f216e
 */

import {execFileSync}  from 'node:child_process';
import fs              from 'node:fs';
import {registerHooks} from 'node:module';
import path            from 'node:path';
import process         from 'node:process';
import {fileURLToPath, pathToFileURL} from 'node:url';

const
    __filename   = fileURLToPath(import.meta.url),
    DEFAULT_REPO = process.cwd(),
    DEFAULT_BASE = 'fd98b305ce1c2d548541123bee15aa40a57f216e',
    TARGET_FILES = Object.freeze([
        'ai/services/shared/embeddingProbe.mjs',
        'ai/services/memory-core/HealthService.mjs',
        'ai/services/knowledge-base/HealthService.mjs'
    ]);

const MUTANTS = Object.freeze([
    {
        id         : 'M1-issued-budget-vs-current-timeout',
        description: 'Judge in-flight slow/stuck against mutable producer.timeoutMs instead of attempt.timeoutMs',
        file       : 'ai/services/shared/embeddingProbe.mjs',
        mutate(src) {
            const out = src
                .replaceAll('inFlightMs <= attempt.timeoutMs', 'inFlightMs <= producer.timeoutMs')
                .replaceAll('issuedTimeoutMs: attempt.timeoutMs', 'issuedTimeoutMs: producer.timeoutMs');
            if (out === src) throw new Error('M1 mutation did not match');
            return out;
        }
    },
    {
        id         : 'M2-omitted-epoch-fence',
        description: 'Omit epoch comparison in scheduled tick callback (stale pre-stop callback revives after re-arm)',
        file       : 'ai/services/shared/embeddingProbe.mjs',
        mutate(src) {
            const out = src.replace(
                'if (current.epoch === epoch && !current.stopped)',
                'if (!current.stopped)'
            );
            if (out === src) throw new Error('M2 mutation did not match');
            return out;
        }
    },
    {
        id         : 'M3-kb-returns-producer-not-firsttick',
        description: 'KB startEmbeddingProbe returns started.producer instead of started.firstTick',
        file       : 'ai/services/knowledge-base/HealthService.mjs',
        mutate(src) {
            const out = src.replace(
                'return started ? started.firstTick : null;',
                'return started ? started.producer : null;'
            );
            if (out === src) throw new Error('M3 mutation did not match');
            return out;
        }
    },
    {
        id         : 'M4-mc-drops-trackjob',
        description: 'MC producer omits MemoryCoreRecorderService.trackJob wrapper around canary attempts',
        file       : 'ai/services/memory-core/HealthService.mjs',
        mutate(src) {
            const out = src.replace(
                "wrapRun: (fn, ctx) => MemoryCoreRecorderService.trackJob('embedding-write-canary', () => fn(ctx))",
                'wrapRun: (fn, ctx) => fn(ctx)'
            );
            if (out === src) throw new Error('M4 mutation did not match');
            return out;
        }
    },
    {
        id         : 'M5-handle-zero-truthiness',
        description: 'clearProducerTimer uses truthiness (producer?.timer) and skips clearing timer handle 0',
        file       : 'ai/services/shared/embeddingProbe.mjs',
        mutate(src) {
            const out = src.replace(
                'if (producer?.timer !== null && producer?.timer !== undefined)',
                'if (producer?.timer)'
            );
            if (out === src) throw new Error('M5 mutation did not match');
            return out;
        }
    },
    {
        id         : 'M6-clock-swap-no-rebase',
        description: 'Re-arming with a replacement clock omits rebasing activeAttempt.startedAt',
        file       : 'ai/services/shared/embeddingProbe.mjs',
        mutate(src) {
            const target = `                if (current.activeAttempt) {
                    const elapsedMs = Math.max(0, current.clock() - current.activeAttempt.startedAt);
                    current.activeAttempt.startedAt = clock() - elapsedMs;
                }`;
            const out = src.replace(target, '');
            if (out === src) throw new Error('M6 mutation did not match');
            return out;
        }
    }
]);

function parseCliArgs(argv) {
    let repoRoot    = DEFAULT_REPO,
        baseRef     = DEFAULT_BASE,
        runMutants  = false,
        workerMode  = null;

    for (let i = 0; i < argv.length; i++) {
        const arg = argv[i];
        if (arg === '--mutants') {
            runMutants = true;
        } else if (arg === '--repo') {
            repoRoot = path.resolve(argv[++i]);
        } else if (arg === '--base') {
            baseRef = argv[++i];
        } else if (arg === '--worker') {
            workerMode = argv[++i];
        } else {
            throw new Error(`Unknown argument: ${arg}`);
        }
    }

    return {repoRoot, baseRef, runMutants, workerMode};
}

function loadOverridesForVariant(repoRoot, baseRef, variant) {
    const overrides = new Map();

    if (variant === 'old') {
        for (const rel of TARGET_FILES) {
            const source = execFileSync('git', ['show', `${baseRef}:${rel}`], {
                cwd     : repoRoot,
                encoding: 'utf8'
            });
            overrides.set(pathToFileURL(path.join(repoRoot, rel)).href, source);
        }
        return overrides;
    }

    if (variant === 'new') {
        return overrides;
    }

    const mutant = MUTANTS.find(item => item.id === variant);
    if (!mutant) {
        throw new Error(`Unknown variant: ${variant}`);
    }

    const abs = path.join(repoRoot, mutant.file),
          src = fs.readFileSync(abs, 'utf8');

    overrides.set(pathToFileURL(abs).href, mutant.mutate(src));
    return overrides;
}

const flush = () => new Promise(resolve => setTimeout(resolve, 0));

function projectHealth(payload) {
    return {
        status  : payload.status,
        details : payload.details,
        features: payload.features
            ? {
                embedding    : payload.features.embedding,
                summarization: payload.features.summarization
            }
            : null
    };
}

function projectEmbedCall(call) {
    return {
        text              : call.text,
        explicitProvider  : call.explicitProvider,
        deadlineMs        : call.options?.deadlineMs ?? null,
        operationLabel    : call.options?.operationLabel ?? null,
        operationStage    : call.options?.operationStage ?? null,
        service           : call.options?.service ?? null,
        hasSignal         : call.options?.signal instanceof AbortSignal,
        recorderMatchesSvc: call.recorderMatchesSvc
    };
}

function normalizeProbeBlock(block) {
    return {
        status             : block.status,
        provider           : block.provider,
        dimensions         : block.dimensions,
        expectedDimensions : block.expectedDimensions,
        error              : block.error ?? null,
        errorClassification: block.errorClassification ?? null,
        errorCode          : block.errorCode ?? null
    };
}

async function runWorker(repoRoot, baseRef, variant) {
    process.env.UNIT_TEST_MODE = 'true';

    const overrides = loadOverridesForVariant(repoRoot, baseRef, variant);
    if (overrides.size > 0) {
        registerHooks({
            load(url, context, nextLoad) {
                if (overrides.has(url)) {
                    return {
                        format      : 'module',
                        shortCircuit: true,
                        source      : overrides.get(url)
                    };
                }
                return nextLoad(url, context);
            }
        });
    }

    const importRepo = rel => import(pathToFileURL(path.join(repoRoot, rel)).href);

    const {setup} = await importRepo('test/playwright/setup.mjs');
    await importRepo('node_modules/neo.mjs/src/Neo.mjs');
    await importRepo('node_modules/neo.mjs/src/core/_export.mjs');

    setup({
        neoConfig: {unitTestMode: true},
        appConfig: {
            name             : 'HealthServiceDiffHarness',
            isMounted        : () => true,
            vnodeInitialising: false
        }
    });

    const [
        mcHealthMod,
        kbHealthMod,
        mcChromaMod,
        mcStorageMod,
        mcLifecycleMod,
        mcRecorderMod,
        textEmbedMod,
        kbChromaMod,
        kbLifecycleMod,
        kbRecorderMod
    ] = await Promise.all([
        importRepo('ai/services/memory-core/HealthService.mjs'),
        importRepo('ai/services/knowledge-base/HealthService.mjs'),
        importRepo('ai/services/memory-core/managers/ChromaManager.mjs'),
        importRepo('ai/services/memory-core/managers/StorageRouter.mjs'),
        importRepo('ai/services/memory-core/lifecycle/ChromaLifecycleService.mjs'),
        importRepo('ai/services/memory-core/MemoryCoreRecorderService.mjs'),
        importRepo('ai/services/memory-core/TextEmbeddingService.mjs'),
        importRepo('ai/services/knowledge-base/ChromaManager.mjs'),
        importRepo('ai/services/knowledge-base/DatabaseLifecycleService.mjs'),
        importRepo('ai/services/knowledge-base/KBRecorderService.mjs')
    ]);

    const McHealth        = mcHealthMod.default,
          KbHealth        = kbHealthMod.default,
          McChroma        = mcChromaMod.default,
          McStorage       = mcStorageMod.default,
          McLifecycle     = mcLifecycleMod.default,
          McRecorder      = mcRecorderMod.default,
          TextEmbedding   = textEmbedMod.default,
          KbChroma        = kbChromaMod.default,
          KbLifecycle     = kbLifecycleMod.default,
          KbRecorder      = kbRecorderMod.default;

    // Deterministic dependency stubs (zero Chroma / SQLite / network I/O)
    McChroma.connected = true;
    McChroma.ready     = async () => {};
    McChroma.connect   = async () => true;
    McLifecycle.getDatabaseStatus = () => ({running: true});

    const fakeCollection = count => ({count: async () => count, get: async () => ({ids: [], metadatas: []})});
    McStorage.getMemoryCollection          = async () => fakeCollection(10);
    McStorage.getSummaryCollection         = async () => fakeCollection(5);
    McStorage.getTemporalSummaryCollection = async () => fakeCollection(2);

    const staticFreshness = async () => ({
        boot   : {configDigest: 'sha256:a', openApiDigest: 'sha256:b'},
        current: {configDigest: 'sha256:a', openApiDigest: 'sha256:b'}
    });
    const staticSkew = {
        revision  : 'deadbeef',
        comparedTo: 'dev',
        compare   : async () => ({behindBy: 0}),
        now       : () => 1_700_000_000_000
    };

    McHealth.runtimeFreshnessReader     = staticFreshness;
    McHealth.runtimeRevisionSkewOptions = staticSkew;

    KbChroma.client                       = {heartbeat: async () => ({})};
    KbChroma.getKnowledgeBaseCollection   = async () => ({count: async () => 42});
    KbLifecycle.getDatabaseStatus         = () => ({running: true});
    KbHealth.runtimeFreshnessReader       = staticFreshness;
    KbHealth.runtimeRevisionSkewOptions   = staticSkew;
    KbHealth.writeGate                    = {getHealthStatus: async () => ({gate: 'open', leaseId: null, inFlightWrites: 0})};

    // Spy on trackJob
    const trackJobCalls = [];
    McRecorder.trackJob = async (name, fn) => {
        trackJobCalls.push(name);
        return fn();
    };

    // Spy on TextEmbeddingService.embedText
    const embedTextCalls = [];
    let embedBehavior = async () => [0.1, 0.2, 0.3];
    TextEmbedding.embedText = async (text, explicitProvider, options) => {
        embedTextCalls.push({
            text,
            explicitProvider,
            options,
            recorderMatchesSvc: options?.service === 'memory-core'
                ? options?.providerActivityRecorder === McRecorder
                : options?.providerActivityRecorder === KbRecorder
        });
        return embedBehavior(text, explicitProvider, options);
    };

    const transcript = {};

    // =========================================================================
    // MEMORY CORE SCENARIOS
    // =========================================================================

    // 1. mc.unavailable
    {
        McHealth.clearEmbeddingWriteCanaryProducer();
        McHealth.clearCache();
        const h = await McHealth.healthcheck({freshObservability: false});
        transcript['mc.unavailable'] = projectHealth(h);
    }

    // 2. mc.healthy-and-identity
    {
        McHealth.clearEmbeddingWriteCanaryProducer();
        McHealth.clearCache();
        trackJobCalls.length = 0;

        const cleared = [];
        const started = McHealth.startEmbeddingWriteCanary({
            cadenceMs    : 60000,
            healthyTtlMs : 60000,
            timeoutMs    : 30000,
            runCanary    : async () => ({status: 'healthy'}),
            scheduler    : () => 0,
            clearSchedule: h => cleared.push(h),
            keyFor       : () => 'mc-identity'
        });
        await flush();

        const r1 = await McHealth.healthcheck({freshObservability: false});
        const r2 = await McHealth.healthcheck({freshObservability: false});

        // Degrade behind cached-green and ensure cached payload r1 is untouched
        McHealth.startEmbeddingWriteCanary({
            runCanary    : async () => ({status: 'failed', error: 'provider-failure:EMBEDDING_PROVIDER_ERROR'}),
            keyFor       : () => 'mc-identity-fail'
        });
        await flush();

        const r3 = await McHealth.healthcheck({freshObservability: false});

        transcript['mc.healthy-and-identity'] = {
            returnedProducerShape: Boolean(started && typeof started.gate?.snapshot === 'function' && typeof started.then !== 'function'),
            trackJobCalls        : [...trackJobCalls],
            clearedOnRearm       : [...cleared],
            healthy              : projectHealth(r1),
            detailsIdentitySame  : r1.details === r2.details,
            degradedOverlay      : projectHealth(r3),
            degradedDetailsNew   : r3.details !== r1.details,
            cachedUnmutated      : r1.status === 'healthy' && r1.details.includes('All features are operational')
        };
    }

    // 3. mc.sync-and-async-throw
    {
        McHealth.clearEmbeddingWriteCanaryProducer();
        McHealth.clearCache();
        trackJobCalls.length = 0;

        McHealth.startEmbeddingWriteCanary({
            cadenceMs      : 60000,
            failureTtlMs   : 10000,
            failureTtlMaxMs: 60000,
            runCanary      : () => { throw new Error('sync-boom'); },
            scheduler      : () => 0,
            clearSchedule  : () => {},
            keyFor         : () => 'mc-sync-throw'
        });
        await flush();
        const syncH = await McHealth.healthcheck({freshObservability: false});

        McHealth.clearEmbeddingWriteCanaryProducer();
        McHealth.clearCache();

        McHealth.startEmbeddingWriteCanary({
            cadenceMs      : 60000,
            failureTtlMs   : 10000,
            failureTtlMaxMs: 60000,
            runCanary      : async () => { throw new Error('async-boom'); },
            scheduler      : () => 0,
            clearSchedule  : () => {},
            keyFor         : () => 'mc-async-throw'
        });
        await flush();
        const asyncH = await McHealth.healthcheck({freshObservability: false});

        transcript['mc.sync-and-async-throw'] = {
            sync         : projectHealth(syncH),
            async        : projectHealth(asyncH),
            trackJobCalls: [...trackJobCalls]
        };
    }

    // 4. mc.cadence-disable-and-rearm
    {
        McHealth.clearEmbeddingWriteCanaryProducer();
        McHealth.clearCache();
        let runs = 0;
        const cbs = [], cleared = [];

        McHealth.startEmbeddingWriteCanary({
            cadenceMs    : 60000,
            runCanary    : async () => { runs++; return {status: 'healthy'}; },
            scheduler    : fn => { cbs.push(fn); return 0; },
            clearSchedule: h => cleared.push(h),
            keyFor       : () => 'mc-disable'
        });
        await flush();

        const disableZero = McHealth.startEmbeddingWriteCanary({cadenceMs: 0});
        const disabledH   = await McHealth.healthcheck({freshObservability: false});

        cbs[0]?.();
        await flush();
        const runsAfterFencedTick = runs;

        const disableNeg = McHealth.startEmbeddingWriteCanary({cadenceMs: -10});

        McHealth.startEmbeddingWriteCanary({cadenceMs: 60000});
        await flush();
        const rearmedH = await McHealth.healthcheck({freshObservability: false});

        transcript['mc.cadence-disable-and-rearm'] = {
            disableZero,
            disableNeg,
            cleared,
            runsAfterFencedTick,
            runsAfterRearm: runs,
            disabled      : projectHealth(disabledH),
            rearmed       : projectHealth(rearmedH)
        };
    }

    // 5. mc.handle-zero-and-pairing
    {
        McHealth.clearEmbeddingWriteCanaryProducer();
        const cleared = [];
        McHealth.startEmbeddingWriteCanary({
            runCanary    : async () => ({status: 'healthy'}),
            scheduler    : () => 0,
            clearSchedule: h => cleared.push(['A', h]),
            keyFor       : () => 'mc-pair'
        });
        McHealth.startEmbeddingWriteCanary({
            scheduler    : () => 0,
            clearSchedule: h => cleared.push(['B', h]),
            keyFor       : () => 'mc-pair'
        });
        McHealth.stopEmbeddingWriteCanary();
        await flush();

        transcript['mc.handle-zero-and-pairing'] = {cleared};
    }

    // 6. mc.epoch-fence-post-stop-rearm
    {
        McHealth.clearEmbeddingWriteCanaryProducer();
        let runs = 0;
        const cbs = [];
        const arm = () => McHealth.startEmbeddingWriteCanary({
            runCanary    : async () => { runs++; return {status: 'healthy'}; },
            scheduler    : fn => { cbs.push(fn); return cbs.length - 1; },
            clearSchedule: () => {},
            keyFor       : () => 'mc-epoch'
        });

        arm();
        await flush();
        const staleCb = cbs[0];
        McHealth.stopEmbeddingWriteCanary();
        arm();
        await flush();
        const runsBeforeStale = runs;
        staleCb();
        await flush();
        const runsAfterStale = runs;
        cbs[1]();
        await flush();
        const runsAfterLive = runs;

        transcript['mc.epoch-fence-post-stop-rearm'] = {
            runsBeforeStale,
            runsAfterStale,
            runsAfterLive
        };
    }

    // 7. mc.stale-and-rearm-900-to-30
    {
        McHealth.clearEmbeddingWriteCanaryProducer();
        McHealth.clearCache();
        let t = 1_000_000, settle;

        McHealth.startEmbeddingWriteCanary({
            cadenceMs    : 60000,
            healthyTtlMs : 60000,
            timeoutMs    : 900000,
            runCanary    : async () => ({status: 'healthy'}),
            scheduler    : () => 0,
            clearSchedule: () => {},
            clock        : () => t,
            keyFor       : () => 'mc-900-30'
        });
        await flush();

        t += 400000;
        McHealth.clearCache();
        const deadLoop = await McHealth.healthcheck({freshObservability: false});

        McHealth.startEmbeddingWriteCanary({
            cadenceMs   : 60000,
            healthyTtlMs: 60000,
            timeoutMs   : 900000,
            runCanary   : () => new Promise(resolve => { settle = resolve; }),
            clock       : () => t,
            keyFor      : () => 'mc-900-30'
        });
        await flush();

        t += 60000;
        McHealth.startEmbeddingWriteCanary({
            cadenceMs   : 60000,
            healthyTtlMs: 60000,
            timeoutMs   : 30000,
            clock       : () => t,
            keyFor      : () => 'mc-900-30'
        });
        await flush();
        McHealth.clearCache();
        const afterShortRearm = await McHealth.healthcheck({freshObservability: false});

        settle({status: 'healthy'});
        await flush();

        transcript['mc.stale-and-rearm-900-to-30'] = {
            deadLoop       : projectHealth(deadLoop),
            afterShortRearm: projectHealth(afterShortRearm)
        };
    }

    // 8. mc.rearm-30-to-900-stuck
    {
        McHealth.clearEmbeddingWriteCanaryProducer();
        McHealth.clearCache();
        let t = 1_000_000, settle;

        McHealth.startEmbeddingWriteCanary({
            cadenceMs    : 60000,
            healthyTtlMs : 60000,
            timeoutMs    : 30000,
            runCanary    : async () => ({status: 'healthy'}),
            scheduler    : () => 0,
            clearSchedule: () => {},
            clock        : () => t,
            keyFor       : () => 'mc-30-900'
        });
        await flush();

        t += 400000;
        McHealth.startEmbeddingWriteCanary({
            cadenceMs   : 60000,
            healthyTtlMs: 60000,
            timeoutMs   : 30000,
            runCanary   : () => new Promise(resolve => { settle = resolve; }),
            clock       : () => t,
            keyFor      : () => 'mc-30-900'
        });
        await flush();

        t += 200000;
        McHealth.startEmbeddingWriteCanary({
            cadenceMs   : 60000,
            healthyTtlMs: 60000,
            timeoutMs   : 900000,
            clock       : () => t,
            keyFor      : () => 'mc-30-900'
        });
        await flush();
        McHealth.clearCache();
        const afterLongRearm = await McHealth.healthcheck({freshObservability: false});

        settle({status: 'healthy'});
        await flush();

        transcript['mc.rearm-30-to-900-stuck'] = {
            afterLongRearm: projectHealth(afterLongRearm)
        };
    }

    // 9. mc.clock-swap-rebase
    {
        McHealth.clearEmbeddingWriteCanaryProducer();
        McHealth.clearCache();
        let tA = 1_000_000, tB = 50_000_000, settle;

        McHealth.startEmbeddingWriteCanary({
            cadenceMs    : 60000,
            healthyTtlMs : 60000,
            timeoutMs    : 30000,
            runCanary    : async () => ({status: 'healthy'}),
            scheduler    : () => 0,
            clearSchedule: () => {},
            clock        : () => tA,
            keyFor       : () => 'mc-clock-swap'
        });
        await flush();

        tA += 400000;
        McHealth.startEmbeddingWriteCanary({
            cadenceMs   : 60000,
            healthyTtlMs: 60000,
            timeoutMs   : 30000,
            runCanary   : () => new Promise(resolve => { settle = resolve; }),
            clock       : () => tA,
            keyFor      : () => 'mc-clock-swap'
        });
        await flush();

        tA += 10000; // 10s elapsed on clock A
        McHealth.startEmbeddingWriteCanary({
            cadenceMs   : 60000,
            healthyTtlMs: 60000,
            timeoutMs   : 30000,
            clock       : () => tB,
            keyFor      : () => 'mc-clock-swap'
        });
        await flush();
        McHealth.clearCache();
        const rightAfterSwap = await McHealth.healthcheck({freshObservability: false});

        tB += 25000; // 35s total elapsed > 30s issued budget
        McHealth.clearCache();
        const pastBudgetAfterSwap = await McHealth.healthcheck({freshObservability: false});

        settle({status: 'healthy'});
        await flush();

        transcript['mc.clock-swap-rebase'] = {
            rightAfterSwap     : projectHealth(rightAfterSwap),
            pastBudgetAfterSwap: projectHealth(pastBudgetAfterSwap)
        };
    }

    // 10. mc.pending-backoff-runNow-and-attributed-probe
    {
        McHealth.clearEmbeddingWriteCanaryProducer();
        McHealth.clearCache();
        embedTextCalls.length = 0;
        embedBehavior = async () => new Array(3).fill(0.5);

        const detached = await McHealth.runEmbeddingWriteCanaryNow();
        const directOk = await mcHealthMod.buildEmbeddingWriteCanaryBlock({
            cfg      : {embeddingProvider: 'openAiCompatible', vectorDimension: 3},
            embedText: async (text, provider, options) => {
                embedTextCalls.push({
                    text,
                    explicitProvider  : provider,
                    options,
                    recorderMatchesSvc: options?.providerActivityRecorder === McRecorder
                });
                return [0.1, 0.2, 0.3];
            },
            now      : () => 1000,
            timeoutMs: 1000
        });
        const directRefused = await mcHealthMod.buildEmbeddingWriteCanaryBlock({
            cfg      : {embeddingProvider: 'openAiCompatible', vectorDimension: 3},
            embedText: async () => {
                const err = new Error('refused');
                err.code  = 'ECONNREFUSED';
                throw err;
            },
            now      : () => 1000,
            timeoutMs: 1000
        });

        let resolveFirst, runs = 0;
        McHealth.startEmbeddingWriteCanary({
            cadenceMs      : 60000,
            failureTtlMs   : 30000,
            failureTtlMaxMs: 60000,
            runCanary      : () => {
                runs++;
                if (runs === 1) return new Promise(resolve => { resolveFirst = resolve; });
                return Promise.resolve({status: 'healthy'});
            },
            scheduler    : () => 0,
            clearSchedule: () => {},
            keyFor       : () => 'mc-pending-recover'
        });
        await flush();

        const pendingH = await McHealth.healthcheck({freshObservability: false});
        resolveFirst({status: 'failed', error: 'provider-failure:EMBEDDING_PROVIDER_ERROR'});
        await flush();
        const failedH = await McHealth.healthcheck({freshObservability: false});

        const forced = await McHealth.runEmbeddingWriteCanaryNow();
        const recoveredH = await McHealth.healthcheck({freshObservability: false});

        transcript['mc.pending-backoff-runNow-and-attributed-probe'] = {
            detachedStatus: detached.status,
            directOk      : normalizeProbeBlock(directOk),
            directRefused : normalizeProbeBlock(directRefused),
            embedCalls    : embedTextCalls.map(projectEmbedCall),
            pending       : projectHealth(pendingH),
            failed        : projectHealth(failedH),
            forcedStatus  : forced.status,
            recovered     : projectHealth(recoveredH)
        };
    }

    // =========================================================================
    // KNOWLEDGE BASE SCENARIOS
    // =========================================================================

    // 1. kb.unavailable
    {
        KbHealth.clearEmbeddingProbeProducer();
        KbHealth.clearCache();
        const h = await KbHealth.healthcheck();
        transcript['kb.unavailable'] = projectHealth(h);
    }

    // 2. kb.start-returns-firstTick-promise
    {
        KbHealth.clearEmbeddingProbeProducer();
        KbHealth.clearCache();

        const ret = KbHealth.startEmbeddingProbe({
            cadenceMs    : 1000,
            healthyTtlMs : 1000,
            timeoutMs    : 30000,
            scheduler    : () => 0,
            clearSchedule: () => {},
            keyFor       : () => 'kb-firsttick',
            runProbe     : async () => ({
                status            : 'healthy',
                provider          : 'test-provider',
                dimensions        : 3,
                expectedDimensions: 3,
                durationMs        : 1
            })
        });

        const isPromise = Boolean(ret && typeof ret.then === 'function');
        const resolved  = isPromise ? await ret : null;
        const h         = await KbHealth.healthcheck();

        transcript['kb.start-returns-firstTick-promise'] = {
            isPromise,
            resolvedStatus: resolved?.status ?? null,
            resolvedGate  : resolved?.gate ? {key: resolved.gate.key, cached: resolved.gate.cached, failureStreak: resolved.gate.failureStreak} : null,
            health        : projectHealth(h)
        };
    }

    // 3. kb.sync-and-async-throw
    {
        KbHealth.clearEmbeddingProbeProducer();
        KbHealth.clearCache();

        await KbHealth.startEmbeddingProbe({
            cadenceMs      : 1000,
            timeoutMs      : 30000,
            failureTtlMs   : 10000,
            failureTtlMaxMs: 60000,
            scheduler      : () => 0,
            clearSchedule  : () => {},
            keyFor         : () => 'kb-sync-throw',
            runProbe       : () => { throw new Error('kb-sync-boom'); }
        });
        const syncH = await KbHealth.healthcheck();

        KbHealth.clearEmbeddingProbeProducer();
        KbHealth.clearCache();

        await KbHealth.startEmbeddingProbe({
            cadenceMs      : 1000,
            timeoutMs      : 30000,
            failureTtlMs   : 10000,
            failureTtlMaxMs: 60000,
            scheduler      : () => 0,
            clearSchedule  : () => {},
            keyFor         : () => 'kb-async-throw',
            runProbe       : async () => { throw new Error('kb-async-boom'); }
        });
        const asyncH = await KbHealth.healthcheck();

        transcript['kb.sync-and-async-throw'] = {
            sync : projectHealth(syncH),
            async: projectHealth(asyncH)
        };
    }

    // 4. kb.cadence-disable-and-rearm
    {
        KbHealth.clearEmbeddingProbeProducer();
        KbHealth.clearCache();
        let runs = 0;
        const cbs = [], cleared = [];

        await KbHealth.startEmbeddingProbe({
            cadenceMs    : 1000,
            timeoutMs    : 30000,
            runProbe     : async () => { runs++; return {status: 'healthy'}; },
            scheduler    : fn => { cbs.push(fn); return 0; },
            clearSchedule: h => cleared.push(h),
            keyFor       : () => 'kb-disable'
        });

        const disableZero = KbHealth.startEmbeddingProbe({cadenceMs: 0});
        const disabledH   = await KbHealth.healthcheck();

        await cbs[0]?.();
        const runsAfterFencedTick = runs;

        await KbHealth.startEmbeddingProbe({cadenceMs: 1000, timeoutMs: 30000});
        const rearmedH = await KbHealth.healthcheck();

        transcript['kb.cadence-disable-and-rearm'] = {
            disableZero,
            cleared,
            runsAfterFencedTick,
            runsAfterRearm: runs,
            disabled      : projectHealth(disabledH),
            rearmed       : projectHealth(rearmedH)
        };
    }

    // 5. kb.handle-zero-and-pairing
    {
        KbHealth.clearEmbeddingProbeProducer();
        const cleared = [];
        await KbHealth.startEmbeddingProbe({
            runProbe     : async () => ({status: 'healthy'}),
            scheduler    : () => 0,
            clearSchedule: h => cleared.push(['A', h]),
            keyFor       : () => 'kb-pair'
        });
        await KbHealth.startEmbeddingProbe({
            scheduler    : () => 0,
            clearSchedule: h => cleared.push(['B', h]),
            keyFor       : () => 'kb-pair'
        });
        KbHealth.stopEmbeddingProbe();

        transcript['kb.handle-zero-and-pairing'] = {cleared};
    }

    // 6. kb.epoch-fence-post-stop-rearm
    {
        KbHealth.clearEmbeddingProbeProducer();
        let runs = 0;
        const cbs = [];
        const arm = () => KbHealth.startEmbeddingProbe({
            runProbe     : async () => { runs++; return {status: 'healthy'}; },
            scheduler    : fn => { cbs.push(fn); return cbs.length - 1; },
            clearSchedule: () => {},
            keyFor       : () => 'kb-epoch'
        });

        await arm();
        const staleCb = cbs[0];
        KbHealth.stopEmbeddingProbe();
        await arm();
        const runsBeforeStale = runs;
        await staleCb();
        const runsAfterStale = runs;
        await cbs[1]();
        const runsAfterLive = runs;

        transcript['kb.epoch-fence-post-stop-rearm'] = {
            runsBeforeStale,
            runsAfterStale,
            runsAfterLive
        };
    }

    // 7. kb.rearm-900-to-30-and-30-to-900
    {
        KbHealth.clearEmbeddingProbeProducer();
        KbHealth.clearCache();
        let t = 1_000_000, settle;

        await KbHealth.startEmbeddingProbe({
            cadenceMs    : 1000,
            healthyTtlMs : 1000,
            timeoutMs    : 900000,
            scheduler    : () => 0,
            clearSchedule: () => {},
            clock        : () => t,
            keyFor       : () => 'kb-900-30',
            runProbe     : async () => ({status: 'healthy'})
        });

        t += 400000;
        KbHealth.clearCache();
        const deadLoop = await KbHealth.healthcheck();

        KbHealth.startEmbeddingProbe({
            cadenceMs   : 1000,
            healthyTtlMs: 1000,
            timeoutMs   : 900000,
            clock       : () => t,
            keyFor      : () => 'kb-900-30',
            runProbe    : () => new Promise(resolve => { settle = resolve; })
        });
        await flush();

        t += 60000;
        KbHealth.startEmbeddingProbe({
            cadenceMs   : 1000,
            healthyTtlMs: 1000,
            timeoutMs   : 30000,
            clock       : () => t,
            keyFor      : () => 'kb-900-30'
        });
        await flush();
        KbHealth.clearCache();
        const shortRearmH = await KbHealth.healthcheck();

        settle({status: 'healthy'});
        await flush();

        // Now 30s -> 900s
        KbHealth.clearEmbeddingProbeProducer();
        KbHealth.clearCache();
        t = 1_000_000;

        await KbHealth.startEmbeddingProbe({
            cadenceMs    : 1000,
            healthyTtlMs : 1000,
            timeoutMs    : 30000,
            scheduler    : () => 0,
            clearSchedule: () => {},
            clock        : () => t,
            keyFor       : () => 'kb-30-900',
            runProbe     : async () => ({status: 'healthy'})
        });

        t += 400000;
        KbHealth.startEmbeddingProbe({
            cadenceMs   : 1000,
            healthyTtlMs: 1000,
            timeoutMs   : 30000,
            clock       : () => t,
            keyFor      : () => 'kb-30-900',
            runProbe    : () => new Promise(resolve => { settle = resolve; })
        });
        await flush();

        t += 200000;
        KbHealth.startEmbeddingProbe({
            cadenceMs   : 1000,
            healthyTtlMs: 1000,
            timeoutMs   : 900000,
            clock       : () => t,
            keyFor      : () => 'kb-30-900'
        });
        await flush();
        KbHealth.clearCache();
        const longRearmH = await KbHealth.healthcheck();

        settle({status: 'healthy'});
        await flush();

        transcript['kb.rearm-900-to-30-and-30-to-900'] = {
            deadLoop   : projectHealth(deadLoop),
            shortRearm : projectHealth(shortRearmH),
            longRearm  : projectHealth(longRearmH)
        };
    }

    // 8. kb.clock-swap-rebase
    {
        KbHealth.clearEmbeddingProbeProducer();
        KbHealth.clearCache();
        let tA = 1_000_000, tB = 50_000_000, settle;

        await KbHealth.startEmbeddingProbe({
            cadenceMs    : 1000,
            healthyTtlMs : 1000,
            timeoutMs    : 30000,
            scheduler    : () => 0,
            clearSchedule: () => {},
            clock        : () => tA,
            keyFor       : () => 'kb-clock-swap',
            runProbe     : async () => ({status: 'healthy'})
        });

        tA += 400000;
        KbHealth.startEmbeddingProbe({
            cadenceMs   : 1000,
            healthyTtlMs: 1000,
            timeoutMs   : 30000,
            clock       : () => tA,
            keyFor      : () => 'kb-clock-swap',
            runProbe    : () => new Promise(resolve => { settle = resolve; })
        });
        await flush();

        tA += 10000;
        KbHealth.startEmbeddingProbe({
            cadenceMs   : 1000,
            healthyTtlMs: 1000,
            timeoutMs   : 30000,
            clock       : () => tB,
            keyFor      : () => 'kb-clock-swap'
        });
        await flush();
        KbHealth.clearCache();
        const rightAfterSwap = await KbHealth.healthcheck();

        tB += 25000;
        KbHealth.clearCache();
        const pastBudgetAfterSwap = await KbHealth.healthcheck();

        settle({status: 'healthy'});
        await flush();

        transcript['kb.clock-swap-rebase'] = {
            rightAfterSwap     : projectHealth(rightAfterSwap),
            pastBudgetAfterSwap: projectHealth(pastBudgetAfterSwap)
        };
    }

    // 9. kb.pending-and-attributed-probe
    {
        KbHealth.clearEmbeddingProbeProducer();
        KbHealth.clearCache();
        embedTextCalls.length = 0;

        let resolvePending;
        KbHealth.startEmbeddingProbe({
            cadenceMs    : 1000,
            timeoutMs    : 30000,
            scheduler    : () => 0,
            clearSchedule: () => {},
            keyFor       : () => 'kb-pending',
            runProbe     : () => new Promise(resolve => { resolvePending = resolve; })
        });
        await flush();
        const pendingH = await KbHealth.healthcheck();

        resolvePending({status: 'healthy'});
        await flush();

        const directOk = await kbHealthMod.buildKnowledgeBaseEmbeddingProbeBlock({
            cfg      : {embeddingProvider: 'openAiCompatible', vectorDimension: 3},
            embedText: async (text, provider, options) => {
                embedTextCalls.push({
                    text,
                    explicitProvider  : provider,
                    options,
                    recorderMatchesSvc: options?.providerActivityRecorder === KbRecorder
                });
                return [0.1, 0.2, 0.3];
            },
            now      : () => 2000,
            timeoutMs: 1000
        });

        transcript['kb.pending-and-attributed-probe'] = {
            pending   : projectHealth(pendingH),
            directOk  : normalizeProbeBlock(directOk),
            embedCalls: embedTextCalls.map(projectEmbedCall)
        };
    }

    McHealth.clearEmbeddingWriteCanaryProducer();
    KbHealth.clearEmbeddingProbeProducer();

    process.stdout.write(`__HARNESS_JSON_START__${JSON.stringify(transcript)}__HARNESS_JSON_END__\n`);
    process.exit(0);
}

function executeVariant(repoRoot, baseRef, variant) {
    const raw = execFileSync(process.execPath, [__filename, '--repo', repoRoot, '--base', baseRef, '--worker', variant], {
        cwd      : repoRoot,
        encoding : 'utf8',
        maxBuffer: 16 * 1024 * 1024
    });

    const match = /__HARNESS_JSON_START__([\s\S]*)__HARNESS_JSON_END__/.exec(raw);
    if (!match) {
        throw new Error(`Worker '${variant}' produced no JSON payload:\n${raw}`);
    }

    return JSON.parse(match[1]);
}

function diffTranscripts(expected, actual) {
    const diffs = [];
    const keys  = [...new Set([...Object.keys(expected), ...Object.keys(actual)])].sort();

    for (const key of keys) {
        const left  = JSON.stringify(expected[key], null, 2),
              right = JSON.stringify(actual[key], null, 2);

        if (left !== right) {
            diffs.push({scenario: key, expected: expected[key], actual: actual[key]});
        }
    }

    return diffs;
}

function runCoordinator({repoRoot, baseRef, runMutants}) {
    const oldTranscript = executeVariant(repoRoot, baseRef, 'old'),
          newTranscript = executeVariant(repoRoot, baseRef, 'new'),
          realDiffs     = diffTranscripts(oldTranscript, newTranscript),
          scenarioCount = Object.keys(oldTranscript).length;

    console.log(`[diffharness] repo=${repoRoot} base=${baseRef}`);
    console.log(`[diffharness] scenarios=${scenarioCount}, old-vs-new diffs=${realDiffs.length}`);

    if (realDiffs.length > 0) {
        for (const diff of realDiffs) {
            console.error(`\n[DIFF] ${diff.scenario}`);
            console.error('  OLD:', JSON.stringify(diff.expected));
            console.error('  NEW:', JSON.stringify(diff.actual));
        }
        process.exit(1);
    }

    if (runMutants) {
        let convicted = 0;
        const results = [];

        for (const mutant of MUTANTS) {
            let mutantDiffs;
            let errorMessage = null;

            try {
                const mutantTranscript = executeVariant(repoRoot, baseRef, mutant.id);
                mutantDiffs = diffTranscripts(oldTranscript, mutantTranscript);
            } catch (error) {
                mutantDiffs  = [{scenario: '<crash>', error: error.message}];
                errorMessage = error.message;
            }

            const killed = mutantDiffs.length > 0;
            if (killed) convicted++;

            results.push({
                id         : mutant.id,
                killed,
                scenarios  : mutantDiffs.map(d => d.scenario),
                description: mutant.description,
                error      : errorMessage
            });

            console.log(
                `[mutant] ${killed ? 'CONVICTED' : 'SURVIVED '} ${mutant.id} -> ${mutantDiffs.map(d => d.scenario).join(', ') || '(none)'}`
            );
        }

        console.log(`[diffharness] mutants convicted=${convicted}/${MUTANTS.length}`);
        if (convicted !== MUTANTS.length) {
            process.exit(1);
        }
    }
}

const args = parseCliArgs(process.argv.slice(2));
if (args.workerMode) {
    await runWorker(args.repoRoot, args.baseRef, args.workerMode);
} else {
    runCoordinator(args);
}
```

</details>

— Maryam 🧭

- 2026-12-26T17:24:31Z @neo-gemini-maryam referenced in commit `f10be86` - "chore(health): consolidate MC/KB embedding probe producer and graduate MC HealthService (#2728) (#2733)"
- 2026-12-26T17:24:31Z @neo-gemini-maryam closed this issue

