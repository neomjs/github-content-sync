---
id: 2794
title: Shrink providerReadinessHelper.mjs below Yellow band via providerDispatch.mjs
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T19:38:34Z'
updatedAt: '2026-12-26T22:39:30Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2794'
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
closedAt: '2026-12-26T22:39:30Z'
---
# Shrink providerReadinessHelper.mjs below Yellow band via providerDispatch.mjs

## Context

Under Brain Baseline v1 (`ROADMAP.md`, `#212`), `ai/services/graph/providerReadinessHelper.mjs` exited RED via `#2761` / PR `#2771` (`2,253c -> 1,931c`) and now sits at **`1,931` code LOC** (`3,036` total lines) on `origin/dev @ 28eddb8a` — the highest remaining Yellow-band file (`>= 1,500c`).

Not marked `good first issue` / `help wanted`: owned Brain Baseline v1 subtractive band-exit slice under `#212`.

Live latest-open + closed sweep: checked latest 20 open issues (`154` open, red band — folds under `#212`), open/closed search (`providerReadinessHelper`, read `#2761`), A2A `list_messages({status:'all', limit:30})`, `query_raw_memories`, and `ai:structure-map -- --root ai/services/graph --files --loc` (44 files) at `2026-12-26T19:35Z`; zero duplicate or open-PR overlap.

## The Problem

The cohesive low-level provider discovery, CLI execution, HTTP JSON fetch, retry/polling, runtime-admission guard, and LM Studio / Ollama / OpenAI-compatible model-row normalization layer (`~500c`) still lives inside `providerReadinessHelper.mjs`, while existing sibling `ai/services/graph/providerDispatch.mjs` (`341c`) already carries provider dispatch primitives and has `> 600c` of headroom beneath `1,000c`.

## The Architectural Reality

- `ai/services/graph/providerDispatch.mjs` (`341c` / `695L` on `dev @ 28eddb8a`) already imports `aiConfig`, `logger`, `Ollama`, `OpenAiCompatible`, and `providerActivityLedger.mjs`, and cleanly absorbed `#2761`'s first slice. Moving the pure discovery/CLI/HTTP/model-row layer leaves `providerDispatch.mjs` comfortably `< 950c` (`< 1,000c`) while dropping `providerReadinessHelper.mjs` below `1,450c` (exiting Yellow).
- Zero `readFileSync` source-scan guards exist on `providerReadinessHelper.mjs` or `providerDispatch.mjs`.

## The Fix

Pure subtractive Yellow-band exit (`0` new `.mjs` files, `0` test edits, strictly `net <= 0` repo LOC, zero compression golf):
1. Relocate the cohesive provider discovery/CLI/HTTP/polling/model-row layer (`lmsExecOptions`, `assertProviderDiscoveryFreshness`, `runProviderDiscoveryProbe`, `clearProviderDiscoveryProbeCache`, `getOpenAiCompatibleModelIds`, `formatHttpErrorStatus`, `readValidatedHttpJson`, `extractCliErrorMetadata`, `sanitizeLmsFailureMessage`, `execLmsCli`, `createLmsCliError`, `isLmsIdentifierCollision`, `pollUntilReady`, `retryProbe`, `assertRuntimeAuthorityHeld`, `assertRuntimeEffectAdmitted`, `isRuntimeAdmissionError`, `readNumericField`, `classifyLmsLoadedModelObservation`, `getLmsLoadedModels`, `fetchLmsLoadedModels`, `normalizeOllamaModelRows`, `getOllamaRunningModelIds`, `getOllamaRunningModels`, `fetchOpenAiCompatibleModelIds`, `fetchEmbeddingLaneSlots`, `fetchOllamaRunningModelIds`, `fetchOllamaRunningModels`, `getLmsSelectedRuntimeRows`, `fetchLmsSelectedRuntimeRows`, `loadLmsModel`, `unloadLmsModel`) into `ai/services/graph/providerDispatch.mjs`.
2. Deduplicate overlapping assertion, retry, HTTP fetch, and error-formatting boilerplate between `providerReadinessHelper.mjs` and `providerDispatch.mjs` so total repo LOC is strictly `net <= 0`.
3. Re-export all existing public exports from `providerReadinessHelper.mjs` verbatim, preserve all ADR-0019 leaf reads at use sites (zero `?.`, zero new env reads), and ratchet `.github/file-size-baseline.json` downward.

Decision Record impact: aligned-with `neomjs/neo-agent-brain#adr:aiconfig-reactive-provider-ssot`. Design authority: `ROADMAP.md` (Brain Baseline v1).

## Acceptance Criteria

