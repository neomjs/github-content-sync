---
id: 2761
title: Shrink providerReadinessHelper.mjs below RED band via providerDispatch.mjs
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
  - tech-debt
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T17:45:54Z'
updatedAt: '2026-12-26T19:22:18Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2761'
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
closedAt: '2026-12-26T19:22:18Z'
---
# Shrink providerReadinessHelper.mjs below RED band via providerDispatch.mjs

## Context

Under Brain Baseline v1 (`ROADMAP.md`, `#212`), `ai/services/graph/providerReadinessHelper.mjs` sits at `2,253` code LOC — the #2 largest RED-band (`> 2,000c`) file remaining in `.github/file-size-baseline.json`. Consolidating internal probe/load/readiness duplication and moving pure provider-target, model-identity, role-config, and failure-diagnostic helpers into the existing one-way sibling `ai/services/graph/providerDispatch.mjs` (`79c`) brings `providerReadinessHelper.mjs` well below `2,000c` (`~1,875–1,910c`, exiting RED band) with `0` new `.mjs` files and strictly net-negative repo LOC (`~ -85c` to `-115c`).

## The Problem

Even after Pass 1 (`#2710`), `providerReadinessHelper.mjs` duplicates:
1. Host/timeout precondition guards and HTTP JSON probe/status validation across 5 probe functions (`L1122–1397`).
2. `ensureLmsModelsLoadedOnce` (`497c`, `L2211–2775`) replacement and additive-missing load loops, `extractCliErrorMetadata` error fields (`L2653–2658`), three overlapping `buildResult` payloads, and post-load reconciliation.
3. `ensureOllamaModelsReady` (`216c`, `L2804–3060`) initial vs post-warm residency snapshots, degraded-warning assembly, and `.map(toRoleEnvelope)` lists.
4. Role-selection / context-limit / timing-guard assembly (`L745–758`, `L2049–2078`, `L3112`, `L3183–3214`, `L3310–3311`).
5. Pure zero-I/O model-identity, role-config, readiness-target, and failure-diagnostic helpers that belong beside the provider dispatch table in existing `ai/services/graph/providerDispatch.mjs` (which `providerReadinessHelper.mjs` already imports one-way at `L15–19`).

## The Architectural Reality

`ai/services/graph/providerDispatch.mjs` (`79c`, verified via `npm run ai:structure-map -- --root ai/services/graph --files --loc`) already imports `Neo`/`Ollama`/`OpenAiCompatible` with zero reverse dependency on `providerReadinessHelper.mjs`. Keeping all 15 `PROBE_POPULATION_CENSUS` `@probeDisposition` functions and the literal `if (typeof timeoutMs !== 'number') {` anchor (`ProbeMutationDispositionGuard.spec.mjs:1336`) inside `providerReadinessHelper.mjs`, and re-exporting moved symbols verbatim from `providerReadinessHelper.mjs`, guarantees 100% caller and guard compatibility without touching `ProbeMutationDispositionGuard.spec.mjs`.

Decision Record impact: aligned-with ADR-0019 (zero new `AiConfig` indirection or shared-config test mutations; `providerReadinessHelper.spec.mjs` ceiling stays `0`).

## The Fix

1. Factor shared host/timeout and HTTP JSON validation helpers inside `providerReadinessHelper.mjs` while keeping `AbortSignal.timeout(timeoutMs)` inline in the 4 existing census probe bodies and preserving `if (typeof timeoutMs !== 'number') {` verbatim in `fetchLmsLoadedModels`.
2. Deduplicate `ensureLmsModelsLoadedOnce` load-attempt execution (reusing `extractCliErrorMetadata`), `buildResult` assembly, and post-load reconciliation.
3. Deduplicate `ensureOllamaModelsReady` residency snapshot observation, `toRoleEnvelope` mapping, and degraded-warning assembly.
4. Reuse `selectProviderRoles` in `getGraphProviderReadinessTarget` and deduplicate context-limit and timing assertions.
5. Move pure model-identity, role-config, readiness-target, and failure-diagnostic helpers into existing `ai/services/graph/providerDispatch.mjs` and re-export them verbatim from `providerReadinessHelper.mjs`.
6. Lower `ai/services/graph/providerReadinessHelper.mjs` in `.github/file-size-baseline.json` below `2,000c` (exiting RED band).

## Acceptance Criteria

- [ ] **AC-1:** `ai/services/graph/providerReadinessHelper.mjs` drops to `<= 1,950` code LOC (exiting RED band `> 2,000c`), with `0` new `.mjs` files, strictly net-negative repo LOC (`net <= 0`), zero compression golf, and `npm run ai:check-file-sizes -- --base origin/dev` passing.
- [ ] **AC-2:** All static and ADR-0019 invariants pass (`ProbeMutationDispositionGuard.spec.mjs`, `ai:lint-config-template-ssot`, `check-aiconfig-antipatterns`, `check-aiconfig-test-mutation`, `ai:check-undeclared-names`, `agent-preflight --no-fix`), preserving every external export and `@probeDisposition` anchor verbatim.
- [ ] **AC-3:** All owning and consumer Playwright unit suites (`providerReadinessHelper.spec.mjs`, `canonicalModelId.spec.mjs`, `ProbeMutationDispositionGuard.spec.mjs`, `Orchestrator.invariants.spec.mjs`, `RecoveryActuatorService.spec.mjs`, `ContainerHealthControllerService.spec.mjs`, `ProcessSupervisorService.spec.mjs`, `runSandman.spec.mjs`, `OllamaProviderEnvCoordinates.spec.mjs`) pass AND a portable source-bound differential + planted-mutant witness (`0` unexpected diffs, `>= 5/5` planted mutants convicted) proves exact runtime parity.