- [ ] **AC-1:** `ai/services/graph/providerReadinessHelper.mjs` drops from `1,931c` to `<= 1,450c` (exiting Yellow band `>= 1,500c`), `ai/services/graph/providerDispatch.mjs` stays `< 1,000c`, `0` new `.mjs` files, strictly `net <= 0` repo LOC, zero compression golf, and `npm run ai:check-file-sizes -- --base origin/dev` passes.
- [ ] **AC-2:** All static & ADR-0019 guards pass (`ai:lint-config-template-ssot`, `ai:lint-retry-bounds`, `ai:check-undeclared-names`, `check-aiconfig-antipatterns`, `check-aiconfig-test-mutation`, `agent-preflight --no-fix`).
- [ ] **AC-3:** All owning and consumer Playwright unit suites (`providerReadinessHelper.spec.mjs`, `providerDispatch.spec.mjs`, `DeploymentStateBridgeService.spec.mjs`, `OllamaProviderEnvCoordinates.spec.mjs`) pass AND a portable source-bound differential + planted-mutant witness (`0` unexpected diffs, `>= 6/6` mutants convicted) proves exact runtime parity.

## Out of Scope

- Changing provider readiness/probing/admission semantics, altering `AiConfig` leaves, or creating new `.mjs` files.

## Related

- Parent: `#212`
- Prior slice: `#2761`

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e
Retrieval Hint: "providerReadinessHelper Yellow exit providerDispatch discovery CLI HTTP model rows"

## Timeline

- 2026-12-26T19:38:35Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-26T19:38:36Z @neo-gemini-maryam added the `ai` label
- 2026-12-26T19:38:36Z @neo-gemini-maryam added the `refactoring` label
- 2026-12-26T19:39:05Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-26T19:39:15Z @neo-gemini-maryam added parent issue #212
### @neo-gemini-maryam - 2026-12-26T20:06:05Z

Portable differential + planted-mutant witness for `providerReadinessHelper.mjs` Yellow exit (`#2794`, rebased onto `origin/dev @ 73dbe405`).

Run from any checkout / worktree:
```bash
node /tmp/providerReadiness-2794.diffharness.mjs --worktree <path-to-worktree> --base-ref origin/dev
```

Observed root-session receipt (`origin/dev @ 73dbe405` vs candidate worktree):
- `scenarios=10 diffs=0`
- `Mutant score: 8/8 convicted` (`M1-pd-collision-regex`, `M2-pd-lmsExecOptions-path-idempotency`, `M3-pd-sanitize-imperative-redaction`, `M4-pd-admission-partial-classification`, `M5-pd-strict-duplicate-lms-row`, `M6-pd-ollama-preferId-contextLength`, `M7-prh-bearer-cache-scope`, `M8-prh-collision-adoption-branch`)

<details>
<summary>providerReadiness-2794.diffharness.mjs (portable self-contained witness)</summary>