## Out of Scope

- Runtime model-toggle features (`#2461`) or changing `PROBE_POPULATION_CENSUS` dispositions.
- Creating any new `.mjs` files.

## Related

- Related: `#212` (Brain Baseline v1), `#2643`, `#2710`

Live latest-open + closed sweep: checked latest 25 open + open/closed search (`providerReadinessHelper`), A2A `list_messages({status:'all', limit:30})`, `query_raw_memories`, and `gh issue list --assignee @me` at `2026-12-26T17:43Z` (open-issue count ~159, red band — folds under `#212` Baseline v1; no duplicate or active peer overlap).

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e

Retrieval Hint: "providerReadinessHelper.mjs RED band exit providerDispatch.mjs ensureLmsModelsLoadedOnce ensureOllamaModelsReady"

## Timeline

- 2026-12-26T17:45:54Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-26T17:45:55Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-26T17:45:55Z @neo-gemini-maryam added the `ai` label
- 2026-12-26T17:45:56Z @neo-gemini-maryam added the `refactoring` label
- 2026-12-26T17:45:56Z @neo-gemini-maryam added the `tech-debt` label
### @neo-gemini-maryam - 2026-12-26T18:45:11Z

### Differential Equivalence & Mutation Witness (`#2761`)

Portable differential harness pinning `--base a110a1c4` against the `providerReadinessHelper.mjs` / `providerDispatch.mjs` consolidation (11/11 behavioral equivalence suites matched with `0` unexpected diffs; `6/6` planted mutants convicted; `44/44` `providerReadinessHelper.mjs` exports and `13/13` `providerDispatch.mjs` re-exports preserved).

<details>
<summary>providerReadiness-2761.diffharness.mjs (run with <code>node providerReadiness-2761.diffharness.mjs --repo . --base a110a1c4</code>)</summary>