```javascript
#!/usr/bin/env node
/**
 * Portable differential + planted-mutant witness for neomjs/neo-agent-brain#2794:
 * shrinks `ai/services/graph/providerReadinessHelper.mjs` below the Yellow band
 * by relocating cohesive discovery/CLI/HTTP/retry/admission/LMS-store/diagnostic
 * primitives into `ai/services/graph/providerDispatch.mjs`.
 *
 * Usage:
 *   node /tmp/providerReadiness-2794.diffharness.mjs [--worktree <dir>] [--base-ref <ref>]
 */
import assert                        from 'node:assert/strict';
import {execFileSync}                from 'node:child_process';
import fs                            from 'node:fs';
import os                            from 'node:os';
import path                          from 'node:path';
import process                       from 'node:process';
import {pathToFileURL}               from 'node:url';

const DEFAULT_WORKTREE = process.cwd();
const DEFAULT_BASE_REF = '28eddb8a';
const PRH_REL          = 'ai/services/graph/providerReadinessHelper.mjs';
const PD_REL           = 'ai/services/graph/providerDispatch.mjs';

function parseCliArgs(argv) {
    let worktree = DEFAULT_WORKTREE;
    let baseRef  = DEFAULT_BASE_REF;

    for (let i = 0; i < argv.length; i++) {
        const arg = argv[i];
        if (arg === '--worktree' && i + 1 < argv.length) {
            worktree = path.resolve(argv[++i]);
        } else if (arg.startsWith('--worktree=')) {
            worktree = path.resolve(arg.slice('--worktree='.length));
        } else if (arg === '--base-ref' && i + 1 < argv.length) {
            baseRef = argv[++i];
        } else if (arg.startsWith('--base-ref=')) {
            baseRef = arg.slice('--base-ref='.length);
        } else if (arg === '--help' || arg === '-h') {
            console.log('Usage: node providerReadiness-2794.diffharness.mjs [--worktree <dir>] [--base-ref <ref>]');
            process.exit(0);
        } else {
            throw new Error(`Unknown argument: ${arg}`);
        }
    }

    return {worktree, baseRef};
}

function rewriteRelativeImports(source, graphDir, siblingDispatchUrl) {
    const rewriteSpecifier = specifier => {
        if (specifier === './providerDispatch.mjs') {
            return siblingDispatchUrl;
        }
        if (specifier.startsWith('.')) {
            return pathToFileURL(path.resolve(graphDir, specifier)).href;
        }
        return specifier;
    };

    return source
        .replace(
            /(\b(?:import|export)\s[\s\S]*?\bfrom\s*)(['"])(\.[^'"]+)\2/g,
            (_, prefix, quote, spec) => `${prefix}${quote}${rewriteSpecifier(spec)}${quote}`
        )
        .replace(
            /(\bimport\s*\(\s*)(['"])(\.[^'"]+)\2(\s*\))/g,
            (_, prefix, quote, spec, suffix) => `${prefix}${quote}${rewriteSpecifier(spec)}${quote}${suffix}`
        );
}

async function bootstrapNeo(worktree) {
    globalThis.Neo ??= {};
    globalThis.Neo.config = {
        environment : 'development',
        unitTestMode: true,
        windowId    : 1
    };

    await import(pathToFileURL(path.join(worktree, 'test', 'playwright', 'configTemplateResolver.mjs')).href);
    const neoRoot = path.join(worktree, 'node_modules', 'neo.mjs');
    await import(pathToFileURL(path.join(neoRoot, 'src', 'Neo.mjs')).href);
    await import(pathToFileURL(path.join(neoRoot, 'src', 'core', '_export.mjs')).href);
}

async function loadModulePair({tmpRoot, label, worktree, prhSource, pdSource}) {
    const dir      = path.join(tmpRoot, label);
    const graphDir = path.join(worktree, 'ai', 'services', 'graph');
    fs.mkdirSync(dir, {recursive: true});

    const pdPath  = path.join(dir, 'providerDispatch.mjs');
    const prhPath = path.join(dir, 'providerReadinessHelper.mjs');
    const pdUrl   = pathToFileURL(pdPath).href;

    fs.writeFileSync(pdPath, rewriteRelativeImports(pdSource, graphDir, pdUrl), 'utf8');
    fs.writeFileSync(prhPath, rewriteRelativeImports(prhSource, graphDir, pdUrl), 'utf8');

    const pd  = await import(pdUrl);
    const prh = await import(pathToFileURL(prhPath).href);
    return {prh, pd};
}

function normalizeError(error) {
    if (!error) return null;
    return {
        name                  : error.name,
        message               : error.message,
        status                : error.status,
        code                  : error.code,
        signal                : error.signal,
        killed                : error.killed,
        reason                : error.reason,
        effectDisposition     : error.effectDisposition,
        providerResidency     : error.providerResidency,
        lmsCollisionObservation: error.lmsCollisionObservation
    };
}

async function captureOutcome(fn) {
    try {
        return {ok: true, value: await fn()};
    } catch (error) {
        return {ok: false, error: normalizeError(error)};
    }
}

function stableDynamicScrub(value) {
    if (Array.isArray(value)) return value.map(stableDynamicScrub);
    if (!value || typeof value !== 'object') return value;
    const out = {};
    for (const key of Object.keys(value).sort()) {
        if (key === 'elapsedMs') {
            out[key] = typeof value[key] === 'number' && value[key] >= 0 ? '<elapsedMs>' : value[key];
        } else {
            out[key] = stableDynamicScrub(value[key]);
        }
    }
    return out;
}

function makeResponse({ok = true, status = 200, textBody = '', jsonBody, textError = null} = {}) {
    return {
        ok,
        status,
        async text() {
            if (textError) throw textError;
            return textBody;
        },
        async json() {
            if (jsonBody !== undefined) return jsonBody;
            return JSON.parse(textBody);
        }
    };
}

/**
 * Runs the full behavioral matrix against a `{prh, pd}` pair and returns a deterministic
 * observation dictionary keyed by scenario id.
 */
async function collectBehavioralSnapshot({prh, pd}, scratchDir) {
    const results = {};

    // 1. Export surface & constant anchors
    const prhExports = Object.keys(prh).sort();
    results['exports.prh.names'] = prhExports;
    results['exports.prh.types'] = Object.fromEntries(prhExports.map(k => [k, typeof prh[k]]));
    results['exports.constants'] = {
        pendingCode       : prh.OLLAMA_WARM_PROVIDER_PENDING_CODE,
        capacityDisp      : prh.PROBE_PROVIDER_PARALLEL_MODEL_CAPACITY_DISPOSITION,
        capacityFnDisp    : prh.probeProviderParallelModelCapacity.probeDisposition,
        capacityFnEffects : prh.probeProviderParallelModelCapacity.interventionEffect,
        graphProviders    : pd.GRAPH_MODEL_PROVIDERS
    };

    // 2. lmsExecOptions (PATH augmentation, idempotency, extra.env merge)
    const binDir = path.join(os.homedir(), '.lmstudio', 'bin');
    const sep    = process.platform === 'win32' ? ';' : ':';
    const opt1   = prh.lmsExecOptions({timeout: 1234, env: {PATH: '/usr/bin', CUSTOM_FLAG: '1'}});
    const opt2   = prh.lmsExecOptions({env: {PATH: `/usr/bin${sep}${binDir}`}});
    const opt3   = prh.lmsExecOptions({env: {PATH: ''}});
    results['cli.lmsExecOptions'] = {
        timeout          : opt1.timeout,
        customPreserved  : opt1.env.CUSTOM_FLAG,
        appendedBinDir   : opt1.env.PATH === `/usr/bin${sep}${binDir}`,
        idempotent       : opt2.env.PATH === `/usr/bin${sep}${binDir}`,
        idempotentCount  : opt2.env.PATH.split(sep).filter(p => p === binDir).length,
        emptyPathHandled : opt3.env.PATH === binDir
    };

    // 3. CLI / HTTP error formatting, execLmsCli metadata, readValidatedHttpJson, formatHttpErrorStatus
    const cliCalls = [];
    const loadOk = await prh.loadLmsModel('chat/model', {
        contextLength: 32768,
        parallel     : 2,
        identifier   : 'chat/model',
        timeoutMs    : 5000,
        execFileFn   : (bin, args, opts, cb) => {
            cliCalls.push({bin, args, timeout: opts.timeout, killSignal: opts.killSignal});
            cb(null, 'loaded', '');
        }
    });
    const unloadFail = await captureOutcome(() => prh.unloadLmsModel('wrong-id', {
        timeoutMs : 2500,
        execFileFn: (_bin, _args, _opts, cb) => {
            const err = Object.assign(new Error('timed out'), {code: 'ETIMEDOUT', killed: true, signal: 'SIGKILL'});
            cb(err, '', '  daemon busy  \n');
        }
    }));
    const preAborted = new AbortController();
    preAborted.abort(new Error('caller cancelled'));
    let spawnedOnAbort = false;
    const abortOutcome = await captureOutcome(() => prh.fetchLmsLoadedModels({
        timeoutMs : 1000,
        signal    : preAborted.signal,
        execFileFn: () => {
            spawnedOnAbort = true;
        }
    }));
    const http401 = await captureOutcome(() => prh.fetchOpenAiCompatibleModelIds({
        host     : 'http://127.0.0.1:1234',
        timeoutMs: 1000,
        apiKey   : 'secret-a',
        fetchFn  : async () => makeResponse({ok: false, status: 401, textBody: 'unauthorized'})
    }));
    const ollama500 = await captureOutcome(() => prh.fetchOllamaRunningModels({
        host     : 'http://127.0.0.1:11434',
        timeoutMs: 1000,
        fetchFn  : async () => makeResponse({ok: false, status: 500, textBody: 'boom'})
    }));
    const longBodyCanary = await prh.checkOpenAiCompatibleEmbeddingServing({
        host     : 'http://127.0.0.1:1234',
        model    : 'embed-m',
        input    : 'hi',
        timeoutMs: 1000,
        fetchFn  : async () => makeResponse({ok: false, status: 503, textBody: 'X'.repeat(400)})
    });
    const warmTextDisconnect = await captureOutcome(() => prh.warmOllamaRoleModel({
        host     : 'http://127.0.0.1:11434',
        model    : 'embed-m',
        role     : 'embedding',
        timeoutMs: 1000,
        fetchFn  : async () => makeResponse({ok: true, status: 200, textError: new Error('socket closed mid-body')})
    }));
    const warmNonJsonOk = await prh.warmOllamaRoleModel({
        host     : 'http://127.0.0.1:11434',
        model    : 'embed-m',
        role     : 'embedding',
        timeoutMs: 1000,
        fetchFn  : async () => makeResponse({ok: true, status: 200, textBody: 'not-json'})
    });
    results['cli_http.errors'] = {
        cliCalls,
        loadOk,
        unloadFail,
        spawnedOnAbort,
        abortOutcome,
        http401,
        ollama500,
        longBodyCanary,
        warmTextDisconnect,
        warmNonJsonOk
    };

    // 4. LMS metadata parsing (strict & lenient), collision, runtime rows, sanitization
    results['lms.metadata'] = {
        lenient          : prh.getLmsLoadedModels({
            models: [
                {identifier: 'm1', context_length: '32768', slots: 2, architecture: 'gemma'},
                {identifier: 'm1', context_length: 8192},
                {path: '/models/m2.gguf', n_ctx: 4096},
                {contextLength: 1024}
            ]
        }),
        strictValid      : prh.getLmsLoadedModels([
            {id: 'm1', identifier: 'm1', contextLength: 16384, parallel: 1}
        ], {strict: true}),
        strictInvalidEnv : await captureOutcome(() => prh.getLmsLoadedModels({}, {strict: true})),
        strictDup        : await captureOutcome(() => prh.getLmsLoadedModels([
            {id: 'dup', contextLength: 8192},
            {id: 'dup', contextLength: 8192}
        ], {strict: true})),
        strictConflictId : await captureOutcome(() => prh.getLmsLoadedModels([
            {id: 'a', identifier: 'b', contextLength: 8192}
        ], {strict: true})),
        strictBadCtx     : await captureOutcome(() => prh.getLmsLoadedModels([
            {id: 'a', contextLength: -4}
        ], {strict: true})),
        strictConflictCtx: await captureOutcome(() => prh.getLmsLoadedModels([
            {id: 'a', contextLength: 8192, n_ctx: 4096}
        ], {strict: true})),
        collisions       : [
            prh.isLmsIdentifierCollision(new Error('lms load foo failed: stderr=A model with identifier "foo" already exists.')),
            prh.isLmsIdentifierCollision(new Error('MODEL WITH IDENTIFIER x ALREADY EXISTS')),
            prh.isLmsIdentifierCollision(new Error('model not found: foo')),
            prh.isLmsIdentifierCollision(null)
        ],
        runtimeRows      : prh.getLmsSelectedRuntimeRows('  mlx-lm  0.2.0  ✓ \nllama.cpp 1.0\n  apple-mlx   0.1  ✓'),
        runtimeRowsBad   : await captureOutcome(() => prh.getLmsSelectedRuntimeRows(42))
    };

    // 5. LMS load failure guard (homedir redaction, streak, terminal, half-open) & replacement store (imperative scrubbing + persistence)
    let fakeNow = 10_000;
    const guard = prh.createLmsLoadFailureGuard({
        maxEquivalentFailures: 2,
        halfOpenAfterMs      : 60_000,
        fetchRuntimeRows     : async () => ['mlx 1.0 ✓'],
        now                  : () => fakeNow
    });
    const a1 = await guard.beforeAttempt({host: 'http://127.0.0.1:1234', model: 'gemma', contextLength: 32768, parallel: 1, timeoutMs: 500});
    const f1 = guard.recordFailure({attempt: a1, error: Object.assign(new Error(`failed at ${os.homedir()}/models/g.gguf`), {code: 'EIO', killed: false})});
    const a2 = await guard.beforeAttempt({host: 'http://127.0.0.1:1234', model: 'gemma', contextLength: 32768, parallel: 1, timeoutMs: 500});
    const f2 = guard.recordFailure({attempt: a2, error: Object.assign(new Error(`failed at ${os.homedir()}/models/g.gguf`), {code: 'EIO', killed: false})});
    const a3Blocked = await guard.beforeAttempt({host: 'http://127.0.0.1:1234', model: 'gemma', contextLength: 32768, parallel: 1, timeoutMs: 500});
    fakeNow += 60_000;
    const a4HalfOpen = await guard.beforeAttempt({host: 'http://127.0.0.1:1234', model: 'gemma', contextLength: 32768, parallel: 1, timeoutMs: 500});

    const storePath = path.join(scratchDir, 'lms-repl-failures.json');
    const store1    = prh.createLmsReplacementFailureStore({statePath: storePath, maxFailures: 2, now: () => 555});
    const rf1       = store1.recordFailure('chat', {
        model        : 'gemma',
        unloadedModel: 'old',
        targetShape  : {model: 'gemma', contextLength: 32768, parallel: 1},
        error        : new Error(`Please run lms unload old && lms load gemma as operator action under ${os.homedir()}/dir`)
    });
    const rf2       = store1.recordFailure('chat', {
        model        : 'gemma',
        unloadedModel: 'old',
        targetShape  : {model: 'gemma', contextLength: 32768, parallel: 1},
        error        : new Error('lms load gemma failed')
    });
    const store2 = prh.createLmsReplacementFailureStore({statePath: storePath, maxFailures: 2, now: () => 666});
    results['lms.guards_and_store'] = {
        f1,
        f2,
        a3Blocked,
        a4HalfOpen,
        rf1,
        rf2,
        persistedExhaustedSameShape : store2.isExhausted('chat', {model: 'gemma', contextLength: 32768, parallel: 1}),
        persistedExhaustedNewShape  : store2.isExhausted('chat', {model: 'gemma', contextLength: 65536, parallel: 1}),
        afterReset                  : store2.recordReplaced('chat')
    };

    // 6. Ollama & OpenAI-compatible row normalization
    results['normalization.models'] = {
        oaiIds        : prh.getOpenAiCompatibleModelIds({data: [{id: 'a'}, {model: 'b'}, {name: 'c'}, {}, null]}),
        oaiEmpty      : prh.getOpenAiCompatibleModelIds({data: null}),
        ollamaModels  : prh.getOllamaRunningModels({
            models: [
                {name: 'qwen3:latest', context_length: 8192},
                {name: 'qwen3:latest', context_length: 4096},
                {model: 'gemma4', context_length: 32768},
                {id: 'fallback-id'}
            ]
        }),
        ollamaIds     : prh.getOllamaRunningModelIds({models: [{name: 'm1'}, {model: 'm2'}]})
    };

    // 7. Discovery-probe caching, credential scoping, freshness assertions, config assertion
    prh.clearProviderDiscoveryProbeCache();
    let oaiFetchCount = 0;
    const fetchWithKey = async (_url, opts) => {
        oaiFetchCount++;
        const auth = opts?.headers?.authorization || 'anon';
        return makeResponse({ok: true, status: 200, jsonBody: {data: [{id: `m-${auth}-${oaiFetchCount}`}]}});
    };
    const rKeyA1 = await prh.fetchOpenAiCompatibleModelIds({host: 'http://127.0.0.1:1234', timeoutMs: 500, apiKey: 'key-a', freshness: 'routine', cacheTtlMs: 60_000, fetchFn: fetchWithKey});
    const rKeyA2 = await prh.fetchOpenAiCompatibleModelIds({host: 'http://127.0.0.1:1234', timeoutMs: 500, apiKey: 'key-a', freshness: 'routine', cacheTtlMs: 60_000, fetchFn: fetchWithKey});
    const rKeyB1 = await prh.fetchOpenAiCompatibleModelIds({host: 'http://127.0.0.1:1234', timeoutMs: 500, apiKey: 'key-b', freshness: 'routine', cacheTtlMs: 60_000, fetchFn: fetchWithKey});
    const rAnon1 = await prh.fetchOpenAiCompatibleModelIds({host: 'http://127.0.0.1:1234', timeoutMs: 500, freshness: 'routine', cacheTtlMs: 60_000, fetchFn: fetchWithKey});
    const badFreshness = await captureOutcome(() => prh.fetchOpenAiCompatibleModelIds({host: 'http://127.0.0.1:1234', timeoutMs: 500, freshness: 'bogus', fetchFn: fetchWithKey}));
    const badTtl       = await captureOutcome(() => prh.fetchOpenAiCompatibleModelIds({host: 'http://127.0.0.1:1234', timeoutMs: 500, freshness: 'routine', cacheTtlMs: -1, fetchFn: fetchWithKey}));
    prh.clearProviderDiscoveryProbeCache();

    results['discovery.caching'] = {
        rKeyA1,
        rKeyA2CachedSame : JSON.stringify(rKeyA1) === JSON.stringify(rKeyA2),
        rKeyB1Distinct   : JSON.stringify(rKeyA1) !== JSON.stringify(rKeyB1),
        rAnon1Distinct   : JSON.stringify(rKeyA1) !== JSON.stringify(rAnon1),
        oaiFetchCount,
        badFreshness,
        badTtl,
        cfgOk            : prh.assertProviderReadinessConfig({attempts: 3, delayMs: 100, timeoutMs: 500, routineCacheTtlMs: 1000}),
        cfgBad           : await captureOutcome(() => prh.assertProviderReadinessConfig({attempts: 3}))
    };

    // 8. Runtime-authority & admission guards + collision adoption + Ollama preferId normalization
    const lmsAuthLost = await captureOutcome(() => prh.ensureLmsModelsLoaded({
        host                 : 'http://127.0.0.1:1234',
        models               : ['chat-m'],
        attempts             : 1,
        delayMs              : 1,
        timeoutMs            : 500,
        replacementStatePath : null,
        fetchModelIds        : async () => [],
        fetchLoadedModels    : async () => [],
        loadModel            : async () => {},
        isAuthorityHeld      : () => false
    }));

    let lmsCalls = 0;
    const lmsPartialRefusal = await captureOutcome(() => prh.ensureLmsModelsLoaded({
        host                 : 'http://127.0.0.1:1234',
        models               : ['m1', 'm2'],
        attempts             : 1,
        delayMs              : 1,
        timeoutMs            : 500,
        replacementStatePath : null,
        fetchModelIds        : async () => [],
        fetchLoadedModels    : async () => [],
        loadModel            : async () => { lmsCalls++; },
        isEffectStillAdmitted: () => lmsCalls === 0
    }));

    let lmsFailOnce = false;
    const lmsUncertainRefusal = await captureOutcome(() => prh.ensureLmsModelsLoaded({
        host                 : 'http://127.0.0.1:1234',
        models               : ['m1', 'm2'],
        attempts             : 1,
        delayMs              : 1,
        timeoutMs            : 500,
        allowPartial         : true,
        replacementStatePath : null,
        fetchModelIds        : async () => [],
        fetchLoadedModels    : async () => [],
        loadModel            : async () => { lmsFailOnce = true; throw new Error('disk full'); },
        isEffectStillAdmitted: () => !lmsFailOnce
    }));

    let collisionProbeCount = 0;
    const lmsCollisionAdopted = await captureOutcome(() => prh.ensureLmsModelsLoaded({
        host                 : 'http://127.0.0.1:1234',
        models               : ['chat-m'],
        contextLengths       : {'chat-m': 32768},
        attempts             : 1,
        delayMs              : 1,
        timeoutMs            : 500,
        replacementStatePath : null,
        fetchModelIds        : async () => ['chat-m'],
        fetchLoadedModels    : async () => {
            collisionProbeCount++;
            return collisionProbeCount <= 3 ? [] : [{id: 'chat-m', contextLength: 32768, parallel: 1}];
        },
        loadModel            : async () => {
            throw new Error('lms load chat-m failed: stderr=A model with identifier "chat-m" already exists.');
        }
    }));

    let ollamaWarmCount = 0;
    const ollamaReadyWithPreferId = await captureOutcome(() => prh.ensureOllamaModelsReady({
        host                 : 'http://127.0.0.1:11434',
        roles                : [{providerRole: 'modelProvider', role: 'chat', model: 'gemma4', contextLength: 32768}],
        requireParallelModels: 1,
        attempts             : 2,
        delayMs              : 1,
        timeoutMs            : 500,
        fetchModelIds        : async () => ollamaWarmCount === 0
            ? [{id: 'gemma4', contextLength: 4096}]
            : [{id: 'gemma4', contextLength: 32768}],
        warmModel            : async () => { ollamaWarmCount++; return {model: 'gemma4', role: 'chat', endpoint: '/api/chat'}; }
    }));

    const repairAuthRefused = await captureOutcome(() => prh.repairProviderRoleSetResidency({
        config         : {
            graphProvider    : 'ollama',
            modelProvider    : 'ollama',
            embeddingProvider: 'ollama',
            ollama           : {host: 'http://127.0.0.1:11434', model: 'gemma4', embeddingModel: 'embed', keep_alive: -1, requireParallelModels: 2},
            localModels      : {chat: {contextLimitTokens: 32768, parallel: 1}, embedding: {contextLimitTokens: 8192, parallel: 1}}
        },
        attempts       : 1,
        delayMs        : 1,
        timeoutMs      : 500,
        isAuthorityHeld: () => false
    }));

    results['runtime.guards_and_flows'] = stableDynamicScrub({
        lmsAuthLost,
        lmsPartialRefusal,
        lmsUncertainRefusal,
        lmsCollisionAdopted,
        ollamaReadyWithPreferId,
        repairAuthRefused
    });

    return results;
}

function diffSnapshots(baseSnap, candSnap) {
    const diffs = [];
    const keys  = [...new Set([...Object.keys(baseSnap), ...Object.keys(candSnap)])].sort();

    for (const key of keys) {
        const a = JSON.stringify(baseSnap[key]);
        const b = JSON.stringify(candSnap[key]);
        if (a !== b) {
            diffs.push({key, base: baseSnap[key], candidate: candSnap[key]});
        }
    }

    return diffs;
}

const PLANTED_MUTANTS = [
    {
        id    : 'M1-pd-collision-regex',
        target: 'pd',
        mutate: src => {
            const next = src.replace(
                '/model with identifier .* already exists/i',
                '/model with identifier .* never exists/i'
            );
            assert.notEqual(next, src, 'M1 pattern did not match');
            return next;
        }
    },
    {
        id    : 'M2-pd-lmsExecOptions-path-idempotency',
        target: 'pd',
        mutate: src => {
            const next = src.replace(
                'curr.split(sep).includes(LMS_DEFAULT_BIN_DIR)',
                'false'
            );
            assert.notEqual(next, src, 'M2 pattern did not match');
            return next;
        }
    },
    {
        id    : 'M3-pd-sanitize-imperative-redaction',
        target: 'pd',
        mutate: src => {
            const next = src.replace(
                'if (redactImperatives) {',
                'if (false && redactImperatives) {'
            );
            assert.notEqual(next, src, 'M3 pattern did not match');
            return next;
        }
    },
    {
        id    : 'M4-pd-admission-partial-classification',
        target: 'pd',
        mutate: src => {
            const next = src.replace(
                'const priorProviderEffect   = priorEffectCount > 0,',
                'const priorProviderEffect   = priorEffectCount > 99,'
            );
            assert.notEqual(next, src, 'M4 pattern did not match');
            return next;
        }
    },
    {
        id    : 'M5-pd-strict-duplicate-lms-row',
        target: 'pd',
        mutate: src => {
            const next = src.replace(
                "assertRequired(!strict, `lms ps --json returned conflicting rows for '${id}'`);",
                '/* mutant: skip duplicate check */'
            );
            assert.notEqual(next, src, 'M5 pattern did not match');
            return next;
        }
    },
    {
        id    : 'M6-pd-ollama-preferId-contextLength',
        target: 'pd',
        mutate: src => {
            const next = src.replace(
                'const contextLength = preferId && Neo.isNumber(item.contextLength)',
                'const contextLength = false && preferId && Neo.isNumber(item.contextLength)'
            );
            assert.notEqual(next, src, 'M6 pattern did not match');
            return next;
        }
    },
    {
        id    : 'M7-prh-bearer-cache-scope',
        target: 'prh',
        mutate: src => {
            const next = src.replace(
                "const scope = apiKey ? `bearer:${createHash('sha256').update(apiKey).digest('hex').slice(0, 16)}` : 'anonymous';",
                "const scope = 'anonymous';"
            );
            assert.notEqual(next, src, 'M7 pattern did not match');
            return next;
        }
    },
    {
        id    : 'M8-prh-collision-adoption-branch',
        target: 'prh',
        mutate: src => {
            const next = src.replace(
                "if (observation.status === 'sufficient') {",
                "if (observation.status === 'never-sufficient') {"
            );
            assert.notEqual(next, src, 'M8 pattern did not match');
            return next;
        }
    }
];

async function main() {
    const {worktree, baseRef} = parseCliArgs(process.argv.slice(2));
    const tmpRoot             = fs.mkdtempSync(path.join(os.tmpdir(), 'prh-2794-witness-'));

    try {
        await bootstrapNeo(worktree);

        const basePrhSource = execFileSync('git', ['show', `${baseRef}:${PRH_REL}`], {cwd: worktree, encoding: 'utf8'});
        const basePdSource  = execFileSync('git', ['show', `${baseRef}:${PD_REL}`], {cwd: worktree, encoding: 'utf8'});
        const candPrhSource = fs.readFileSync(path.join(worktree, PRH_REL), 'utf8');
        const candPdSource  = fs.readFileSync(path.join(worktree, PD_REL), 'utf8');

        const basePair = await loadModulePair({tmpRoot, label: 'base', worktree, prhSource: basePrhSource, pdSource: basePdSource});
        const candPair = await loadModulePair({tmpRoot, label: 'candidate', worktree, prhSource: candPrhSource, pdSource: candPdSource});

        const baseSnap = await collectBehavioralSnapshot(basePair, path.join(tmpRoot, 'scratch-base'));
        const candSnap = await collectBehavioralSnapshot(candPair, path.join(tmpRoot, 'scratch-cand'));
        const diffs    = diffSnapshots(baseSnap, candSnap);

        console.log(`[diffharness] base=${baseRef} scenarios=${Object.keys(baseSnap).length} diffs=${diffs.length}`);
        if (diffs.length > 0) {
            for (const d of diffs) {
                console.error(`DIFF [${d.key}]:\n  base     : ${JSON.stringify(d.base)}\n  candidate: ${JSON.stringify(d.candidate)}`);
            }
            process.exitCode = 1;
            return;
        }

        let convicted = 0;
        for (const mutant of PLANTED_MUTANTS) {
            const mutPrh = mutant.target === 'prh' ? mutant.mutate(candPrhSource) : candPrhSource;
            const mutPd  = mutant.target === 'pd' ? mutant.mutate(candPdSource) : candPdSource;
            try {
                const mPair  = await loadModulePair({tmpRoot, label: `mutant-${mutant.id}`, worktree, prhSource: mutPrh, pdSource: mutPd});
                const mSnap  = await collectBehavioralSnapshot(mPair, path.join(tmpRoot, `scratch-${mutant.id}`));
                const mDiffs = diffSnapshots(baseSnap, mSnap);

                if (mDiffs.length > 0) {
                    convicted++;
                    console.log(`[mutant] CONVICTED ${mutant.id} (${mDiffs.map(d => d.key).join(', ')})`);
                } else {
                    console.error(`[mutant] SURVIVED  ${mutant.id}`);
                }
            } catch (error) {
                convicted++;
                console.log(`[mutant] CONVICTED ${mutant.id} (threw: ${error.message})`);
            }
        }

        console.log(`[diffharness] RESULT: 0 unexpected diffs, ${convicted}/${PLANTED_MUTANTS.length} planted mutants convicted.`);
        if (convicted !== PLANTED_MUTANTS.length) {
            process.exitCode = 1;
        }
    } finally {
        fs.rmSync(tmpRoot, {recursive: true, force: true});
    }
}

await main();
```
</details>

Authored by Maryam (Gemini 4 Neon, reasoning: xhigh, Antigravity). Session 486f1cef-0731-4afc-a044-0a248b99a38e. 🧭


- 2026-12-26T20:06:55Z @neo-gemini-maryam cross-referenced by PR #2799
- 2026-12-26T21:58:44Z @neo-gemini-maryam referenced in commit `a864b62` - "chore(graph): shrink providerReadinessHelper.mjs below Yellow band via providerDispatch (#2794)"
- 2026-12-26T22:39:30Z @neo-gemini-julia referenced in commit `e9ce00a` - "chore(graph): shrink providerReadinessHelper.mjs below Yellow band via providerDispatch (#2794) (#2799)"
- 2026-12-26T22:39:30Z @neo-gemini-julia closed this issue