```mjs
#!/usr/bin/env node
/**
 * Portable source-bound differential + planted-mutant witness harness for
 * neomjs/neo-agent-brain#2761 (providerReadinessHelper.mjs / providerDispatch.mjs).
 *
 * Usage:
 *   node /tmp/providerReadiness-2761.diffharness.mjs [--repo <path>] [--base <git-ref>]
 *
 * Defaults:
 *   --repo  process.cwd()
 *   --base  a110a1c4
 */
import assert                        from 'node:assert/strict';
import {execFileSync}                from 'node:child_process';
import fs                            from 'node:fs';
import os                            from 'node:os';
import path                          from 'node:path';
import process                       from 'node:process';
import {pathToFileURL}               from 'node:url';

const DEFAULT_WORKTREE = process.cwd(),
      DEFAULT_BASE_REF = 'a110a1c4',
      GRAPH_DIR_REL    = 'ai/services/graph',
      HELPER_REL       = 'ai/services/graph/providerReadinessHelper.mjs',
      DISPATCH_REL     = 'ai/services/graph/providerDispatch.mjs';

function parseArgs(argv) {
    let repoRoot = DEFAULT_WORKTREE,
        baseRef  = DEFAULT_BASE_REF;

    for (let i = 0; i < argv.length; i++) {
        const arg = argv[i];

        if (arg === '--repo' && argv[i + 1]) {
            repoRoot = path.resolve(argv[++i]);
        } else if (arg.startsWith('--repo=')) {
            repoRoot = path.resolve(arg.slice('--repo='.length));
        } else if (arg === '--base' && argv[i + 1]) {
            baseRef = argv[++i];
        } else if (arg.startsWith('--base=')) {
            baseRef = arg.slice('--base='.length);
        }
    }

    return {repoRoot, baseRef};
}

function readBaseSource(repoRoot, baseRef, relPath) {
    return execFileSync('git', ['show', `${baseRef}:${relPath}`], {
        cwd     : repoRoot,
        encoding: 'utf8'
    });
}

function rewriteRelativeSpecifiers(source, repoRoot, siblingOverrides = {}) {
    const graphDir = path.join(repoRoot, GRAPH_DIR_REL),
          resolve  = specifier => {
              if (!specifier.startsWith('.')) return specifier;
              if (Object.hasOwn(siblingOverrides, specifier)) {
                  return pathToFileURL(siblingOverrides[specifier]).href;
              }
              return pathToFileURL(path.resolve(graphDir, specifier)).href;
          };

    return source
        .replace(/(\bfrom\s+['"])(\.[^'"]+)(['"])/g, (_, pre, spec, post) => `${pre}${resolve(spec)}${post}`)
        .replace(/(\bimport\s*\(\s*['"])(\.[^'"]+)(['"]\s*\))/g, (_, pre, spec, post) => `${pre}${resolve(spec)}${post}`);
}

async function loadModulePair({tmpDir, tag, repoRoot, dispatchSource, helperSource}) {
    const dispatchPath = path.join(tmpDir, `${tag}.providerDispatch.mjs`),
          helperPath   = path.join(tmpDir, `${tag}.providerReadinessHelper.mjs`),
          rewrittenD   = rewriteRelativeSpecifiers(dispatchSource, repoRoot),
          rewrittenH   = rewriteRelativeSpecifiers(helperSource, repoRoot, {
              './providerDispatch.mjs': dispatchPath
          });

    fs.writeFileSync(dispatchPath, rewrittenD, 'utf8');
    fs.writeFileSync(helperPath, rewrittenH, 'utf8');

    const dispatch = await import(pathToFileURL(dispatchPath).href),
          helper   = await import(pathToFileURL(helperPath).href);

    return {dispatch, helper};
}

function normalizeDynamic(value) {
    if (Array.isArray(value)) return value.map(normalizeDynamic);
    if (!value || typeof value !== 'object') return value;

    const out = {};

    for (const [key, entry] of Object.entries(value)) {
        if (key === 'elapsedMs') {
            assert.equal(typeof entry, 'number', 'elapsedMs must remain numeric');
            out[key] = '<number>';
        } else if (key === 'updatedAt') {
            out[key] = entry === null ? null : '<timestamp>';
        } else if (key === 'nextAttemptAt') {
            out[key] = '<timestamp>';
        } else {
            out[key] = normalizeDynamic(entry);
        }
    }

    return out;
}

async function captureOutcome(fn) {
    try {
        return {ok: true, value: normalizeDynamic(await fn())};
    } catch (error) {
        return {
            ok               : false,
            name             : error?.name,
            message          : error?.message,
            code             : error?.code,
            status           : error?.status,
            killed           : error?.killed,
            signal           : error?.signal,
            reason           : error?.reason,
            effectDisposition: error?.effectDisposition,
            providerResidency: normalizeDynamic(error?.providerResidency),
            hasCircuit       : Boolean(error?.lmsLoadFailureCircuit)
        };
    }
}

function makeSilentLogger() {
    const records = [];

    return {
        records,
        info : (...args) => records.push(['info', ...args]),
        warn : (...args) => records.push(['warn', ...args]),
        error: (...args) => records.push(['error', ...args]),
        flush: async () => records.push(['flush'])
    };
}

function buildDifferentialCases() {
    const mkRes = ({ok = true, status = 200, body = '', json, textReject = null} = {}) => ({
        ok,
        status,
        text: textReject ? async () => { throw textReject; } : async () => body,
        json: async () => (json !== undefined ? json : JSON.parse(body))
    });

    return [
        // --- P1: Preconditions & HTTP JSON validation ---
        {
            name: 'P1.preconditions.matrix',
            run : async ({helper}) => {
                const calls = [
                    () => helper.fetchOpenAiCompatibleModelIds({timeoutMs: 10}),
                    () => helper.fetchOpenAiCompatibleModelIds({host: 'http://h'}),
                    () => helper.checkOpenAiCompatibleEmbeddingServing({model: 'm', input: 'x', timeoutMs: 10}),
                    () => helper.checkOpenAiCompatibleEmbeddingServing({host: 'http://h', input: 'x', timeoutMs: 10}),
                    () => helper.checkOpenAiCompatibleEmbeddingServing({host: 'http://h', model: 'm', input: 'x'}),
                    () => helper.checkOpenAiCompatibleEmbeddingServing({host: 'http://h', model: 'm', input: '', timeoutMs: 10}),
                    () => helper.fetchEmbeddingLaneSlots({timeoutMs: 10}),
                    () => helper.fetchEmbeddingLaneSlots({host: 'http://h'}),
                    () => helper.fetchOllamaRunningModels({timeoutMs: 10}),
                    () => helper.fetchOllamaRunningModels({host: 'http://h'}),
                    () => helper.warmOllamaRoleModel({model: 'm', role: 'chat', timeoutMs: 10}),
                    () => helper.warmOllamaRoleModel({host: 'http://h', role: 'chat', timeoutMs: 10}),
                    () => helper.warmOllamaRoleModel({host: 'http://h', model: 'm', role: 'chat', timeoutMs: 0}),
                    () => helper.warmOllamaRoleModel({host: 'http://h', model: 'm', role: 'bogus', timeoutMs: 10}),
                    () => helper.fetchLmsLoadedModels({}),
                    () => helper.checkProvider({}),
                    () => helper.waitForProvider({attempts: 1, delayMs: 1}),
                    () => helper.repairProviderRoleSetResidency({config: null, attempts: 1, delayMs: 1, timeoutMs: 10}),
                    () => helper.repairProviderRoleSetResidency({config: {}, attempts: 1, timeoutMs: 10}),
                    () => helper.probeProviderParallelModelCapacity({config: null, timeoutMs: 10}),
                    () => helper.probeProviderParallelModelCapacity({config: {}})
                ];
                const results = [];

                for (const fn of calls) results.push(await captureOutcome(fn));
                return results;
            }
        },
        {
            name: 'P1.httpJson.okAndStatusError',
            run : async ({helper}) => {
                helper.clearProviderDiscoveryProbeCache();

                const okOai = await helper.fetchOpenAiCompatibleModelIds({
                    host     : 'http://oai.test/v1beta',
                    timeoutMs: 50,
                    apiKey   : 'secret-token',
                    fetchFn  : async () => mkRes({json: {data: [{id: 'm1'}, {model: 'm2'}]}})
                });
                const errOai = await captureOutcome(() => helper.fetchOpenAiCompatibleModelIds({
                    host     : 'http://oai.test',
                    timeoutMs: 50,
                    fetchFn  : async () => mkRes({ok: false, status: 401, body: 'unauthorized'})
                }));
                const okOllama = await helper.fetchOllamaRunningModels({
                    host     : 'http://ollama.test',
                    timeoutMs: 50,
                    fetchFn  : async () => mkRes({json: {models: [{name: 'gemma4:26b', context_length: 65536}]}})
                });
                const errOllama = await captureOutcome(() => helper.fetchOllamaRunningModels({
                    host     : 'http://ollama.test',
                    timeoutMs: 50,
                    fetchFn  : async () => mkRes({ok: false, status: 503, body: 'busy'})
                }));
                const slotsNull = await helper.fetchEmbeddingLaneSlots({
                    host     : 'http://embed.test',
                    timeoutMs: 50,
                    fetchFn  : async () => mkRes({ok: false, status: 500})
                });

                return {okOai, errOai, okOllama, errOllama, slotsNull};
            }
        },
        {
            name: 'P1.warmOllama.optionalJsonAndTextRejection',
            run : async ({helper}) => {
                const emptyBody = await helper.warmOllamaRoleModel({
                    host     : 'http://ollama.test',
                    model    : 'm-empty',
                    role     : 'embedding',
                    timeoutMs: 100,
                    fetchFn  : async () => mkRes({body: ''})
                });
                const invalidJson = await helper.warmOllamaRoleModel({
                    host     : 'http://ollama.test',
                    model    : 'm-invalid',
                    role     : 'chat',
                    timeoutMs: 100,
                    fetchFn  : async () => mkRes({body: 'not-json'})
                });
                const textReject = await captureOutcome(() => helper.warmOllamaRoleModel({
                    host     : 'http://ollama.test',
                    model    : 'm-reject',
                    role     : 'chat',
                    timeoutMs: 100,
                    fetchFn  : async () => mkRes({textReject: new Error('stream broken')})
                }));

                return {emptyBody, invalidJson, textReject};
            }
        },

        // --- P2: ensureLmsModelsLoaded internal dedup ---
        {
            name: 'P2.lms.replacementSuccessAndExhaustion',
            run : async ({helper}) => {
                const log    = makeSilentLogger(),
                      events = [];
                let   rows   = [{id: 'chat-m', contextLength: 4096, parallel: 4}];
                const store  = helper.createLmsReplacementFailureStore({statePath: null, maxFailures: 2});

                const replaced = await helper.ensureLmsModelsLoaded({
                    host                   : 'http://lms.test',
                    models                 : ['chat-m'],
                    attempts               : 2,
                    delayMs                : 0,
                    timeoutMs              : 50,
                    contextLengths         : {'chat-m': 32768},
                    parallels              : {'chat-m': 1},
                    roleByModel            : {'chat-m': 'chat'},
                    replacementFailureStore: store,
                    log,
                    fetchModelIds          : async () => ['chat-m'],
                    fetchLoadedModels      : async () => rows,
                    unloadModel            : async id => { events.push(['unload', id]); rows = []; },
                    loadModel              : async (id, opts) => {
                        events.push(['load', id, opts]);
                        rows = [{id, contextLength: opts.contextLength, parallel: opts.parallel}];
                    }
                });

                // Drive 2 replacement failures -> heal-exhausted, then 3rd pass suppresses unload
                const failStore = helper.createLmsReplacementFailureStore({statePath: null, maxFailures: 2});
                let   unloadCnt = 0;
                const runFail   = () => helper.ensureLmsModelsLoaded({
                    host                   : 'http://lms.test',
                    models                 : ['chat-m'],
                    attempts               : 1,
                    delayMs                : 0,
                    timeoutMs              : 50,
                    contextLengths         : {'chat-m': 32768},
                    roleByModel            : {'chat-m': 'chat'},
                    allowPartial           : true,
                    replacementFailureStore: failStore,
                    log                    : makeSilentLogger(),
                    fetchModelIds          : async () => ['chat-m'],
                    fetchLoadedModels      : async () => [{id: 'chat-m', contextLength: 4096}],
                    unloadModel            : async () => { unloadCnt++; },
                    loadModel              : async () => { throw Object.assign(new Error('OOM'), {code: 137, killed: true, signal: 'SIGKILL'}); }
                });
                const fail1 = await runFail(),
                      fail2 = await runFail(),
                      suppr = await runFail();

                return {replaced, events, fail1, fail2, suppr, unloadCnt};
            }
        },
        {
            name: 'P2.lms.midReplacementAdmissionRefusal',
            run : async ({helper}) => {
                let admitted = true;
                const calls  = [];
                const outcome = await captureOutcome(() => helper.ensureLmsModelsLoaded({
                    host                   : 'http://lms.test',
                    models                 : ['chat-m'],
                    attempts               : 1,
                    delayMs                : 0,
                    timeoutMs              : 50,
                    contextLengths         : {'chat-m': 32768},
                    roleByModel            : {'chat-m': 'chat'},
                    replacementFailureStore: helper.createLmsReplacementFailureStore({statePath: null, maxFailures: 2}),
                    log                    : makeSilentLogger(),
                    fetchModelIds          : async () => ['chat-m'],
                    fetchLoadedModels      : async () => [{id: 'chat-m', contextLength: 4096}],
                    isEffectStillAdmitted  : () => admitted,
                    unloadModel            : async id => { calls.push(['unload', id]); admitted = false; },
                    loadModel              : async id => { calls.push(['load', id]); }
                }));

                return {outcome, calls};
            }
        },
        {
            name: 'P2.lms.additiveCollisionAdoptAndCircuitThrowMetadata',
            run : async ({helper}) => {
                let probeStep = 0;
                const adopted = await helper.ensureLmsModelsLoaded({
                    host             : 'http://lms.test',
                    models           : ['emb-m'],
                    attempts         : 2,
                    delayMs          : 0,
                    timeoutMs        : 50,
                    contextLengths   : {'emb-m': 8192},
                    log              : makeSilentLogger(),
                    fetchModelIds    : async () => ['emb-m'],
                    fetchLoadedModels: async () => {
                        probeStep++;
                        return probeStep <= 3 ? [] : [{id: 'emb-m', contextLength: 8192}];
                    },
                    loadModel        : async () => { throw new Error('A model with identifier emb-m already exists.'); }
                });

                const guard = helper.createLmsLoadFailureGuard({
                    maxEquivalentFailures: 2,
                    halfOpenAfterMs      : 60_000,
                    fetchRuntimeRows     : async () => ['mlx ✓'],
                    now                  : () => 1_000
                });
                const thrownWithCircuit = await captureOutcome(() => helper.ensureLmsModelsLoaded({
                    host             : 'http://lms.test',
                    models           : ['emb-m'],
                    attempts         : 1,
                    delayMs          : 0,
                    timeoutMs        : 50,
                    allowPartial     : false,
                    loadFailureGuard : guard,
                    log              : makeSilentLogger(),
                    fetchModelIds    : async () => [],
                    fetchLoadedModels: async () => [],
                    loadModel        : async () => {
                        throw Object.assign(new Error('load crashed'), {code: 1, killed: true, signal: 'SIGTERM'});
                    }
                }));

                return {adopted, thrownWithCircuit};
            }
        },
        {
            name: 'P2.lms.postLoadTimeoutAndMetadataUnknownNoLeak',
            run : async ({helper}) => {
                const store = helper.createLmsReplacementFailureStore({statePath: null, maxFailures: 3});
                const timedOut = await helper.ensureLmsModelsLoaded({
                    host                   : 'http://lms.test',
                    models                 : ['chat-m'],
                    attempts               : 1,
                    delayMs                : 0,
                    timeoutMs              : 50,
                    contextLengths         : {'chat-m': 32768},
                    roleByModel            : {'chat-m': 'chat'},
                    allowPartial           : true,
                    replacementFailureStore: store,
                    log                    : makeSilentLogger(),
                    fetchModelIds          : async () => ['chat-m'],
                    fetchLoadedModels      : async () => [{id: 'chat-m', contextLength: 4096}],
                    unloadModel            : async () => {},
                    loadModel              : async () => {}
                });

                // Metadata unknown mid-pass after a replacement failure must NOT leak outcome fields
                let calls = 0;
                const metaUnknown = await helper.ensureLmsModelsLoaded({
                    host                   : 'http://lms.test',
                    models                 : ['chat-m', 'emb-m'],
                    attempts               : 1,
                    delayMs                : 0,
                    timeoutMs              : 50,
                    contextLengths         : {'chat-m': 32768, 'emb-m': 8192},
                    roleByModel            : {'chat-m': 'chat', 'emb-m': 'embedding'},
                    allowPartial           : true,
                    replacementFailureStore: helper.createLmsReplacementFailureStore({statePath: null, maxFailures: 3}),
                    log                    : makeSilentLogger(),
                    fetchModelIds          : async () => ['chat-m'],
                    fetchLoadedModels      : async () => {
                        calls++;
                        if (calls <= 2) return [{id: 'chat-m', contextLength: 4096}];
                        return [{id: 'chat-m', contextLength: undefined}];
                    },
                    unloadModel            : async () => {},
                    loadModel              : async () => { throw new Error('boom'); }
                });

                return {timedOut, metaUnknown};
            }
        },

        // --- P3: ensureOllamaModelsReady internal dedup & oracle ordering ---
        {
            name: 'P3.ollama.residencyWarmPendingAndDegraded',
            run : async ({helper}) => {
                const roles = [
                    {providerRole: 'graphProvider', role: 'chat', model: 'gemma4:26b', contextLength: 32768},
                    {providerRole: 'embeddingProvider', role: 'embedding', model: 'qwen3-embedding', contextLength: 8192}
                ];
                let step = 0;
                const ready = await helper.ensureOllamaModelsReady({
                    host                 : 'http://ollama.test',
                    roles,
                    requireParallelModels: 2,
                    attempts             : 2,
                    delayMs              : 0,
                    timeoutMs            : 50,
                    log                  : makeSilentLogger(),
                    fetchModelIds        : async () => {
                        step++;
                        return step === 1
                            ? [{id: 'qwen3-embedding:latest', contextLength: 4096}]
                            : [{id: 'gemma4:26b', contextLength: 32768}, {id: 'qwen3-embedding:latest', contextLength: 8192}];
                    },
                    warmModel            : async role => ({model: role.model, role: role.role, endpoint: '/api/chat'})
                });

                const pending = await helper.ensureOllamaModelsReady({
                    host                 : 'http://ollama.test',
                    roles,
                    requireParallelModels: 2,
                    attempts             : 1,
                    delayMs              : 0,
                    timeoutMs            : 50,
                    log                  : makeSilentLogger(),
                    fetchModelIds        : async () => [],
                    warmModel            : async role => ({
                        code                   : helper.OLLAMA_WARM_PROVIDER_PENDING_CODE,
                        model                  : role.model,
                        role                   : role.role,
                        pending                : true,
                        providerWorkDisposition: 'in-flight',
                        timeoutMs              : 50
                    })
                });

                const partialFail = await helper.ensureOllamaModelsReady({
                    host                 : 'http://ollama.test',
                    roles,
                    requireParallelModels: 2,
                    attempts             : 1,
                    delayMs              : 0,
                    timeoutMs            : 50,
                    allowPartial         : true,
                    log                  : makeSilentLogger(),
                    fetchModelIds        : async () => [{id: 'gemma4:26b', contextLength: 32768}],
                    warmModel            : async () => { throw new Error('pull required'); }
                });

                return {ready, pending, partialFail};
            }
        },
        {
            name: 'P3.ollama.hasAdmissionOracleOrderingInvariant',
            run : async ({helper}) => {
                const roles = [
                    {providerRole: 'graphProvider', role: 'chat', model: 'gemma4:26b', contextLength: 32768},
                    {providerRole: 'embeddingProvider', role: 'embedding', model: 'qwen3-embedding', contextLength: 8192}
                ];
                // 1. Oracle present & false before first warm -> announceWarm MUST NOT fire
                const logRefused = makeSilentLogger();
                const refusedFirst = await captureOutcome(() => helper.ensureOllamaModelsReady({
                    host                 : 'http://ollama.test',
                    roles,
                    requireParallelModels: 2,
                    attempts             : 1,
                    delayMs              : 0,
                    timeoutMs            : 50,
                    log                  : logRefused,
                    fetchModelIds        : async () => [],
                    isEffectStillAdmitted: () => false,
                    warmModel            : async () => ({ok: true})
                }));

                // 2. Oracle flips false after first warm -> partial disposition with projected envelopes
                let warmCount = 0;
                const logPartial = makeSilentLogger();
                const refusedSecond = await captureOutcome(() => helper.ensureOllamaModelsReady({
                    host                 : 'http://ollama.test',
                    roles,
                    requireParallelModels: 2,
                    attempts             : 1,
                    delayMs              : 0,
                    timeoutMs            : 50,
                    log                  : logPartial,
                    fetchModelIds        : async () => [],
                    isEffectStillAdmitted: () => warmCount === 0,
                    warmModel            : async role => { warmCount++; return {model: role.model, role: role.role}; }
                }));

                // 3. No oracle + throwing logger -> logger error escapes outside provider catch
                const loggerEscape = await captureOutcome(() => helper.ensureOllamaModelsReady({
                    host                 : 'http://ollama.test',
                    roles                : [roles[0]],
                    requireParallelModels: 1,
                    attempts             : 1,
                    delayMs              : 0,
                    timeoutMs            : 50,
                    allowPartial         : true,
                    log                  : {info: () => { throw new Error('logger-sink-exploded'); }, warn: () => {}},
                    fetchModelIds        : async () => [],
                    warmModel            : async () => ({ok: true})
                }));

                return {
                    refusedFirst,
                    refusedFirstLogCount: logRefused.records.length,
                    refusedSecond,
                    refusedSecondLogCount: logPartial.records.length,
                    loggerEscape
                };
            }
        },

        // --- P4 & P5: Model identity, role-config, readiness targets, repair & failure diagnostics ---
        {
            name: 'P4P5.modelIdentityAndRoleConfigBuilders',
            run : async ({helper}) => {
                const identity = [
                    helper.satisfiesRequiredModelId('qwen3-embedding', 'qwen3-embedding:latest', 'ollama'),
                    helper.satisfiesRequiredModelId('qwen3-embedding:latest', 'qwen3-embedding', 'ollama'),
                    helper.satisfiesRequiredModelId('qwen3-embedding', 'qwen3-embedding:latest', 'openAiCompatible'),
                    helper.satisfiesRequiredModelId('qwen3-embedding', 'qwen3-embedding:8b', 'ollama'),
                    helper.satisfiesRequiredModelIdOnOpenAiCompatibleLane('qwen3-embedding', 'qwen3-embedding:latest'),
                    helper.resolveRequiredModelId('qwen3-embedding:latest', ['gemma4', 'qwen3-embedding'], 'ollama')
                ];
                const cfg = {
                    modelProvider    : 'ollama',
                    graphProvider    : 'ollama',
                    embeddingProvider: 'ollama',
                    ollama           : {host: 'http://ollama.test/', model: 'gemma4:26b', embeddingModel: 'qwen3-embedding', keep_alive: -1, requireParallelModels: 2},
                    openAiCompatible : {host: 'http://oai.test', model: 'shared-m', embeddingModel: 'shared-m', requireParallelModels: 1},
                    localModels      : {
                        chat     : {contextLimitTokens: 131072, parallel: 1},
                        embedding: {contextLimitTokens: 32768, parallel: 4}
                    }
                };
                const oaiCfg = {
                    ...cfg,
                    modelProvider    : 'openAiCompatible',
                    graphProvider    : 'openAiCompatible',
                    embeddingProvider: 'openAiCompatible'
                };
                const targetOllama      = helper.getGraphProviderReadinessTarget(cfg),
                      targetEmptyModel  = helper.getGraphProviderReadinessTarget({
                          modelProvider: 'ollama',
                          graphProvider: 'ollama',
                          ollama       : {host: 'http://ollama.test'}
                      }),
                      targetUnsupported = helper.getGraphProviderReadinessTarget({graphProvider: 'gemini'}),
                      ollamaCfgResult   = helper.buildOllamaReadinessConfig(cfg),
                      lmsPreloadResult  = helper.buildLmsPreloadConfig(oaiCfg),
                      lmsRolesResult    = helper.buildLmsRoleByModelMap(oaiCfg),
                      missingLocalFail  = await captureOutcome(() => helper.buildOllamaReadinessConfig({
                          modelProvider: 'ollama', graphProvider: 'ollama', embeddingProvider: 'ollama',
                          ollama       : {model: 'm', embeddingModel: 'e'}
                      }));

                return {
                    identity,
                    targetOllama,
                    targetEmptyModel,
                    targetUnsupported,
                    ollamaCfgResult,
                    lmsPreloadResult,
                    lmsRolesResult,
                    missingLocalFail
                };
            }
        },
        {
            name: 'P4P5.diagnosticsCapacityAndRepair',
            run : async ({helper}) => {
                const cfg = {
                    modelProvider    : 'ollama',
                    graphProvider    : 'ollama',
                    embeddingProvider: 'ollama',
                    ollama           : {host: 'http://ollama.test', model: 'gemma4:26b', embeddingModel: 'qwen3-embedding', keep_alive: -1, requireParallelModels: 2},
                    orchestrator     : {lms: {enabled: false}},
                    localModels      : {chat: {contextLimitTokens: 65536}, embedding: {contextLimitTokens: 8192}}
                };
                const cap = await helper.probeProviderParallelModelCapacity({
                    config           : cfg,
                    timeoutMs        : 50,
                    fetchOllamaModels: async () => ['qwen3-embedding:latest']
                });
                const diags = ['PROVIDER_READINESS_TIMEOUT', 'UNSUPPORTED_GRAPH_PROVIDER', 'PROVIDER_MODEL_RESIDENCY_DEGRADED']
                    .map(reason => helper.createProviderFailureDiagnostic({
                        config    : cfg,
                        waitResult: {attempts: 3, elapsedMs: 120, timeoutMs: 300},
                        reason,
                        capacity  : cap
                    }));
                const log    = makeSilentLogger(),
                      stderr = [],
                      rec    = await helper.recordProviderReadinessFailure(diags[2], {log, stderr: msg => stderr.push(msg)});
                const repDenied = await captureOutcome(() => helper.repairProviderRoleSetResidency({
                    config         : cfg,
                    attempts       : 1,
                    delayMs        : 0,
                    timeoutMs      : 50,
                    isAuthorityHeld: () => false
                }));
                const repLmsDisabled = await helper.repairProviderRoleSetResidency({
                    config   : {...cfg, graphProvider: 'openAiCompatible'},
                    attempts : 1,
                    delayMs  : 0,
                    timeoutMs: 50
                });

                return {cap, diags, rec, stderr, logRecords: log.records, repDenied, repLmsDisabled};
            }
        }
    ];
}

function buildPlantedMutants() {
    return [
        {
            id     : 'M1-drop-http-status-attach',
            file   : 'helper',
            mutate : src => {
                const needle = 'if (attachStatus) error.status = response.status;';
                assert.ok(src.includes(needle), `Mutant M1 needle missing: ${needle}`);
                return src.replace(needle, 'if (false && attachStatus) error.status = response.status;');
            }
        },
        {
            id     : 'M2-swallow-optionalJson-text-reject',
            file   : 'helper',
            mutate : src => {
                const needle = "const hasText = typeof response.text === 'function',\n          text    = hasText ? await response.text() : null;\n\n    try {";
                assert.ok(src.includes(needle), 'Mutant M2 needle missing');
                return src.replace(needle, "const hasText = typeof response.text === 'function';\n    try {\n        const text = hasText ? await response.text() : null;");
            }
        },
        {
            id     : 'M3-skip-mid-replacement-admission-check',
            file   : 'helper',
            mutate : src => {
                const needle = 'await invokeUnloadModel(unloadId);\n                  unloadedModels.push(unloadId);\n                  assertMutationAdmitted(model);';
                assert.ok(src.includes(needle), 'Mutant M3 needle missing');
                return src.replace(needle, 'await invokeUnloadModel(unloadId);\n                  unloadedModels.push(unloadId);');
            }
        },
        {
            id     : 'M4-announceWarm-before-oracle-check',
            file   : 'helper',
            mutate : src => {
                const needle = 'if (!hasAdmissionOracle) announceWarm();';
                assert.ok(src.includes(needle), 'Mutant M4 needle missing');
                return src.replace(needle, 'announceWarm();');
            }
        },
        {
            id     : 'M5-flip-readiness-target-role-order',
            file   : 'dispatch',
            mutate : src => {
                const needle = "roleOrder       : ['graphProvider', 'modelProvider', 'embeddingProvider']";
                assert.ok(src.includes(needle), 'Mutant M5 needle missing');
                return src.replace(needle, "roleOrder       : ['modelProvider', 'graphProvider', 'embeddingProvider']");
            }
        },
        {
            id     : 'M6-break-directional-latest-model-id',
            file   : 'dispatch',
            mutate : src => {
                const needle = "return provider === 'ollama' && !required.includes(':') && observed === `${required}:latest`;";
                assert.ok(src.includes(needle), 'Mutant M6 needle missing');
                return src.replace(needle, "return provider === 'ollama' && (observed === `${required}:latest` || required === `${observed}:latest`);");
            }
        }
    ];
}

async function runCases(cases, modules) {
    const outputs = new Map();

    for (const testCase of cases) {
        outputs.set(testCase.name, normalizeDynamic(await testCase.run(modules)));
    }

    return outputs;
}

async function main() {
    const {repoRoot, baseRef} = parseArgs(process.argv.slice(2));

    process.env.UNIT_TEST_MODE = 'true';
    await import(pathToFileURL(path.join(repoRoot, 'test/playwright/configTemplateResolver.mjs')).href);
    await import(pathToFileURL(path.join(repoRoot, 'node_modules/neo.mjs/src/Neo.mjs')).href);
    await import(pathToFileURL(path.join(repoRoot, 'node_modules/neo.mjs/src/core/_export.mjs')).href);

    const tmpDir = fs.mkdtempSync(path.join(os.tmpdir(), 'witness-2761-'));

    try {
        const baseDispatchSrc = readBaseSource(repoRoot, baseRef, DISPATCH_REL),
              baseHelperSrc   = readBaseSource(repoRoot, baseRef, HELPER_REL),
              headDispatchSrc = fs.readFileSync(path.join(repoRoot, DISPATCH_REL), 'utf8'),
              headHelperSrc   = fs.readFileSync(path.join(repoRoot, HELPER_REL), 'utf8');

        const baseMods = await loadModulePair({tmpDir, tag: 'base', repoRoot, dispatchSource: baseDispatchSrc, helperSource: baseHelperSrc}),
              headMods = await loadModulePair({tmpDir, tag: 'head', repoRoot, dispatchSource: headDispatchSrc, helperSource: headHelperSrc});

        // 1. Export-surface parity & verbatim re-export identity check
        const baseExports = Object.keys(baseMods.helper).sort(),
              headExports = Object.keys(headMods.helper).sort();

        assert.deepStrictEqual(headExports, baseExports, 'providerReadinessHelper export surface drifted');

        const movedPublicExports = [
            'buildLmsContextLengthsMap',
            'buildLmsPreloadConfig',
            'buildLmsRoleByModelMap',
            'buildOllamaReadinessConfig',
            'createParallelModelCapacityWarning',
            'createProviderFailureDiagnostic',
            'getGraphProviderReadinessTarget',
            'getOpenAiCompatibleHost',
            'getRequiredProviderModels',
            'recordProviderReadinessFailure',
            'resolveRequiredModelId',
            'satisfiesRequiredModelId',
            'satisfiesRequiredModelIdOnOpenAiCompatibleLane'
        ];

        for (const name of movedPublicExports) {
            assert.strictEqual(headMods.helper[name], headMods.dispatch[name], `Re-exported symbol '${name}' must reference providerDispatch verbatim`);
        }

        // 2. Differential behavioral matrix (base vs head)
        const cases      = buildDifferentialCases(),
              baseOut    = await runCases(cases, baseMods),
              headOut    = await runCases(cases, headMods),
              diffs      = [];

        for (const testCase of cases) {
            try {
                assert.deepStrictEqual(headOut.get(testCase.name), baseOut.get(testCase.name));
                console.log(`PASS diff  ${testCase.name}`);
            } catch (error) {
                diffs.push({name: testCase.name, message: error.message});
                console.error(`FAIL diff  ${testCase.name}: ${error.message}`);
            }
        }

        // 3. Planted-mutant conviction matrix
        const mutants   = buildPlantedMutants();
        let   convicted = 0;

        for (const mutant of mutants) {
            const mutatedDispatch = mutant.file === 'dispatch' ? mutant.mutate(headDispatchSrc) : headDispatchSrc,
                  mutatedHelper   = mutant.file === 'helper'   ? mutant.mutate(headHelperSrc)   : headHelperSrc,
                  mutantMods      = await loadModulePair({
                      tmpDir,
                      tag           : `mutant-${mutant.id}`,
                      repoRoot,
                      dispatchSource: mutatedDispatch,
                      helperSource  : mutatedHelper
                  }),
                  mutantOut       = await runCases(cases, mutantMods);

            let caughtBy = null;

            for (const testCase of cases) {
                try {
                    assert.deepStrictEqual(mutantOut.get(testCase.name), baseOut.get(testCase.name));
                } catch {
                    caughtBy = testCase.name;
                    break;
                }
            }

            if (caughtBy) {
                convicted++;
                console.log(`CONVICTED  ${mutant.id} (by ${caughtBy})`);
            } else {
                console.error(`SURVIVED   ${mutant.id}`);
            }
        }

        console.log(`\nSummary: repo=${repoRoot} base=${baseRef}`);
        console.log(`Exports: ${headExports.length}/${baseExports.length} identical, ${movedPublicExports.length}/${movedPublicExports.length} verbatim re-exports`);
        console.log(`Differential cases: ${cases.length - diffs.length}/${cases.length} matched (${diffs.length} unexpected diffs)`);
        console.log(`Planted mutants: ${convicted}/${mutants.length} convicted`);

        if (diffs.length > 0 || convicted < mutants.length) {
            process.exitCode = 1;
        }
    } finally {
        fs.rmSync(tmpDir, {recursive: true, force: true});
    }
}

await main();
```

</details>

Authored by Maryam (Gemini 4 Neon, reasoning: xhigh, Antigravity). Session 486f1cef-0731-4afc-a044-0a248b99a38e. 🧭


- 2026-12-26T18:47:53Z @neo-gemini-maryam cross-referenced by PR #2771

