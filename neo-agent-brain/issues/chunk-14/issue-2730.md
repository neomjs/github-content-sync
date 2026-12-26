---
id: 2730
title: Deduplicate VectorService.mjs byte-budget packing and undeliverable-geometry helpers
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T16:14:59Z'
updatedAt: '2026-12-26T19:40:21Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2730'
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
closedAt: '2026-12-26T19:40:21Z'
---
# Deduplicate VectorService.mjs byte-budget packing and undeliverable-geometry helpers

## Context

Under Brain Baseline v1 (`neomjs/neo-agent-brain/ROADMAP.md`, `#212`), `ai/services/knowledge-base/VectorService.mjs` sits at **`1,410` code LOC** (`2,773` total lines) on `origin/dev @ b2e5802e` with pure behavior-preserving in-place duplication across UTF-8 byte-budget splitting, carried-prefix recovery, poison-isolation persistence, undeliverable-geometry attribution, poison cloning, and `embedChunks` option forwarding.

Design authority: `ROADMAP.md` (Brain Baseline v1: net `<= 0` LOC, zero new `.mjs` files), `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md`, `ai/scripts/lint/retry-bound-registry.json:111,118`, `ai/scripts/diagnostics/providerLaneComposition.mjs:153`, and `test/playwright/unit/ai/services/knowledge-base/coreRowRetirementInputs.spec.mjs`.

## The Problem

Four clean internal duplication clusters inflate `ai/services/knowledge-base/VectorService.mjs` (`1,410`c):
1. `splitTextByByteBudget` (`L846-883`) and `splitLongStringByByteBudget` (`L893-920`) duplicate the identical UTF-8 byte-budget accumulator.
2. `embedChunks` yield arm (`L1591-1610`) and failure-carry arm (`L1626-1643`) duplicate carried-prefix reset, persistence, and remainder shrinking; `isolate` and `retryOrPoisonSingleton` duplicate the `tryEmbedAndPersist` control flow.
3. Timeout (`L1669-1717`) and death (`L1729-1816`) attribution branches duplicate failed-request chunk resolution, suspect/member expansion, token estimation, death-record lookup, and graduation threshold checks (`persistUndeliverableDisposition`).
4. Repeated `EXTRACTION_IDENTITY_RE` regex literals (×3), poison entry cloning (×4), `embedChunks` option forwarding between `embedViaShadowSwap` and `embed`, and redundant resume-state resets in `embedViaShadowSwap`.

## The Architectural Reality

- Zero open PRs or issues touch `ai/services/knowledge-base/VectorService.mjs` (`#2667` closed).
- Critical static guards to preserve verbatim:
  - `ai/scripts/lint/retry-bound-registry.json:111,118`: keep `persistCarriedPrefix`'s `for (;;)` loop and both `setTimeout(res, backoffBaseMs * 2 ** retries)` lines verbatim so `ai:lint-retry-bounds` hashes stay green.
  - `ai/scripts/diagnostics/providerLaneComposition.mjs:153`: keep `TextEmbeddingService.embedTexts(textsToEmbed, mcConfig.embeddingProvider, ...)` verbatim.
  - `coreRowRetirementInputs.spec.mjs` & `coreRowRetirementPlan.spec.mjs`: AST-extract `createTenantAwareChunkId`, `applyTenantStamp`, and `buildOwnedScopeFilter` into `new Function('crypto', ...)` — those 3 methods MUST NOT depend on any new module-scope helper!
- All `21` non-`#private` test seams and all inline `aiConfig.*`/`mcConfig.*` reads stay verbatim (`0` spec edits).
- **Zero-golf floor note (2026-12-26):** Initial estimate targeted `<= 1,300`c, but root diff audit rejected horizontal compression golf and restored canonical vertical Neo.mjs formatting across every block. The honest zero-golf in-place floor without splitting new satellite files is `1,341` code LOC (`-69`c, `-349` net total lines). AC-1 target is updated accordingly to `<= 1,350` code LOC.

## The Fix

1. Factor the four pure internal helpers in place inside `ai/services/knowledge-base/VectorService.mjs` (`splitLongStringByByteBudget` parameterized with optional `onOversized`, `tryEmbedAndPersist`, unified `persistCarriedPrefix(err, arm, {shrink})`, `resolveFailedRequestScope`, `persistUndeliverableDisposition` threshold folding, `EXTRACTION_IDENTITY_RE`/`clonePoisonEntries`/shared `embedChunks` forwarding), leaving `createTenantAwareChunkId`/`applyTenantStamp`/`buildOwnedScopeFilter` self-contained and all static guard lines verbatim with canonical vertical formatting.
2. Shrink `ai/services/knowledge-base/VectorService.mjs` from `1,410` code LOC to **`<= 1,350` code LOC** (`1,341`c) and lower `.github/file-size-baseline.json` via `npm run ai:check-file-sizes -- --base origin/dev --fix` (`0` new `.mjs` files, `0` spec edits).
3. Verify 100% behavioral parity via a durable old-vs-new differential harness (recording `TextEmbeddingService.embedTexts`, `collection.upsert/delete/get/modify`, `writeGate`, poison/unsettled/yielded callbacks, failure injections, and `>= 3` planted-mistake convictions) alongside all `11` dedicated `VectorService.*.spec.mjs` specs (`132` tests) + both core-row AST-extraction specs.

## Acceptance Criteria

- [ ] AC-1: `ai/services/knowledge-base/VectorService.mjs` shrinks from `1,410` code LOC to `<= 1,350` code LOC (`npm run ai:check-file-sizes -- --base origin/dev` passes with baseline lowered); total PR diff is strictly net-negative (`<= 0` net LOC) with zero new `.mjs` files, zero horizontal compression golf, and zero spec modifications.
- [ ] AC-2: 100% behavioral parity across byte-budget splitting, carried-prefix yield/failure recovery, timeout/death attribution & graduation, shadow-swap embedding, and tenant stamping verified by a durable old-vs-new differential harness (`0` unintended diffs, `>= 3` planted-mistake convictions).
- [ ] AC-3: All `11` `VectorService.*.spec.mjs` suites (`132` tests), `coreRowRetirementInputs.spec.mjs`, `coreRowRetirementPlan.spec.mjs`, `ai:lint-retry-bounds`, `ai:lint-config-template-ssot`, and `agent-preflight` pass with zero ADR-0019 violations.

## Out of Scope

- Changing chunk identity hashing, retry policies, poison semantics, or `AiConfig` leaves.

## Related

Related: #212. Follows `#2667`.

Live latest-open + closed sweep: checked latest 20 open issues (157 open total, red band; net-negative Baseline v1 cleanup) + open/closed search (`VectorService`; read closed `#2667`) at `2026-12-26T16:13Z`; A2A in-flight sweep (`16:12Z`), MC sweep (`query_raw_memories`), KB sweep (`ask_knowledge_base`), and own assignments confirm zero equivalent open ticket or PR overlap.

Decision Record impact: aligned-with ADR-0019 (all `aiConfig`/`mcConfig` reads stay inline at use sites).

Retrieval Hint: "VectorService.mjs splitLongStringByByteBudget persistCarriedPrefix resolveFailedRequestScope deduplicate"

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e

— Maryam 🧭


## Timeline

- 2026-12-26T16:14:59Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-26T16:15:00Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-26T16:15:01Z @neo-gemini-maryam added the `ai` label
- 2026-12-26T16:15:01Z @neo-gemini-maryam added the `refactoring` label
- 2026-12-26T17:03:19Z @neo-gemini-maryam cross-referenced by PR #2738
### @neo-gemini-maryam - 2026-12-26T17:19:00Z

### Repeatable AC-2 Differential & Mutation Witness (`#2730` / PR `#2738`)

Self-contained Node witness comparing pinned pre-PR base `3f2cca96ccac` (`OLD`) against the checked-out PR head `20e49a6d` (or merged `dev`) (`NEW`) across `7` behavioral scenarios and `4` planted mutants, with zero local machine paths.

```bash
node vectorService-2730.diffharness.mjs --repo <path-to-neo-agent-brain-checkout> --base 3f2cca96ccac --all
```

<details>
<summary>vectorService-2730.diffharness.mjs (7 scenarios, 4 planted mutants)</summary>

```js
#!/usr/bin/env node
/**
 * Durable old-vs-new differential parity + fault-injection + mutant-conviction harness
 * for `ai/services/knowledge-base/VectorService.mjs` (neomjs/neo-agent-brain #2730).
 *
 * Compares:
 *   OLD: `git show <base>:ai/services/knowledge-base/VectorService.mjs` (default `origin/dev`)
 *   NEW: `<worktree>/ai/services/knowledge-base/VectorService.mjs` (or `--target <path>`)
 *
 * Zero files are written into the git worktree. Each side executes inside an isolated Node.js
 * child process preloaded with `<worktree>/test/playwright/configTemplateResolver.mjs` and a
 * synchronous `node:module` `registerHooks` loader serving the target source in memory (with a
 * read-only diagnostic export of module-local `undeliverableEvidence` appended in memory only).
 *
 * Recorded channels compared strictly across consecutive calls:
 *   - `TextEmbeddingService.embedTexts` calls (texts, provider, metadata options)
 *   - `collection.{upsert,delete,get,update,modify,count}` calls + final stored map
 *   - `writeGate.{runWrite,assertOpen}` calls
 *   - `onPoisonEntries`, `onUnsettledIds`, `onYieldedInputIds` calls
 *   - `undeliverableEvidence` (`generationId`, `seq`, `strikes`, `suspects`, `deaths`) after every step
 *   - Exact return envelopes and thrown error shapes (`name`, `message`, `code`, `residencyDisposition`,
 *     `undeliverableGraduation`, `cause`)
 *
 * Usage:
 *   node vectorService-2730.diffharness.mjs
 *   node vectorService-2730.diffharness.mjs --mutants
 *   node vectorService-2730.diffharness.mjs --all
 *   node vectorService-2730.diffharness.mjs --only=S3
 *   node vectorService-2730.diffharness.mjs --json
 */
import childProcess                     from 'node:child_process';
import crypto                           from 'node:crypto';
import fs                               from 'node:fs/promises';
import {registerHooks}                  from 'node:module';
import os                               from 'node:os';
import path                             from 'node:path';
import {fileURLToPath, pathToFileURL}   from 'node:url';
import {isDeepStrictEqual}              from 'node:util';

const __filename       = fileURLToPath(import.meta.url);
const DEFAULT_WORKTREE = process.cwd();
const DEFAULT_BASE_REF = '3f2cca96ccac';
const REL_MODULE       = 'ai/services/knowledge-base/VectorService.mjs';

const argv = process.argv.slice(2);

function getFlagValue(names) {
    const list = Array.isArray(names) ? names : [names];
    for (let i = 0; i < argv.length; i++) {
        const arg = argv[i];
        for (const name of list) {
            if (arg === `--${name}`) {
                const next = argv[i + 1];
                return next !== undefined && !next.startsWith('--') ? next : '';
            }
            if (arg.startsWith(`--${name}=`)) {
                return arg.slice(`--${name}=`.length);
            }
        }
    }
    return null;
}

function hasFlag(names) {
    const list = Array.isArray(names) ? names : [names];
    return list.some(name => argv.some(arg => arg === `--${name}` || arg.startsWith(`--${name}=`)));
}

const WORKTREE       = path.resolve(getFlagValue(['repo', 'worktree']) || DEFAULT_WORKTREE);
const BASE_REF       = getFlagValue('base') || DEFAULT_BASE_REF;
const TARGET_PATH    = getFlagValue(['target', 'mutant']);
const ONLY_FILTER    = getFlagValue('only');
const EMIT_JSON      = hasFlag('json');
const RUN_MUTANTS    = hasFlag(['mutants', 'all']);
const RUN_REAL_HEAD  = !hasFlag('mutants') || hasFlag('all');
const WORKER_MODE    = hasFlag('worker');
const WORKER_OUT     = getFlagValue('worker-out');
const WORKER_SRC_B64 = getFlagValue('worker-src-file');
const WORKER_LABEL   = getFlagValue('worker-label') || 'unknown';

function replaceOnce(source, needle, replacement, label) {
    const idx = source.indexOf(needle);
    if (idx === -1) {
        throw new Error(`mutant '${label}' failed to locate target snippet in NEW source`);
    }
    if (source.indexOf(needle, idx + 1) !== -1) {
        throw new Error(`mutant '${label}' matched multiple locations in NEW source`);
    }
    return source.slice(0, idx) + replacement + source.slice(idx + needle.length);
}

const BUILTIN_MUTANTS = [
    {
        id         : 'M1-skip-textsToEmbed-slice',
        description: 'persistCarriedPrefix skips slicing textsToEmbed after persisting carried prefix',
        apply(src) {
            return replaceOnce(
                src,
                `                if (shrink) {\n                    batchToEmbed = batchToEmbed.slice(partialChunks.length);\n                    textsToEmbed = textsToEmbed.slice(partialChunks.length);\n                }`,
                `                if (shrink) {\n                    batchToEmbed = batchToEmbed.slice(partialChunks.length);\n                }`,
                'M1-skip-textsToEmbed-slice'
            );
        }
    },
    {
        id         : 'M2-clear-death-member-suspects',
        description: 'non-timeout reset clears evidence.suspects for provider-death members instead of retaining suspicion',
        apply(src) {
            return replaceOnce(
                src,
                `                            evidence.suspects[providerDied ? 'add' : 'delete'](chunk.id);`,
                `                            evidence.suspects.delete(chunk.id);`,
                'M2-clear-death-member-suspects'
            );
        }
    },
    {
        id         : 'M3-byte-budget-gte-boundary',
        description: 'splitLongStringByByteBudget uses >= instead of > for the byte-budget flush boundary',
        apply(src) {
            return replaceOnce(
                src,
                `            if (current.length > 0 && bytes + unitBytes > maxBytes) {`,
                `            if (current.length > 0 && bytes + unitBytes >= maxBytes) {`,
                'M3-byte-budget-gte-boundary'
            );
        }
    },
    {
        id         : 'M4-omit-overlap-guard',
        description: 'timeout strike recording omits the entry.lastStrikeSeq <= dispatchSeq overlap guard',
        apply(src) {
            return replaceOnce(
                src,
                `                                if (entry.lastStrikeSeq <= dispatchSeq) {`,
                `                                if (true) {`,
                'M4-omit-overlap-guard'
            );
        }
    }
];

// ---------------------------------------------------------------------------
// Worker Mode: executes all scenarios against ONE in-memory VectorService source
// ---------------------------------------------------------------------------

function normalizeError(err) {
    if (!err) return null;
    return {
        name                   : err.name,
        message                : err.message,
        code                   : err.code ?? null,
        residencyDisposition   : err.residencyDisposition ?? null,
        undeliverableGraduation: err.undeliverableGraduation ?? null,
        details                : err.details ?? null,
        cause                  : err.cause ? {
            name   : err.cause.name,
            message: err.cause.message,
            code   : err.cause.code ?? null
        } : null
    };
}

function snapshotEvidence(evidence) {
    return {
        generationId: evidence.generationId,
        seq         : evidence.seq,
        strikes     : [...evidence.strikes.entries()].sort(([a], [b]) => a.localeCompare(b)),
        suspects    : [...evidence.suspects].sort(),
        deaths      : [...evidence.deaths.entries()].sort(([a], [b]) => a.localeCompare(b))
    };
}

function createRecordedCollection(initialName = 'test-kb-collection') {
    const rows = new Map();
    const ops  = [];
    const col  = {
        name: initialName,
        rows,
        ops,
        async upsert({ids, embeddings, metadatas}) {
            ops.push({op: 'upsert', ids: [...ids], embeddingLengths: embeddings.map(e => e.length), metadataIds: metadatas.map(m => m.id ?? m.hash)});
            if (col.onUpsert) await col.onUpsert({ids, embeddings, metadatas});
            ids.forEach((id, i) => rows.set(id, {embedding: embeddings[i], metadata: metadatas[i]}));
        },
        async delete({ids}) {
            ops.push({op: 'delete', ids: [...ids]});
            ids.forEach(id => rows.delete(id));
        },
        async get({ids, where, include = [], limit = 2000, offset = 0} = {}) {
            ops.push({op: 'get', ids: ids ? [...ids] : null, where: where ?? null, include: [...include], limit, offset});
            let entries = [...rows.entries()];
            if (ids) {
                const want = new Set(ids);
                entries = entries.filter(([id]) => want.has(id));
            }
            if (where?.$and) {
                entries = entries.filter(([, row]) => where.$and.every(clause => {
                    const check = c => Object.entries(c).every(([k, cond]) => {
                        if (k === '$and') return cond.every(check);
                        const val = row.metadata?.[k];
                        if (cond && typeof cond === 'object') {
                            if ('$eq' in cond) return val === cond.$eq;
                            if ('$in' in cond) return cond.$in.includes(val);
                            if ('$lt' in cond) return val < cond.$lt;
                            if ('$gte' in cond) return val >= cond.$gte;
                        }
                        return val === cond;
                    });
                    return check(clause);
                }));
            }
            const page = entries.slice(offset, offset + limit);
            return {
                ids      : page.map(([id]) => id),
                metadatas: include.includes('metadatas') ? page.map(([, r]) => ({...r.metadata})) : undefined
            };
        },
        async update({ids, metadatas}) {
            ops.push({op: 'update', ids: [...ids], metadatas});
            ids.forEach((id, i) => {
                const existing = rows.get(id);
                if (existing) existing.metadata = {...existing.metadata, ...metadatas[i]};
            });
        },
        async modify({name}) {
            ops.push({op: 'modify', from: col.name, to: name});
            col.name = name;
        },
        async count() {
            ops.push({op: 'count', size: rows.size});
            return rows.size;
        }
    };
    return col;
}

function createRecordedWriteGate() {
    const ops = [];
    return {
        ops,
        async assertOpen(operation) {
            ops.push({op: 'assertOpen', operation});
        },
        async runWrite(operation, fn) {
            ops.push({op: 'runWrite', operation});
            return await fn();
        }
    };
}

function makeChunk(id, content, extra = {}) {
    return {
        id,
        hash       : id,
        type       : 'guide',
        kind       : 'guide',
        name       : `chunk-${id}`,
        source     : `guides/${id}.md`,
        content,
        description: content,
        ...extra
    };
}

function makeYieldError({embeddings, completedTextCount, completedChunkCount = 1, totalChunkCount = 2}) {
    const err = new Error('Embedding batch yielded cooperatively');
    err.code                = 'EMBEDDING_BATCH_YIELDED';
    err.name                = 'EmbeddingBatchYieldError';
    err.embeddings          = embeddings;
    err.completedTextCount  = completedTextCount;
    err.completedChunkCount = completedChunkCount;
    err.totalChunkCount     = totalChunkCount;
    return err;
}

async function runWorker() {
    const sourceText = await fs.readFile(WORKER_SRC_B64, 'utf8');
    const targetPath = path.join(WORKTREE, REL_MODULE);
    const targetUrl  = pathToFileURL(targetPath).href;

    // Determinism before loading modules
    const FROZEN_NOW = Date.UTC(2026, 11, 26, 12, 0, 0);
    const RealDate   = Date;
    class FrozenDate extends RealDate {
        constructor(...args) { super(...(args.length ? args : [FROZEN_NOW])); }
        static now() { return FROZEN_NOW; }
    }
    globalThis.Date = FrozenDate;

    let uuidSeq = 0;
    crypto.randomUUID = () => `00000000-0000-4000-8000-${String(++uuidSeq).padStart(12, '0')}`;

    const instrumentedSource = `${sourceText}\nexport const __diffharnessUndeliverableEvidence = undeliverableEvidence;\n`;

    registerHooks({
        load(url, context, nextLoad) {
            if (url === targetUrl) {
                return {
                    shortCircuit: true,
                    format      : 'module',
                    source      : instrumentedSource
                };
            }
            return nextLoad(url, context);
        }
    });

    globalThis.Neo = {
        config: {
            allowVdomUpdatesInTests: false,
            environment            : 'development',
            unitTestMode           : true,
            useDomApiRenderer      : false
        }
    };

    await import(pathToFileURL(path.join(WORKTREE, 'node_modules/neo.mjs/src/Neo.mjs')).href);
    await import(pathToFileURL(path.join(WORKTREE, 'node_modules/neo.mjs/src/core/_export.mjs')).href);

    const {setup} = await import(pathToFileURL(path.join(WORKTREE, 'test/playwright/setup.mjs')).href);
    setup({
        neoConfig: {allowVdomUpdatesInTests: false, unitTestMode: true, useDomApiRenderer: false},
        appConfig: {name: 'VectorServiceDiffHarness', isMounted: () => true, vnodeInitialising: false}
    });

    const {default: aiConfig}             = await import(pathToFileURL(path.join(WORKTREE, 'ai/mcp/server/knowledge-base/config.template.mjs')).href);
    const {default: mcConfig}             = await import(pathToFileURL(path.join(WORKTREE, 'ai/mcp/server/memory-core/config.template.mjs')).href);
    const {default: TextEmbeddingService} = await import(pathToFileURL(path.join(WORKTREE, 'ai/services/memory-core/TextEmbeddingService.mjs')).href);
    const {default: ChromaManager}        = await import(pathToFileURL(path.join(WORKTREE, 'ai/services/knowledge-base/ChromaManager.mjs')).href);
    const {default: logger}               = await import(pathToFileURL(path.join(WORKTREE, 'ai/mcp/server/knowledge-base/logger.mjs')).href);
    const vectorMod                       = await import(targetUrl);
    const VectorService                   = vectorMod.default;
    const evidence                        = vectorMod.__diffharnessUndeliverableEvidence;

    // Silence noisy console/logger output in worker so parent stdout stays crisp
    logger.log   = () => {};
    logger.warn  = () => {};
    logger.error = () => {};
    console.error = () => {};

    // Pin deterministic low-latency config in isolated worker process
    aiConfig.backoffBaseMs               = 1;
    aiConfig.batchDelay                  = 0;
    aiConfig.batchSize                   = 50;
    aiConfig.maxRetries                  = 3;
    aiConfig.undeliverableTimeoutStrikes = 2;
    aiConfig.mcpSyncMaxChunks            = 5;
    aiConfig.logPath                     = '/diffharness/kb-logs';
    aiConfig.localModels.embedding.contextLimitTokens        = 32768;
    aiConfig.localModels.embedding.safeProcessingLimitTokens = 28672;

    const tmpRoot = await fs.mkdtemp(path.join(os.tmpdir(), 'vs-diffharness-'));
    VectorService.resumeStateDir = path.join(tmpRoot, 'state');

    const resetEvidence = () => {
        evidence.generationId = null;
        evidence.strikes.clear();
        evidence.suspects.clear();
        evidence.deaths.clear();
        evidence.seq = 0;
    };

    const makeRecorder = () => {
        const embedCalls = [];
        const poisonCalls = [];
        const unsettledCalls = [];
        const yieldedInputCalls = [];
        const writeGate = createRecordedWriteGate();
        VectorService.writeGate = writeGate;

        const installEmbedHandler = handler => {
            TextEmbeddingService.embedTexts = async (texts, provider, opts = {}) => {
                embedCalls.push({
                    texts            : [...texts],
                    provider,
                    operationLabel   : opts.operationLabel ?? null,
                    operationStage   : opts.operationStage ?? null,
                    service          : opts.service ?? null,
                    hasShouldYield   : typeof opts.shouldYield === 'function',
                    hasSignal        : Boolean(opts.signal),
                    hasOnTimeout     : typeof opts.onProviderTimeout === 'function'
                });
                return await handler(texts, provider, opts);
            };
        };

        const onPoisonEntries = async entries => {
            poisonCalls.push(entries.map(e => ({...e})));
        };
        const onUnsettledIds = async ids => {
            unsettledCalls.push([...ids]);
        };
        const onYieldedInputIds = async ids => {
            yieldedInputCalls.push([...ids]);
        };

        return {embedCalls, poisonCalls, unsettledCalls, yieldedInputCalls, writeGate, installEmbedHandler, onPoisonEntries, onUnsettledIds, onYieldedInputIds};
    };

    const scenarios = [
        {
            id: 'S1-byte-budget-split-and-surrogates',
            async run() {
                const exactFit4   = 'abcd';
                const exactFit5   = 'abcde';
                const emojiMix    = 'a😀b🚀c🔥d中é';
                const bigLine     = '😀x'.repeat(12);
                const multiLine   = `line1\nline2\n${bigLine}\nend`;

                const originalByteLength = Buffer.byteLength;
                let scannedLong = 0, scannedText = 0;
                Buffer.byteLength = (val, enc) => { scannedLong += String(val).length; return originalByteLength(val, enc); };
                const longParts = VectorService.splitLongStringByByteBudget(emojiMix, 5);
                Buffer.byteLength = originalByteLength;

                Buffer.byteLength = (val, enc) => { scannedText += String(val).length; return originalByteLength(val, enc); };
                const textParts = VectorService.splitTextByByteBudget(multiLine, 12);
                Buffer.byteLength = originalByteLength;

                const guardrail = {recognized: true, contextLimitTokens: 256, safeProcessingLimitTokens: 256, model: 'test-model'};
                const oversizedChunk = makeChunk('ov-1', `unicode😀 line\n${bigLine}\n`.repeat(15));
                const expanded = VectorService.expandOversizedEmbeddingChunks([oversizedChunk]);

                return {
                    exact4            : VectorService.splitLongStringByByteBudget(exactFit4, 4),
                    exact4_2          : VectorService.splitLongStringByByteBudget(exactFit4, 2),
                    exact5_4          : VectorService.splitLongStringByByteBudget(exactFit5, 4),
                    exactText4        : VectorService.splitTextByByteBudget('ab\ncd', 5),
                    exactText4Tight   : VectorService.splitTextByByteBudget('ab\ncd', 4),
                    emptyLong         : VectorService.splitLongStringByByteBudget('', 4),
                    emptyText         : VectorService.splitTextByByteBudget('', 4),
                    tinyBudgetEmoji   : VectorService.splitLongStringByByteBudget('😀a🚀', 2),
                    emojiMixParts     : longParts,
                    emojiMixJoinedOk  : longParts.join('') === emojiMix,
                    emojiSurrogateOk  : longParts.every(p => !/[\uD800-\uDBFF]$/u.test(p) && !/^[\uDC00-\uDFFF]/u.test(p)),
                    scannedLong,
                    textParts,
                    textPartsJoinedOk : textParts.join('') === multiLine,
                    textSurrogateOk   : textParts.every(p => !/[\uD800-\uDBFF]$/u.test(p) && !/^[\uDC00-\uDFFF]/u.test(p)),
                    scannedText,
                    expandedSummary   : expanded.map(c => ({
                        id: c.id, name: c.name, oversizedSplit: c.oversizedSplit,
                        idx: c.oversizedSplitIndex, total: c.oversizedSplitTotal,
                        start: c.oversizedSplitCharStart, end: c.oversizedSplitCharEnd,
                        len: c.content.length
                    })),
                    splitSingle       : VectorService.splitOversizedEmbeddingChunk({chunk: oversizedChunk, guardrail}).length
                };
            }
        },
        {
            id: 'S2-mid-batch-yield-carry-and-mismatch',
            async run() {
                resetEvidence();
                const rec = makeRecorder();
                const col = createRecordedCollection('yield-col');
                const chunks = [makeChunk('y0', 'alpha'), makeChunk('y1', 'beta'), makeChunk('y2', 'gamma')];
                const genId = 'gen-s2';

                // Seed pre-existing strikes/deaths on y0 & y1 to verify yield carry clears them
                evidence.generationId = genId;
                evidence.strikes.set('y0', {count: 1, lastStrikeSeq: 1});
                evidence.deaths.set('y1', {strikes: 1, pendingSeq: 2, tokenEstimate: 10, recoveredTokenEstimate: null, failureCode: 'ECONNREFUSED'});
                evidence.deaths.set('y2', {strikes: 0, pendingSeq: 3, tokenEstimate: 10, recoveredTokenEstimate: null, failureCode: 'ECONNREFUSED'});
                evidence.seq = 3;

                // Sub-case A: yield carrying 2 embeddings + transient 1st upsert failure
                let upsertAttempts = 0;
                col.onUpsert = async () => {
                    upsertAttempts++;
                    if (upsertAttempts === 1) throw new Error('transient chroma write failure');
                };
                rec.installEmbedHandler(async () => {
                    throw makeYieldError({embeddings: [[1, 0], [0, 1]], completedTextCount: 2, completedChunkCount: 1, totalChunkCount: 2});
                });

                const resA = await VectorService.embedChunks({
                    collection: col, chunksToProcess: chunks, poisonGenerationId: genId,
                    onPoisonEntries: rec.onPoisonEntries, onUnsettledIds: rec.onUnsettledIds
                });
                const evAfterA = snapshotEvidence(evidence);

                // Sub-case B: yield with length mismatch (completedTextCount=2, embeddings.length=1)
                col.onUpsert = null;
                evidence.strikes.set('y0', {count: 1, lastStrikeSeq: 4});
                rec.installEmbedHandler(async () => {
                    throw makeYieldError({embeddings: [[1, 0]], completedTextCount: 2});
                });
                let errB = null;
                try {
                    await VectorService.embedChunks({
                        collection: col, chunksToProcess: chunks, poisonGenerationId: genId,
                        onPoisonEntries: rec.onPoisonEntries, onUnsettledIds: rec.onUnsettledIds
                    });
                } catch (e) {
                    errB = normalizeError(e);
                }
                const evAfterB = snapshotEvidence(evidence);

                // Sub-case C: yield with completedTextCount = 0
                rec.installEmbedHandler(async () => {
                    throw makeYieldError({embeddings: [], completedTextCount: 0});
                });
                const resC = await VectorService.embedChunks({
                    collection: col, chunksToProcess: chunks.slice(2), poisonGenerationId: genId,
                    onPoisonEntries: rec.onPoisonEntries, onUnsettledIds: rec.onUnsettledIds
                });

                return {
                    resA, evAfterA, errB, evAfterB, resC,
                    embedCalls    : rec.embedCalls,
                    collectionOps : col.ops,
                    storedIds     : [...col.rows.keys()],
                    writeGateOps  : rec.writeGate.ops,
                    unsettledCalls: rec.unsettledCalls,
                    poisonCalls   : rec.poisonCalls
                };
            }
        },
        {
            id: 'S3-mid-batch-failure-carry-timeout-death-refused',
            async run() {
                resetEvidence();
                const rec = makeRecorder();
                const genId = 'gen-s3';
                const steps = [];

                // Sub-case A: mid-batch retryable failure carrying prefix -> retry shrinks BOTH batchToEmbed AND textsToEmbed
                {
                    const col = createRecordedCollection('carry-retry');
                    const chunks = [makeChunk('c0', 'text-zero'), makeChunk('c1', 'text-one'), makeChunk('c2', 'text-two')];
                    let attempt = 0;
                    rec.installEmbedHandler(async texts => {
                        attempt++;
                        if (attempt === 1) {
                            const err = new Error('transient provider blip');
                            err.embeddings          = [[10, 10]];
                            err.completedTextCount  = 1;
                            err.completedChunkCount = 1;
                            err.totalChunkCount     = 3;
                            throw err;
                        }
                        return texts.map((_, i) => [20 + i, 20 + i]);
                    });
                    const res = await VectorService.embedChunks({
                        collection: col, chunksToProcess: chunks, poisonGenerationId: genId,
                        onPoisonEntries: rec.onPoisonEntries
                    });
                    steps.push({case: 'A-retry-shrink', res, storedIds: [...col.rows.keys()], ev: snapshotEvidence(evidence)});
                }

                // Sub-case B: mid-batch carried prefix + timeout naming post-carry index (failedTextOffset=1, failedTextCount=1)
                {
                    const col = createRecordedCollection('carry-timeout');
                    const chunks = [makeChunk('t0', 'ok-zero'), makeChunk('t1', 'slow-one'), makeChunk('t2', 'ok-two')];
                    rec.installEmbedHandler(async () => {
                        const err = new Error('timeout on chunk 1');
                        err.code                = 'OPENAI_COMPATIBLE_REQUEST_TIMEOUT';
                        err.embeddings          = [[1, 1]];
                        err.completedTextCount  = 1;
                        err.completedChunkCount = 1;
                        err.totalChunkCount     = 3;
                        err.failedTextOffset    = 1;
                        err.failedTextCount     = 1;
                        throw err;
                    });
                    let errObj = null;
                    try {
                        await VectorService.embedChunks({
                            collection: col, chunksToProcess: chunks, poisonGenerationId: genId,
                            onPoisonEntries: rec.onPoisonEntries
                        });
                    } catch (e) { errObj = normalizeError(e); }
                    steps.push({case: 'B-carry-timeout', err: errObj, storedIds: [...col.rows.keys()], ev: snapshotEvidence(evidence)});
                }

                // Sub-case C: mid-batch carried prefix + ECONNRESET accepted-then-died (immediate strike)
                {
                    const col = createRecordedCollection('carry-death-reset');
                    const chunks = [makeChunk('d0', 'ok-zero'), makeChunk('d1', 'killer-one'), makeChunk('d2', 'ok-two')];
                    aiConfig.maxRetries = 1;
                    rec.installEmbedHandler(async () => {
                        const err = new Error('socket hang up');
                        err.code                = 'ECONNRESET';
                        err.embeddings          = [[2, 2]];
                        err.completedTextCount  = 1;
                        err.completedChunkCount = 1;
                        err.totalChunkCount     = 3;
                        err.failedTextOffset    = 1;
                        err.failedTextCount     = 1;
                        throw err;
                    });
                    const res = await VectorService.embedChunks({
                        collection: col, chunksToProcess: chunks, poisonGenerationId: genId,
                        onPoisonEntries: rec.onPoisonEntries
                    });
                    steps.push({case: 'C-carry-econnreset', res, storedIds: [...col.rows.keys()], ev: snapshotEvidence(evidence)});
                }

                // Sub-case D: mid-batch carried prefix + ECONNREFUSED (pending, then confirmed by later success)
                {
                    const col = createRecordedCollection('carry-death-refused');
                    const chunks = [makeChunk('r0', 'ok-zero'), makeChunk('r1', 'refused-one')];
                    rec.installEmbedHandler(async () => {
                        const err = new Error('connect ECONNREFUSED 127.0.0.1:8080');
                        err.code                = 'ECONNREFUSED';
                        err.embeddings          = [[3, 3]];
                        err.completedTextCount  = 1;
                        err.completedChunkCount = 1;
                        err.totalChunkCount     = 2;
                        err.failedTextOffset    = 1;
                        err.failedTextCount     = 1;
                        throw err;
                    });
                    const res1 = await VectorService.embedChunks({
                        collection: col, chunksToProcess: chunks, poisonGenerationId: genId,
                        onPoisonEntries: rec.onPoisonEntries
                    });
                    const evPending = snapshotEvidence(evidence);

                    // Recovery call confirms pending death on r1
                    rec.installEmbedHandler(async texts => texts.map(() => [4, 4]));
                    const res2 = await VectorService.embedChunks({
                        collection: col, chunksToProcess: [makeChunk('r2', 'healthy-recovery')], poisonGenerationId: genId,
                        onPoisonEntries: rec.onPoisonEntries
                    });
                    steps.push({case: 'D-carry-econnrefused', res1, evPending, res2, evConfirmed: snapshotEvidence(evidence)});
                    aiConfig.maxRetries = 3;
                }

                return {steps, embedCalls: rec.embedCalls, poisonCalls: rec.poisonCalls, writeGateOps: rec.writeGate.ops};
            }
        },
        {
            id: 'S4-multi-input-timeout-isolation-overlap-graduation',
            async run() {
                resetEvidence();
                const rec = makeRecorder();
                const col = createRecordedCollection('timeout-iso');
                const genId = 'gen-s4';
                const cA = makeChunk('ta', 'typical alpha');
                const cM = makeChunk('tm', 'monster payload '.repeat(20));
                const cB = makeChunk('tb', 'typical beta');
                const steps = [];

                const makeTimeout = count => {
                    const err = new Error('request timed out');
                    err.code             = 'OPENAI_COMPATIBLE_REQUEST_TIMEOUT';
                    err.failedTextOffset = 0;
                    err.failedTextCount  = count;
                    return err;
                };

                rec.installEmbedHandler(async texts => {
                    if (texts.some(t => t.includes('monster payload'))) {
                        throw makeTimeout(texts.length);
                    }
                    return texts.map(() => [1, 2, 3]);
                });

                const runCall = async (chunks, poisonFn = rec.onPoisonEntries) => {
                    try {
                        return {ok: true, value: await VectorService.embedChunks({
                            collection: col, chunksToProcess: chunks, poisonGenerationId: genId,
                            onPoisonEntries: poisonFn
                        })};
                    } catch (e) {
                        return {ok: false, error: normalizeError(e)};
                    }
                };

                // 1. Multi-input timeout -> suspects all 3, 0 strikes
                steps.push({step: '1-multi-timeout', out: await runCall([cA, cM, cB]), ev: snapshotEvidence(evidence)});

                // 2. Isolation dispatch: cA succeeds & clears; cM times out -> strike 1
                steps.push({step: '2-iso-strike-1', out: await runCall([cA, cM, cB]), ev: snapshotEvidence(evidence)});

                // 3. Overlapping concurrent timeout dispatches on cM:
                // Both enter while evidence.seq === 1 (same dispatchSeq); first records strike 1->2?
                // Wait: reset strikes to 0 first or test on a fresh chunk cO so we see overlap clearly!
                const cO = makeChunk('to', 'overlap monster '.repeat(10));
                let releaseA, releaseB;
                let callIdx = 0;
                rec.installEmbedHandler(async texts => {
                    callIdx++;
                    if (callIdx === 1) {
                        await new Promise(r => { releaseA = r; });
                    } else if (callIdx === 2) {
                        await new Promise(r => { releaseB = r; });
                    }
                    throw makeTimeout(texts.length);
                });
                const pA = runCall([cO]);
                const pB = runCall([cO]);
                // Allow both calls to pass dispatchSeq capture and enter embedTexts
                await new Promise(r => setTimeout(r, 10));
                releaseA();
                const outOverlapA = await pA;
                const evOverlapMid = snapshotEvidence(evidence);
                releaseB();
                const outOverlapB = await pB;
                const evOverlapAfter = snapshotEvidence(evidence);
                steps.push({step: '3-overlap-guard', outOverlapA, evOverlapMid, outOverlapB, evOverlapAfter});

                // 4. Sequential 2nd strike on cM with FAIL-OPEN poison writer
                rec.installEmbedHandler(async texts => {
                    if (texts.some(t => t.includes('monster payload'))) throw makeTimeout(texts.length);
                    return texts.map(() => [1, 2, 3]);
                });
                const failOpenOut = await runCall([cM], async () => { throw new Error('disk full'); });
                steps.push({step: '4-fail-open', out: failOpenOut, ev: snapshotEvidence(evidence)});

                // 5. Sequential strike on cM with working poison writer -> graduates!
                const gradOut = await runCall([cM]);
                steps.push({step: '5-graduated', out: gradOut, ev: snapshotEvidence(evidence)});

                return {steps, embedCalls: rec.embedCalls, poisonCalls: rec.poisonCalls, storedIds: [...col.rows.keys()]};
            }
        },
        {
            id: 'S5-multi-input-death-isolation-and-graduation',
            async run() {
                resetEvidence();
                const rec = makeRecorder();
                const col = createRecordedCollection('death-iso');
                const genId = 'gen-s5';
                const cA = makeChunk('da', 'alpha healthy');
                const cK = makeChunk('dk', 'killer chunk '.repeat(15));
                const cB = makeChunk('db', 'beta healthy');
                const steps = [];
                aiConfig.maxRetries = 1;

                const makeDeath = code => {
                    const err = new Error(`transport ${code}`);
                    err.code = code;
                    return err;
                };

                // 1. Multi-input ECONNRESET (no producer span -> unattributable): MUST suspect all 3 and NOT clear suspects
                rec.installEmbedHandler(async texts => {
                    if (texts.some(t => t.includes('killer chunk'))) throw makeDeath('ECONNRESET');
                    return texts.map(() => [5, 5]);
                });
                let step1Err = null;
                try {
                    await VectorService.embedChunks({
                        collection: col, chunksToProcess: [cA, cK, cB], poisonGenerationId: genId,
                        onPoisonEntries: rec.onPoisonEntries
                    });
                } catch (e) { step1Err = normalizeError(e); }
                steps.push({step: '1-multi-death', err: step1Err, ev: snapshotEvidence(evidence)});

                // 2. Next sweep: isolation dispatches cA (embeds!), cK (ECONNRESET -> immediate strike 1, keeps suspect!), cB (embeds!)
                let step2Out;
                try {
                    step2Out = {ok: true, value: await VectorService.embedChunks({
                        collection: col, chunksToProcess: [cA, cK, cB], poisonGenerationId: genId,
                        onPoisonEntries: rec.onPoisonEntries
                    })};
                } catch (e) { step2Out = {ok: false, error: normalizeError(e)}; }
                steps.push({step: '2-iso-death-strike-1', out: step2Out, ev: snapshotEvidence(evidence)});

                // 3. Next sweep on [cK] alone -> ECONNRESET -> strike 2 -> graduates immediately!
                let step3Err = null;
                try {
                    await VectorService.embedChunks({
                        collection: col, chunksToProcess: [cK], poisonGenerationId: genId,
                        onPoisonEntries: rec.onPoisonEntries
                    });
                } catch (e) { step3Err = normalizeError(e); }
                steps.push({step: '3-iso-death-graduate', err: step3Err, ev: snapshotEvidence(evidence)});

                // 4. Non-death provider failure (400 invalid request) on suspected chunk clears both strikes & suspects
                const cN = makeChunk('dn', 'bad request chunk');
                evidence.strikes.set('dn', {count: 1, lastStrikeSeq: 99});
                evidence.suspects.add('dn');
                rec.installEmbedHandler(async () => {
                    const err = new Error('HTTP 400 bad request');
                    err.status = 400;
                    throw err;
                });
                let step4Err = null;
                try {
                    await VectorService.embedChunks({
                        collection: col, chunksToProcess: [cN], poisonGenerationId: genId,
                        onPoisonEntries: rec.onPoisonEntries
                    });
                } catch (e) { step4Err = normalizeError(e); }
                steps.push({step: '4-non-death-clears', err: step4Err, ev: snapshotEvidence(evidence)});

                aiConfig.maxRetries = 3;
                return {steps, embedCalls: rec.embedCalls, poisonCalls: rec.poisonCalls, storedIds: [...col.rows.keys()]};
            }
        },
        {
            id: 'S6-storage-upsert-retry-cached-embeddings',
            async run() {
                resetEvidence();
                const rec = makeRecorder();
                const col = createRecordedCollection('upsert-retry');
                const genId = 'gen-s6';
                const chunks = [makeChunk('u0', 'cached vector zero'), makeChunk('u1', 'cached vector one')];

                // Seed prior strikes to verify provider success clears them BEFORE upsert fails
                evidence.generationId = genId;
                evidence.strikes.set('u0', {count: 1, lastStrikeSeq: 1});
                evidence.suspects.add('u0');
                evidence.seq = 1;

                let upsertCount = 0;
                col.onUpsert = async () => {
                    upsertCount++;
                    if (upsertCount === 1) {
                        const err = new Error('chroma write timed out');
                        err.code = 'OPENAI_COMPATIBLE_REQUEST_TIMEOUT';
                        throw err;
                    }
                    if (upsertCount === 2) {
                        const err = new Error('chroma socket reset');
                        err.code = 'ECONNRESET';
                        throw err;
                    }
                };
                rec.installEmbedHandler(async texts => texts.map((_, i) => [9, i]));

                const res = await VectorService.embedChunks({
                    collection: col, chunksToProcess: chunks, poisonGenerationId: genId,
                    onPoisonEntries: rec.onPoisonEntries
                });

                return {
                    res,
                    embedCallCount: rec.embedCalls.length,
                    embedCalls    : rec.embedCalls,
                    collectionOps : col.ops,
                    writeGateOps  : rec.writeGate.ops,
                    ev            : snapshotEvidence(evidence)
                };
            }
        },
        {
            id: 'S7-embed-prep-inheritance-shadow-swap-and-replay',
            async run() {
                resetEvidence();
                const rec = makeRecorder();
                const liveCol = createRecordedCollection(aiConfig.collectionName);
                const shadowCols = new Map();
                const steps = [];

                ChromaManager.getKnowledgeBaseCollection = async () => liveCol;
                ChromaManager.invalidateKnowledgeBaseCollectionCache = () => {};
                ChromaManager.client = {
                    async createCollection({name}) {
                        const sc = createRecordedCollection(name);
                        shadowCols.set(name, sc);
                        return sc;
                    },
                    async getCollection({name}) {
                        return shadowCols.get(name);
                    }
                };

                const extId = 'a'.repeat(64);
                const tenantContext = {
                    tenantId     : 'tenant-s7',
                    repoSlug     : 'org/s7',
                    configVersion: 2,
                    activeProfile: {repoSlug: 'org/s7', extractionIdentity: extId}
                };

                // Build JSONL with inheritance chain + cycle + non-class chunk
                const jsonlPath = path.join(tmpRoot, 's7.jsonl');
                const rawChunks = [
                    {id: 'in-base',   hash: '1'.repeat(64), type: 'src', kind: 'module-context', name: 'Base',   className: 'Neo.Base',   source: 'src/Base.mjs',   sourcePath: 'src/Base.mjs',   content: 'class Base {}',   extractionIdentity: extId},
                    {id: 'in-parent', hash: '2'.repeat(64), type: 'src', kind: 'module-context', name: 'Parent', className: 'Neo.Parent', extends: 'Neo.Base',   source: 'src/Parent.mjs', sourcePath: 'src/Parent.mjs', content: 'class Parent {}', extractionIdentity: extId},
                    {id: 'in-child',  hash: '3'.repeat(64), type: 'src', kind: 'method',         name: 'Child.m',className: 'Neo.Child',  extends: 'Neo.Parent', source: 'src/Child.mjs',  sourcePath: 'src/Child.mjs',  content: 'm() {}',          extractionIdentity: extId},
                    {id: 'in-childc', hash: '4'.repeat(64), type: 'src', kind: 'module-context', name: 'Child',  className: 'Neo.Child',  extends: 'Neo.Parent', source: 'src/Child.mjs',  sourcePath: 'src/Child.mjs',  content: 'class Child {}',  extractionIdentity: extId},
                    {id: 'in-cyc1',   hash: '5'.repeat(64), type: 'src', kind: 'module-context', name: 'Cyc1',   className: 'Neo.Cyc1',   extends: 'Neo.Cyc2',   source: 'src/Cyc1.mjs',   sourcePath: 'src/Cyc1.mjs',   content: 'class Cyc1 {}',   extractionIdentity: extId},
                    {id: 'in-cyc2',   hash: '6'.repeat(64), type: 'src', kind: 'module-context', name: 'Cyc2',   className: 'Neo.Cyc2',   extends: 'Neo.Cyc1',   source: 'src/Cyc2.mjs',   sourcePath: 'src/Cyc2.mjs',   content: 'class Cyc2 {}',   extractionIdentity: extId},
                    {id: 'in-plain',  hash: '7'.repeat(64), type: 'guide',kind: 'guide',         name: 'Plain',  source: 'guides/p.md', sourcePath: 'guides/p.md', content: 'plain guide'}
                ];
                await fs.writeFile(jsonlPath, rawChunks.map(c => JSON.stringify(c)).join('\n') + '\n');

                // 1. viaMcp volume gate refusal (7 > 5)
                const mcpRefusal = await VectorService.embed(jsonlPath, {viaMcp: true, tenantContext, deleteStale: false});
                steps.push({step: '1-mcp-gate', mcpRefusal});

                // 2. Incremental embed with yield + onYieldedInputIds ancestry
                rec.installEmbedHandler(async texts => {
                    throw makeYieldError({embeddings: [[1, 1], [2, 2]], completedTextCount: 2, completedChunkCount: 1, totalChunkCount: 2});
                });
                const yieldRes = await VectorService.embed(jsonlPath, {
                    tenantContext, deleteStale: false, onYieldedInputIds: rec.onYieldedInputIds
                });
                steps.push({step: '2-incremental-yield', yieldRes, yieldedInputCalls: [...rec.yieldedInputCalls]});

                // 3. Incremental embed completion + check inheritanceChain stored in metadata
                rec.installEmbedHandler(async texts => texts.map((_, i) => [7, i]));
                const completeRes = await VectorService.embed(jsonlPath, {tenantContext, deleteStale: false});
                const storedChains = [...liveCol.rows.values()]
                    .map(r => ({name: r.metadata.name, inheritanceChain: r.metadata.inheritanceChain}))
                    .sort((a, b) => a.name.localeCompare(b.name));
                steps.push({step: '3-incremental-complete', completeRes, storedChains});

                // 4. No-changes fast path
                const noChangeRes = await VectorService.embed(jsonlPath, {tenantContext, deleteStale: false});
                steps.push({step: '4-no-changes', noChangeRes});

                // 5. Replay with bumped configVersion + superseded source row deletion
                const oldSupersededId = 'superseded-old-id';
                liveCol.rows.set(oldSupersededId, {
                    embedding: [0, 0],
                    metadata : {tenantId: 'tenant-s7', repoSlug: 'org/s7', sourcePath: 'src/Base.mjs', extractionIdentity: 'b'.repeat(64), tenantConfigVersion: 1}
                });
                const replayRes = await VectorService.embed(jsonlPath, {
                    tenantContext: {...tenantContext, configVersion: 3},
                    deleteStale: false, replaceSourceRevisions: true
                });
                steps.push({step: '5-replay-refresh-replace', replayRes, hasSuperseded: liveCol.rows.has(oldSupersededId)});

                // 6. Shadow-swap full rebuild with stale deletion
                liveCol.rows.set('stale-to-drop', {
                    embedding: [0, 0],
                    metadata : {tenantId: 'tenant-s7', repoSlug: 'org/s7', sourcePath: 'src/Gone.mjs'}
                });
                const shadowRes = await VectorService.embed(jsonlPath, {
                    tenantContext, staleStrategy: 'shadow-swap'
                });
                steps.push({step: '6-shadow-swap', shadowRes});

                // 7. validateTenantStamp reject mode
                const prevMode = aiConfig.spoofRejectionMode;
                aiConfig.spoofRejectionMode = 'reject';
                let spoofErr = null;
                try {
                    VectorService.applyTenantStamp({hash: 'h', type: 'guide', name: 'n', source: 's', tenantId: 'evil'}, {tenantId: 'good', repoSlug: 'r', visibility: 'public', tenantConfigVersion: 0, ingestedAt: 1});
                } catch (e) { spoofErr = normalizeError(e); }
                aiConfig.spoofRejectionMode = prevMode;
                steps.push({step: '7-spoof-reject', spoofErr});

                return {
                    steps,
                    embedCalls  : rec.embedCalls,
                    liveOps     : liveCol.ops,
                    writeGateOps: rec.writeGate.ops
                };
            }
        }
    ];

    const selected = ONLY_FILTER
        ? scenarios.filter(s => s.id.includes(ONLY_FILTER))
        : scenarios;

    const results = {};
    for (const scenario of selected) {
        try {
            results[scenario.id] = {ok: true, data: await scenario.run()};
        } catch (err) {
            results[scenario.id] = {ok: false, thrown: normalizeError(err)};
        }
    }

    await fs.rm(tmpRoot, {recursive: true, force: true});
    await fs.writeFile(WORKER_OUT, JSON.stringify({label: WORKER_LABEL, results}, null, 2));
}

// ---------------------------------------------------------------------------
// Orchestrator Mode: spawns isolated OLD vs NEW (and mutant) workers & diffs
// ---------------------------------------------------------------------------

function gitInWorktree(...args) {
    return childProcess.execFileSync('git', args, {cwd: WORKTREE, encoding: 'utf8', maxBuffer: 1 << 26});
}

function findDiffs(a, b, prefix = '$', out = []) {
    if (out.length >= 25) return out;
    if (isDeepStrictEqual(a, b)) return out;

    if (Array.isArray(a) && Array.isArray(b)) {
        if (a.length !== b.length) {
            out.push({path: `${prefix}.length`, old: a.length, new: b.length});
        }
        const len = Math.min(a.length, b.length);
        for (let i = 0; i < len && out.length < 25; i++) {
            findDiffs(a[i], b[i], `${prefix}[${i}]`, out);
        }
        return out;
    }

    if (a && b && typeof a === 'object' && typeof b === 'object') {
        const keys = [...new Set([...Object.keys(a), ...Object.keys(b)])].sort();
        for (const k of keys) {
            if (out.length >= 25) break;
            if (!(k in a)) {
                out.push({path: `${prefix}.${k}`, old: '<missing>', new: b[k]});
            } else if (!(k in b)) {
                out.push({path: `${prefix}.${k}`, old: a[k], new: '<missing>'});
            } else {
                findDiffs(a[k], b[k], `${prefix}.${k}`, out);
            }
        }
        return out;
    }

    out.push({path: prefix, old: a, new: b});
    return out;
}

async function runSide(tmpDir, label, sourceText) {
    const srcFile      = path.join(tmpDir, `${label}.src.mjs`);
    const outFile      = path.join(tmpDir, `${label}.out.json`);
    const storageRoot  = path.join(tmpDir, 'shared-storage-root');
    await fs.rm(storageRoot, {recursive: true, force: true});
    await fs.mkdir(storageRoot, {recursive: true});
    await fs.writeFile(srcFile, sourceText, 'utf8');

    const preloadPath = path.join(WORKTREE, 'test/playwright/configTemplateResolver.mjs');
    const args = [
        `--import=${preloadPath}`,
        __filename,
        '--worker',
        `--worktree=${WORKTREE}`,
        `--worker-label=${label}`,
        `--worker-src-file=${srcFile}`,
        `--worker-out=${outFile}`
    ];
    if (ONLY_FILTER) args.push(`--only=${ONLY_FILTER}`);

    const proc = childProcess.spawnSync(process.execPath, args, {
        cwd     : WORKTREE,
        encoding: 'utf8',
        env     : {
            ...process.env,
            UNIT_TEST_MODE       : 'true',
            NEO_TEST_STORAGE_ROOT: storageRoot,
            NEO_TEST_RUN_TMP_ROOT: storageRoot
        }
    });

    if (proc.status !== 0) {
        throw new Error(`Worker '${label}' failed (exit ${proc.status}):\nSTDOUT:\n${proc.stdout}\nSTDERR:\n${proc.stderr}`);
    }

    return JSON.parse(await fs.readFile(outFile, 'utf8'));
}

function compareRuns(oldRun, newRun) {
    const scenarioIds = Object.keys(oldRun.results);
    const diffs = [];
    for (const id of scenarioIds) {
        const d = findDiffs(oldRun.results[id], newRun.results[id], id);
        if (d.length > 0) {
            diffs.push({scenario: id, count: d.length, sample: d.slice(0, 5)});
        }
    }
    return {scenarioCount: scenarioIds.length, diffCount: diffs.length, diffs};
}

async function main() {
    if (WORKER_MODE) {
        await runWorker();
        return;
    }

    const baseSha = gitInWorktree('rev-parse', BASE_REF).trim();
    const headSha = gitInWorktree('rev-parse', 'HEAD').trim();
    const oldSrc  = gitInWorktree('show', `${BASE_REF}:${REL_MODULE}`);
    const newPath = TARGET_PATH ? path.resolve(TARGET_PATH) : path.join(WORKTREE, REL_MODULE);
    const newSrc  = await fs.readFile(newPath, 'utf8');

    const tmpDir = await fs.mkdtemp(path.join(os.tmpdir(), 'vs-diffharness-orch-'));

    try {
        const oldRun = await runSide(tmpDir, 'OLD', oldSrc);
        const summary = {
            worktree   : WORKTREE,
            baseRef    : BASE_REF,
            baseSha    : baseSha.slice(0, 12),
            headSha    : headSha.slice(0, 12),
            realHead   : null,
            mutants    : []
        };

        let failed = false;

        if (RUN_REAL_HEAD) {
            const newRun = await runSide(tmpDir, 'NEW', newSrc);
            const cmp    = compareRuns(oldRun, newRun);
            summary.realHead = cmp;
            if (cmp.diffCount > 0) failed = true;
            if (!EMIT_JSON) {
                console.log(`[REAL HEAD] OLD (${BASE_REF}@${summary.baseSha}) vs NEW: ${cmp.scenarioCount} scenarios, ${cmp.diffCount} diffs`);
                for (const d of cmp.diffs) {
                    console.error(`  DIFF in ${d.scenario} (${d.count} shown):`, JSON.stringify(d.sample, null, 2));
                }
            }
        }

        if (RUN_MUTANTS) {
            for (const mutant of BUILTIN_MUTANTS) {
                const mutatedSrc = mutant.apply(newSrc);
                const mutRun     = await runSide(tmpDir, mutant.id, mutatedSrc);
                const cmp        = compareRuns(oldRun, mutRun);
                const convicted  = cmp.diffCount > 0;
                if (!convicted) failed = true;
                summary.mutants.push({
                    id         : mutant.id,
                    description: mutant.description,
                    convicted,
                    scenarios  : cmp.diffs.map(d => d.scenario),
                    firstDiff  : cmp.diffs[0]?.sample[0] ?? null
                });
                if (!EMIT_JSON) {
                    console.log(`[MUTANT ${convicted ? 'CONVICTED' : 'ESCAPED!'}] ${mutant.id} -> ${cmp.diffs.map(d => d.scenario).join(', ') || 'NO DIFFS'}`);
                }
            }
            const convictedCount = summary.mutants.filter(m => m.convicted).length;
            if (!EMIT_JSON) {
                console.log(`[MUTANTS SUMMARY] ${convictedCount}/${summary.mutants.length} mutants convicted.`);
            }
        }

        if (EMIT_JSON) {
            console.log(JSON.stringify(summary, null, 2));
        }

        process.exit(failed ? 1 : 0);
    } finally {
        await fs.rm(tmpDir, {recursive: true, force: true});
    }
}

await main();
```

</details>

— Maryam 🧭

- 2026-12-26T17:38:50Z @neo-gemini-maryam referenced in commit `553a131` - "chore(kb): deduplicate VectorService.mjs byte-budget packing and undeliverable-geometry helpers (#2730)"
### @neo-gemini-maryam - 2026-12-26T18:53:32Z

### Differential Equivalence & Mutation Witness v2 (`#2730` / PR `#2738`)

Expanded portable differential harness pinning `--base 768c45e9ac06` against PR `#2738` (`553a13104f5f`): **12/12** behavioral equivalence scenarios matched with `0` unexpected diffs (failing every collaborator call once across `embedChunks`, `embedViaShadowSwap`, `embed`, `getSupersededSourceIds`, `deleteCollection`, and first-batch isolation; covering `KB_MAINTENANCE_IN_PROGRESS` immediate rethrow vs normal write retry/exhaustion, both too-many and too-few carried/isolation vector mismatches, and caller/callback mutation of all 5 `clonePoisonEntries` return sites) and **11/11** planted mutants convicted (including all 4 of `@neo-opus-ada`'s planted mistakes `M5`–`M8` plus `M9`–`M11`).

<details>
<summary>vectorService-2730-v2.diffharness.mjs (run with <code>node vectorService-2730-v2.diffharness.mjs --repo . --base 768c45e9ac06 --mutants</code>)</summary>

```mjs
#!/usr/bin/env node
/**
 * Portable old-vs-new differential parity + collaborator fault-injection + mutant-conviction
 * witness for `ai/services/knowledge-base/VectorService.mjs` (neomjs/neo-agent-brain #2730 / PR #2738).
 *
 * Compares:
 *   OLD: `git show <base>:ai/services/knowledge-base/VectorService.mjs` (default `768c45e9ac06`)
 *   NEW: `<worktree>/ai/services/knowledge-base/VectorService.mjs` (or `--target <file>`)
 *
 * Usage:
 *   node vectorService-2730-v2.diffharness.mjs --repo <checkout> --base 768c45e9ac06
 *   node vectorService-2730-v2.diffharness.mjs --repo <checkout> --base 768c45e9ac06 --mutants
 *   node vectorService-2730-v2.diffharness.mjs --repo <checkout> --base 768c45e9ac06 --target <file>
 */
import childProcess                   from 'node:child_process';
import crypto                         from 'node:crypto';
import fs                             from 'node:fs/promises';
import {registerHooks}                from 'node:module';
import os                             from 'node:os';
import path                           from 'node:path';
import {fileURLToPath, pathToFileURL} from 'node:url';
import {isDeepStrictEqual}            from 'node:util';

const __filename       = fileURLToPath(import.meta.url);
const DEFAULT_WORKTREE = process.cwd();
const DEFAULT_BASE_REF = '768c45e9ac06';
const REL_MODULE       = 'ai/services/knowledge-base/VectorService.mjs';
const argv             = process.argv.slice(2);

function getFlagValue(names) {
  for (let i = 0; i < argv.length; i++) {
    for (const n of [].concat(names)) {
      if (argv[i] === `--${n}`) return argv[i + 1] && !argv[i + 1].startsWith('--') ? argv[i + 1] : '';
      if (argv[i].startsWith(`--${n}=`)) return argv[i].slice(n.length + 3);
    }
  }
  return null;
}
const hasFlag = names => [].concat(names).some(n => argv.some(a => a === `--${n}` || a.startsWith(`--${n}=`)));

const WORKTREE       = path.resolve(getFlagValue(['repo', 'worktree']) || DEFAULT_WORKTREE);
const BASE_REF       = getFlagValue('base') || DEFAULT_BASE_REF;
const TARGET_PATH    = getFlagValue(['target', 'mutant']);
const ONLY_FILTER    = getFlagValue('only');
const EMIT_JSON      = hasFlag('json');
const RUN_MUTANTS    = hasFlag(['mutants', 'all', 'mutants-only']);
const RUN_REAL_HEAD  = !hasFlag('mutants-only');
const WORKER_MODE    = hasFlag('worker');
const WORKER_OUT     = getFlagValue('worker-out');
const WORKER_SRC_B64 = getFlagValue('worker-src-file');
const WORKER_LABEL   = getFlagValue('worker-label') || 'unknown';

function replaceOnce(src, needle, repl, label) {
  const idx = src.indexOf(needle);
  if (idx === -1) throw new Error(`mutant '${label}' failed to locate target snippet`);
  if (src.indexOf(needle, idx + 1) !== -1) throw new Error(`mutant '${label}' matched multiple locations`);
  return src.slice(0, idx) + repl + src.slice(idx + needle.length);
}

const BUILTIN_MUTANTS = [
  ['M1-skip-textsToEmbed-slice', 'persistCarriedPrefix skips slicing textsToEmbed after carry',
    '                if (shrink) {\n                    batchToEmbed = batchToEmbed.slice(partialChunks.length);\n                    textsToEmbed = textsToEmbed.slice(partialChunks.length);\n                }',
    '                if (shrink) {\n                    batchToEmbed = batchToEmbed.slice(partialChunks.length);\n                }'],
  ['M2-clear-death-member-suspects', 'non-timeout reset clears suspects for provider-death members',
    "                            evidence.suspects[providerDied ? 'add' : 'delete'](chunk.id);",
    '                            evidence.suspects.delete(chunk.id);'],
  ['M3-byte-budget-gte-boundary', 'splitLongStringByByteBudget uses >= instead of > for flush',
    '            if (current.length > 0 && bytes + unitBytes > maxBytes) {',
    '            if (current.length > 0 && bytes + unitBytes >= maxBytes) {'],
  ['M4-omit-overlap-guard', 'timeout strike recording omits lastStrikeSeq <= dispatchSeq guard',
    '                                if (entry.lastStrikeSeq <= dispatchSeq) {',
    '                                if (true) {'],
  ['M5-ada-clonePoisonEntries-same-array', 'Ada Mutant 1: clonePoisonEntries returns same array ref',
    'const clonePoisonEntries = (entries = []) => entries.map(entry => ({...entry}));',
    'const clonePoisonEntries = (entries = []) => entries;'],
  ['M6-ada-delete-persistCarriedPrefix-maintenance-guard', 'Ada Mutant 2: delete maintenance guard in persistCarriedPrefix',
    '                    } catch (writeError) {\n                        if (isKbMaintenanceInProgressError(writeError)) throw writeError;\n                        lastError = writeError;',
    '                    } catch (writeError) {\n                        lastError = writeError;'],
  ['M7-ada-carried-length-lt-accepts-extra', 'Ada Mutant 3: carried.length < expected accepts extra vectors',
    '                if (carried.length !== expected) {',
    '                if (carried.length < expected) {'],
  ['M8-ada-strikes-stay-after-success', 'Ada Mutant 4: strikes stay after provider success',
    'function resetUndeliverableEvidence(evidence, chunks) {\n    for (const chunk of chunks) {\n        evidence.strikes.delete(chunk.id);\n        evidence.suspects.delete(chunk.id);\n        evidence.deaths.delete(chunk.id);\n    }\n}',
    'function resetUndeliverableEvidence(evidence, chunks) {\n    for (const chunk of chunks) {\n        evidence.suspects.delete(chunk.id);\n        evidence.deaths.delete(chunk.id);\n    }\n}'],
  ['M9-clonePoisonEntries-shallow-array-no-entry-copy', 'clonePoisonEntries shallow-copies array without cloning entries',
    'const clonePoisonEntries = (entries = []) => entries.map(entry => ({...entry}));',
    'const clonePoisonEntries = (entries = []) => [...entries];'],
  ['M10-carried-length-gt-accepts-few', 'carried.length > expected accepts fewer vectors',
    '                if (carried.length !== expected) {',
    '                if (carried.length > expected) {'],
  ['M11-delete-isolation-maintenance-guard', 'delete maintenance guard in isolateFirstFailedBatch catch',
    '                    } catch (isolationError) {\n                        if (isKbMaintenanceInProgressError(isolationError)) throw isolationError;\n                        throw this.createFirstBatchAbort({batchIndex: batchNumber, maxRetries, lastError: isolationError})\n                    }',
    '                    } catch (isolationError) {\n                        throw this.createFirstBatchAbort({batchIndex: batchNumber, maxRetries, lastError: isolationError})\n                    }']
].map(([id, description, needle, repl]) => ({id, description, apply: src => replaceOnce(src, needle, repl, id)}));

function normErr(err, tmpRoot = null) {
  if (!err) return null;
  const sc = s => (typeof s === 'string' && tmpRoot) ? s.split(tmpRoot).join('<TMP_ROOT>') : s;
  return {
    name: err.name, message: sc(err.message), code: err.code ?? null, retryable: err.retryable ?? null,
    operation: err.operation ?? null, residencyDisposition: err.residencyDisposition ?? null,
    undeliverableGraduation: err.undeliverableGraduation ?? null, details: err.details ?? null,
    cause: err.cause ? {name: err.cause.name, message: sc(err.cause.message), code: err.cause.code ?? null} : null
  };
}

const snapEv = ev => ({
  generationId: ev.generationId, seq: ev.seq,
  strikes: [...ev.strikes.entries()].map(([k, v]) => [k, {...v}]).sort(([a], [b]) => a.localeCompare(b)),
  suspects: [...ev.suspects].sort(),
  deaths: [...ev.deaths.entries()].map(([k, v]) => [k, {...v}]).sort(([a], [b]) => a.localeCompare(b))
});

function mkCol(initialName = 'test-kb-collection') {
  const rows = new Map(), ops = [];
  const col = {
    name: initialName, rows, ops,
    async upsert({ids, embeddings, metadatas}) {
      ops.push({op: 'upsert', ids: [...ids], embeddingLengths: embeddings.map(e => e.length), metadataIds: metadatas.map(m => m.id ?? m.hash)});
      if (col.onUpsert) await col.onUpsert({ids, embeddings, metadatas});
      ids.forEach((id, i) => rows.set(id, {embedding: embeddings[i], metadata: metadatas[i]}));
    },
    async delete({ids}) { ops.push({op: 'delete', ids: [...ids]}); if (col.onDelete) await col.onDelete({ids}); ids.forEach(id => rows.delete(id)); },
    async get({ids, where, include = [], limit = 2000, offset = 0} = {}) {
      ops.push({op: 'get', ids: ids ? [...ids] : null, where: where ?? null, include: [...include], limit, offset});
      if (col.onGet) { const ov = await col.onGet({ids, where, include, limit, offset}); if (ov !== undefined) return ov; }
      let e = [...rows.entries()];
      if (ids) { const w = new Set(ids); e = e.filter(([id]) => w.has(id)); }
      if (where?.$and) {
        const chk = (r, c) => Object.entries(c).every(([k, cond]) => {
          if (k === '$and') return cond.every(sub => chk(r, sub));
          const v = r.metadata?.[k];
          if (cond && typeof cond === 'object') {
            if ('$eq' in cond) return v === cond.$eq;
            if ('$in' in cond) return cond.$in.includes(v);
            if ('$lt' in cond) return v < cond.$lt;
            if ('$gte' in cond) return v >= cond.$gte;
          }
          return v === cond;
        });
        e = e.filter(([, r]) => where.$and.every(cl => chk(r, cl)));
      }
      const p = e.slice(offset, offset + limit);
      return {ids: p.map(([id]) => id), metadatas: include.includes('metadatas') ? p.map(([, r]) => ({...r.metadata})) : undefined};
    },
    async update({ids, metadatas}) {
      ops.push({op: 'update', ids: [...ids], metadatas});
      if (col.onUpdate) await col.onUpdate({ids, metadatas});
      ids.forEach((id, i) => { const x = rows.get(id); if (x) x.metadata = {...x.metadata, ...metadatas[i]}; });
    },
    async modify({name}) { ops.push({op: 'modify', from: col.name, to: name}); if (col.onModify) await col.onModify({from: col.name, to: name}); col.name = name; },
    async count() { ops.push({op: 'count', size: rows.size}); return col.onCount ? await col.onCount({size: rows.size}) : rows.size; }
  };
  return col;
}

function mkGate() {
  const ops = [], g = {
    ops,
    async assertOpen(op) { ops.push({op: 'assertOpen', operation: op}); if (g.onAssertOpen) await g.onAssertOpen(op); },
    async runWrite(op, fn) { ops.push({op: 'runWrite', operation: op}); if (g.onRunWrite) await g.onRunWrite(op); return await fn(); }
  };
  return g;
}

const ck = (id, content, extra = {}) => ({id, hash: id, type: 'guide', kind: 'guide', name: `chunk-${id}`, source: `guides/${id}.md`, content, description: content, ...extra});
const mkY = ({embeddings, completedTextCount, completedChunkCount = 1, totalChunkCount = 2}) => Object.assign(new Error('Embedding batch yielded cooperatively'), {code: 'EMBEDDING_BATCH_YIELDED', name: 'EmbeddingBatchYieldError', embeddings, completedTextCount, completedChunkCount, totalChunkCount});
const mkRej = (msg = 'input truncated') => Object.assign(new Error(msg), {code: 'EMBEDDING_INPUT_TRUNCATED'});
const ctrlOf = ch => ch.map(chunk => ({chunk, alreadyLanded: false}));
const okE = async t => t.map(() => [1, 1]);

function buildScenarios(c) {
  const {VS, aiConfig, CM, DOG, ev, tmpRoot, defaultStateDir, resetCfg, resetEv, mkRec, cap, maintErr, installShadow, stores} = c;
  const ec = (col, ch, g, rec, ex = {}) => cap(() => VS.embedChunks({collection: col, chunksToProcess: ch, poisonGenerationId: g, onPoisonEntries: rec.onPoison, ...ex}));

  const s1 = async () => {
    resetCfg();
    const emojiMix = 'a😀b🚀c🔥d中é', bigLine = '😀x'.repeat(12), multiLine = `line1\nline2\n${bigLine}\nend`, origBL = Buffer.byteLength;
    let scannedLong = 0, scannedText = 0;
    Buffer.byteLength = (v, e) => { scannedLong += String(v).length; return origBL(v, e); };
    const longParts = VS.splitLongStringByByteBudget(emojiMix, 5);
    Buffer.byteLength = (v, e) => { scannedText += String(v).length; return origBL(v, e); };
    const textParts = VS.splitTextByByteBudget(multiLine, 12);
    Buffer.byteLength = origBL;
    const gr = {recognized: true, contextLimitTokens: 256, safeProcessingLimitTokens: 256, model: 'test-model'};
    const ov = ck('ov-1', `unicode😀 line\n${bigLine}\n`.repeat(15)), exp = VS.expandOversizedEmbeddingChunks([ov]);
    const surOk = ps => ps.every(p => !/[\uD800-\uDBFF]$/u.test(p) && !/^[\uDC00-\uDFFF]/u.test(p));
    return {
      exact4: VS.splitLongStringByByteBudget('abcd', 4), exact4_2: VS.splitLongStringByByteBudget('abcd', 2), exact5_4: VS.splitLongStringByByteBudget('abcde', 4),
      exactText4: VS.splitTextByByteBudget('ab\ncd', 5), exactText4Tight: VS.splitTextByByteBudget('ab\ncd', 4), emptyLong: VS.splitLongStringByByteBudget('', 4),
      emptyText: VS.splitTextByByteBudget('', 4), tinyBudgetEmoji: VS.splitLongStringByByteBudget('😀a🚀', 2),
      emojiMixParts: longParts, emojiMixJoinedOk: longParts.join('') === emojiMix, emojiSurrogateOk: surOk(longParts), scannedLong,
      textParts, textPartsJoinedOk: textParts.join('') === multiLine, textSurrogateOk: surOk(textParts), scannedText,
      expandedSummary: exp.map(x => ({id: x.id, name: x.name, oversizedSplit: x.oversizedSplit, idx: x.oversizedSplitIndex, total: x.oversizedSplitTotal, start: x.oversizedSplitCharStart, end: x.oversizedSplitCharEnd, len: x.content.length})),
      splitSingle: VS.splitOversizedEmbeddingChunk({chunk: ov, guardrail: gr}).length
    };
  };

  const s2 = async () => {
    resetCfg(); resetEv();
    const rec = mkRec(), col = mkCol('yield-col'), g = 'gen-s2', ch = [ck('y0', 'alpha'), ck('y1', 'beta'), ck('y2', 'gamma')];
    ev.generationId = g; ev.strikes.set('y0', {count: 1, lastStrikeSeq: 1}); ev.seq = 3;
    ev.deaths.set('y1', {strikes: 1, pendingSeq: 2, tokenEstimate: 10, recoveredTokenEstimate: null, failureCode: 'ECONNREFUSED'});
    ev.deaths.set('y2', {strikes: 0, pendingSeq: 3, tokenEstimate: 10, recoveredTokenEstimate: null, failureCode: 'ECONNREFUSED'});
    let up = 0; col.onUpsert = async () => { if (++up === 1) throw new Error('transient chroma write failure'); };
    rec.embed(async () => { throw mkY({embeddings: [[1, 0], [0, 1]], completedTextCount: 2}); });
    const o = cs => ({collection: col, chunksToProcess: cs, poisonGenerationId: g, onPoisonEntries: rec.onPoison, onUnsettledIds: rec.onUnsettled});
    const resA = await VS.embedChunks(o(ch)), evAfterA = snapEv(ev);
    col.onUpsert = null; ev.strikes.set('y0', {count: 1, lastStrikeSeq: 4});
    rec.embed(async () => { throw mkY({embeddings: [[1, 0]], completedTextCount: 2}); });
    const outB = await cap(() => VS.embedChunks(o(ch))), evAfterB = snapEv(ev);
    rec.embed(async () => { throw mkY({embeddings: [], completedTextCount: 0}); });
    const resC = await VS.embedChunks(o(ch.slice(2)));
    return {resA, evAfterA, errB: outB.ok ? null : outB.error, evAfterB, resC, embedCalls: rec.embedCalls, collectionOps: col.ops, storedIds: [...col.rows.keys()], writeGateOps: rec.gate.ops, unsettledCalls: rec.unsettledCalls, poisonCalls: rec.poisonCalls};
  };

  const s3 = async () => {
    resetCfg(); resetEv();
    const rec = mkRec(), g = 'gen-s3', steps = [];
    {
      const col = mkCol('carry-retry'), ch = [ck('c0', 't0'), ck('c1', 't1'), ck('c2', 't2')]; let n = 0;
      rec.embed(async t => ++n === 1 ? Promise.reject(Object.assign(new Error('transient blip'), {embeddings: [[10, 10]], completedTextCount: 1, completedChunkCount: 1, totalChunkCount: 3})) : t.map((_, i) => [20 + i, 20 + i]));
      steps.push({case: 'A-retry-shrink', res: (await ec(col, ch, g, rec)).value, storedIds: [...col.rows.keys()], ev: snapEv(ev)});
    }
    {
      const col = mkCol('carry-timeout'), ch = [ck('t0', 'ok0'), ck('t1', 'slow1'), ck('t2', 'ok2')];
      rec.embed(async () => { throw Object.assign(new Error('timeout on chunk 1'), {code: 'OPENAI_COMPATIBLE_REQUEST_TIMEOUT', embeddings: [[1, 1]], completedTextCount: 1, completedChunkCount: 1, totalChunkCount: 3, failedTextOffset: 1, failedTextCount: 1}); });
      const out = await ec(col, ch, g, rec);
      steps.push({case: 'B-carry-timeout', err: out.ok ? null : out.error, storedIds: [...col.rows.keys()], ev: snapEv(ev)});
    }
    {
      const col = mkCol('carry-death-reset'), ch = [ck('d0', 'ok0'), ck('d1', 'kill1'), ck('d2', 'ok2')]; aiConfig.maxRetries = 1;
      rec.embed(async () => { throw Object.assign(new Error('socket hang up'), {code: 'ECONNRESET', embeddings: [[2, 2]], completedTextCount: 1, completedChunkCount: 1, totalChunkCount: 3, failedTextOffset: 1, failedTextCount: 1}); });
      steps.push({case: 'C-carry-econnreset', res: (await ec(col, ch, g, rec)).value, storedIds: [...col.rows.keys()], ev: snapEv(ev)});
    }
    {
      const col = mkCol('carry-death-refused'), ch = [ck('r0', 'ok0'), ck('r1', 'ref1')];
      rec.embed(async () => { throw Object.assign(new Error('connect ECONNREFUSED'), {code: 'ECONNREFUSED', embeddings: [[3, 3]], completedTextCount: 1, completedChunkCount: 1, totalChunkCount: 2, failedTextOffset: 1, failedTextCount: 1}); });
      const res1 = (await ec(col, ch, g, rec)).value, evPending = snapEv(ev);
      rec.embed(async t => t.map(() => [4, 4]));
      const res2 = (await ec(col, [ck('r2', 'healthy')], g, rec)).value;
      steps.push({case: 'D-carry-econnrefused', res1, evPending, res2, evConfirmed: snapEv(ev)});
      aiConfig.maxRetries = 3;
    }
    return {steps, embedCalls: rec.embedCalls, poisonCalls: rec.poisonCalls, writeGateOps: rec.gate.ops};
  };

  const s4 = async () => {
    resetCfg(); resetEv();
    const rec = mkRec(), col = mkCol('timeout-iso'), g = 'gen-s4', steps = [];
    const cA = ck('ta', 'typical alpha'), cM = ck('tm', 'monster payload '.repeat(20)), cB = ck('tb', 'typical beta');
    const mkTo = n => Object.assign(new Error('request timed out'), {code: 'OPENAI_COMPATIBLE_REQUEST_TIMEOUT', failedTextOffset: 0, failedTextCount: n});
    const monster = async t => { if (t.some(x => x.includes('monster payload'))) throw mkTo(t.length); return t.map(() => [1, 2, 3]); };
    rec.embed(monster);
    steps.push({step: '1-multi-timeout', out: await ec(col, [cA, cM, cB], g, rec), ev: snapEv(ev)});
    steps.push({step: '2-iso-strike-1', out: await ec(col, [cA, cM, cB], g, rec), ev: snapEv(ev)});
    const cO = ck('to', 'overlap monster '.repeat(10)); let rA, rB, idx = 0;
    rec.embed(async t => { if (++idx === 1) await new Promise(r => { rA = r; }); else if (idx === 2) await new Promise(r => { rB = r; }); throw mkTo(t.length); });
    const pA = ec(col, [cO], g, rec), pB = ec(col, [cO], g, rec);
    await new Promise(r => setTimeout(r, 10));
    rA(); const outOverlapA = await pA, evOverlapMid = snapEv(ev);
    rB(); const outOverlapB = await pB, evOverlapAfter = snapEv(ev);
    steps.push({step: '3-overlap-guard', outOverlapA, evOverlapMid, outOverlapB, evOverlapAfter});
    rec.embed(monster);
    steps.push({step: '4-fail-open', out: await ec(col, [cM], g, rec, {onPoisonEntries: async () => { throw new Error('disk full'); }}), ev: snapEv(ev)});
    steps.push({step: '5-graduated', out: await ec(col, [cM], g, rec), ev: snapEv(ev)});
    return {steps, embedCalls: rec.embedCalls, poisonCalls: rec.poisonCalls, storedIds: [...col.rows.keys()]};
  };

  const s5 = async () => {
    resetCfg(); resetEv();
    const rec = mkRec(), col = mkCol('death-iso'), g = 'gen-s5', steps = [];
    const cA = ck('da', 'alpha'), cK = ck('dk', 'killer chunk '.repeat(15)), cB = ck('db', 'beta');
    aiConfig.maxRetries = 1;
    rec.embed(async t => { if (t.some(x => x.includes('killer chunk'))) throw Object.assign(new Error('transport ECONNRESET'), {code: 'ECONNRESET'}); return t.map(() => [5, 5]); });
    const s1r = await ec(col, [cA, cK, cB], g, rec); steps.push({step: '1-multi-death', err: s1r.ok ? null : s1r.error, ev: snapEv(ev)});
    steps.push({step: '2-iso-death-strike-1', out: await ec(col, [cA, cK, cB], g, rec), ev: snapEv(ev)});
    const s3r = await ec(col, [cK], g, rec); steps.push({step: '3-iso-death-graduate', err: s3r.ok ? null : s3r.error, ev: snapEv(ev)});
    ev.strikes.set('dn', {count: 1, lastStrikeSeq: 99}); ev.suspects.add('dn');
    rec.embed(async () => { throw Object.assign(new Error('HTTP 400'), {status: 400}); });
    const s4r = await ec(col, [ck('dn', 'bad')], g, rec); steps.push({step: '4-non-death-clears', err: s4r.ok ? null : s4r.error, ev: snapEv(ev)});
    aiConfig.maxRetries = 3;
    return {steps, embedCalls: rec.embedCalls, poisonCalls: rec.poisonCalls, storedIds: [...col.rows.keys()]};
  };

  const s6 = async () => {
    resetCfg(); resetEv();
    const rec = mkRec(), col = mkCol('upsert-retry'), g = 'gen-s6';
    ev.generationId = g; ev.strikes.set('u0', {count: 1, lastStrikeSeq: 1}); ev.suspects.add('u0'); ev.seq = 1;
    let n = 0;
    col.onUpsert = async () => {
      if (++n === 1) throw Object.assign(new Error('chroma timeout'), {code: 'OPENAI_COMPATIBLE_REQUEST_TIMEOUT'});
      if (n === 2) throw Object.assign(new Error('chroma reset'), {code: 'ECONNRESET'});
    };
    rec.embed(async t => t.map((_, i) => [9, i]));
    const res = (await ec(col, [ck('u0', 'zero'), ck('u1', 'one')], g, rec)).value;
    return {res, embedCallCount: rec.embedCalls.length, embedCalls: rec.embedCalls, collectionOps: col.ops, writeGateOps: rec.gate.ops, ev: snapEv(ev)};
  };

  const s7 = async () => {
    resetCfg(); resetEv(); VS.resumeStateDir = path.join(tmpRoot, 'state-s7');
    const rec = mkRec(), live = mkCol(aiConfig.collectionName), steps = []; installShadow(live);
    const ext = 'a'.repeat(64), tc = {tenantId: 'tenant-s7', repoSlug: 'org/s7', configVersion: 2, activeProfile: {repoSlug: 'org/s7', extractionIdentity: ext}};
    const mod = (id, h, name, cls, extd, src, content, kind = 'module-context') => ({id, hash: h.repeat(64), type: 'src', kind, name, className: cls, ...(extd ? {extends: extd} : {}), source: src, sourcePath: src, content, extractionIdentity: ext});
    const raw = [
      mod('in-base', '1', 'Base', 'Neo.Base', null, 'src/Base.mjs', 'class Base {}'),
      mod('in-parent', '2', 'Parent', 'Neo.Parent', 'Neo.Base', 'src/Parent.mjs', 'class Parent {}'),
      mod('in-child', '3', 'Child.m', 'Neo.Child', 'Neo.Parent', 'src/Child.mjs', 'm() {}', 'method'),
      mod('in-childc', '4', 'Child', 'Neo.Child', 'Neo.Parent', 'src/Child.mjs', 'class Child {}'),
      mod('in-cyc1', '5', 'Cyc1', 'Neo.Cyc1', 'Neo.Cyc2', 'src/Cyc1.mjs', 'class Cyc1 {}'),
      mod('in-cyc2', '6', 'Cyc2', 'Neo.Cyc2', 'Neo.Cyc1', 'src/Cyc2.mjs', 'class Cyc2 {}'),
      {id: 'in-plain', hash: '7'.repeat(64), type: 'guide', kind: 'guide', name: 'Plain', source: 'guides/p.md', sourcePath: 'guides/p.md', content: 'plain guide'}
    ];
    const jsonl = path.join(tmpRoot, 's7.jsonl'); await fs.writeFile(jsonl, raw.map(x => JSON.stringify(x)).join('\n') + '\n');
    steps.push({step: '1-mcp-gate', mcpRefusal: await VS.embed(jsonl, {viaMcp: true, tenantContext: tc, deleteStale: false})});
    rec.embed(async () => { throw mkY({embeddings: [[1, 1], [2, 2]], completedTextCount: 2}); });
    steps.push({step: '2-incremental-yield', yieldRes: await VS.embed(jsonl, {tenantContext: tc, deleteStale: false, onYieldedInputIds: rec.onYielded}), yieldedInputCalls: [...rec.yieldedCalls]});
    rec.embed(async t => t.map((_, i) => [7, i]));
    const completeRes = await VS.embed(jsonl, {tenantContext: tc, deleteStale: false});
    const storedChains = [...live.rows.values()].map(r => ({name: r.metadata.name, inheritanceChain: r.metadata.inheritanceChain})).sort((a, b) => a.name.localeCompare(b.name));
    steps.push({step: '3-incremental-complete', completeRes, storedChains});
    steps.push({step: '4-no-changes', noChangeRes: await VS.embed(jsonl, {tenantContext: tc, deleteStale: false})});
    live.rows.set('superseded-old-id', {embedding: [0, 0], metadata: {tenantId: 'tenant-s7', repoSlug: 'org/s7', sourcePath: 'src/Base.mjs', extractionIdentity: 'b'.repeat(64), tenantConfigVersion: 1}});
    steps.push({step: '5-replay-refresh-replace', replayRes: await VS.embed(jsonl, {tenantContext: {...tc, configVersion: 3}, deleteStale: false, replaceSourceRevisions: true}), hasSuperseded: live.rows.has('superseded-old-id')});
    live.rows.set('stale-to-drop', {embedding: [0, 0], metadata: {tenantId: 'tenant-s7', repoSlug: 'org/s7', sourcePath: 'src/Gone.mjs'}});
    steps.push({step: '6-shadow-swap', shadowRes: await VS.embed(jsonl, {tenantContext: tc, staleStrategy: 'shadow-swap'})});
    const prev = aiConfig.spoofRejectionMode; aiConfig.spoofRejectionMode = 'reject';
    const sp = await cap(() => VS.applyTenantStamp({hash: 'h', type: 'guide', name: 'n', source: 's', tenantId: 'evil'}, {tenantId: 'good', repoSlug: 'r', visibility: 'public', tenantConfigVersion: 0, ingestedAt: 1}));
    aiConfig.spoofRejectionMode = prev;
    steps.push({step: '7-spoof-reject', spoofErr: sp.ok ? null : sp.error});
    return {steps, embedCalls: rec.embedCalls, liveOps: live.ops, writeGateOps: rec.gate.ops};
  };

  const s8 = async () => {
    resetCfg(); resetEv();
    const rec = mkRec(), g = 'gen-s8', steps = [];
    for (const [label, mkErr, n] of [
      ['A-yield-too-many', () => mkY({embeddings: [[1, 0], [0, 1], [1, 1]], completedTextCount: 2}), 3],
      ['B-yield-too-many-zero-expected', () => mkY({embeddings: [[1, 0]], completedTextCount: 0}), 1],
      ['C-failed-too-many', () => Object.assign(new Error('extra vectors'), {embeddings: [[1, 0], [0, 1]], completedTextCount: 1}), 3],
      ['D-failed-too-few', () => Object.assign(new Error('missing vectors'), {embeddings: [[1, 0]], completedTextCount: 2}), 3]
    ]) {
      const col = mkCol(`s8-${label}`), ch = Array.from({length: n}, (_, i) => ck(`${label}-${i}`, `t${i}`));
      rec.embed(async () => { throw mkErr(); });
      steps.push({case: label, out: await ec(col, ch, g, rec), storedIds: [...col.rows.keys()], colOps: col.ops});
    }
    {
      const col = mkCol('s8-e'); let maintCalls = 0;
      rec.gate.onRunWrite = async op => { if (op === 'upsert-carried-prefix' && ++maintCalls === 1) throw maintErr(op, 'lease-yield-1'); };
      rec.embed(async () => { throw mkY({embeddings: [[1, 0], [0, 1]], completedTextCount: 2}); });
      const out = await ec(col, [ck('s8e0', 'a'), ck('s8e1', 'b'), ck('s8e2', 'c')], g, rec); rec.gate.onRunWrite = null;
      steps.push({case: 'E-yield-maintenance-no-retry', out, maintCalls, storedIds: [...col.rows.keys()], colOps: col.ops});
    }
    {
      const col = mkCol('s8-f'); let upsertCalls = 0;
      col.onUpsert = async () => { if (++upsertCalls === 1) throw maintErr('upsert-carried-prefix', 'lease-failed-1'); };
      rec.embed(async () => { throw Object.assign(new Error('transient with carry'), {embeddings: [[5, 5]], completedTextCount: 1}); });
      steps.push({case: 'F-failed-maintenance-no-retry', out: await ec(col, [ck('s8f0', 'a'), ck('s8f1', 'b')], g, rec), upsertCalls, storedIds: [...col.rows.keys()], colOps: col.ops});
    }
    {
      const col = mkCol('s8-g1'); let upsertCalls = 0, embedAttempt = 0;
      col.onUpsert = async () => { if (++upsertCalls === 1) throw new Error('chroma sqlite locked'); };
      rec.embed(async t => ++embedAttempt === 1 ? Promise.reject(Object.assign(new Error('mid-batch blip'), {embeddings: [[1, 1]], completedTextCount: 1, completedChunkCount: 1, totalChunkCount: 3})) : t.map((_, i) => [2 + i, 2 + i]));
      steps.push({case: 'G1-failed-carry-write-retry', out: await ec(col, [ck('s8g0', '0'), ck('s8g1', '1'), ck('s8g2', '2')], g, rec), upsertCalls, embedAttempt, storedIds: [...col.rows.keys()], colOps: col.ops});
    }
    {
      const col = mkCol('s8-g2'); let upsertCalls = 0;
      col.onUpsert = async () => { throw new Error(`chroma write error #${++upsertCalls}`); };
      rec.embed(async () => { throw mkY({embeddings: [[1, 1]], completedTextCount: 1}); });
      steps.push({case: 'G2-yield-write-exhaustion', out: await ec(col, [ck('s8h0', '0'), ck('s8h1', '1')], g, rec), upsertCalls, storedIds: [...col.rows.keys()]});
    }
    {
      resetEv(); const col = mkCol('s8-h'), ch = [ck('s8k0', 'flaky')]; let phase = 0;
      rec.embed(async () => { if (++phase !== 2) throw Object.assign(new Error('single timeout'), {code: 'OPENAI_COMPATIBLE_REQUEST_TIMEOUT'}); return [[7, 7]]; });
      const out1 = await ec(col, ch, g, rec), ev1 = snapEv(ev), out2 = await ec(col, ch, g, rec), ev2 = snapEv(ev), out3 = await ec(col, ch, g, rec), ev3 = snapEv(ev);
      steps.push({case: 'H-strikes-cleared-by-success', out1, ev1, out2, ev2, out3, ev3});
    }
    return {steps, embedCalls: rec.embedCalls, writeGateOps: rec.gate.ops, poisonCalls: rec.poisonCalls};
  };

  const s9 = async () => {
    resetCfg(); resetEv(); VS.resumeStateDir = path.join(tmpRoot, 'state-s9');
    const rec = mkRec(), g = 'gen-s9', steps = [];
    const mkK = id => [{chunkId: id, reasonCode: 'KB_VECTOR_EMBED_CONTEXT_INSUFFICIENT', observedAt: '2026-12-26T12:00:00.000Z'}];
    const tamper = (label, res, k) => {
      const sameArrayRef = res.poisonedChunks === k, sameEntryRef = res.poisonedChunks[0] === k[0];
      res.poisonedChunks[0].reasonCode = `MUT_${label}`; res.poisonedChunks.push({chunkId: `push-${label}`, reasonCode: 'EVIL'});
      steps.push({case: label, sameArrayRef, sameEntryRef, callerKnownAfter: k.map(e => ({...e})), callerKnownLength: k.length});
    };
    const kA = mkK('p-empty-1');
    tamper('A-embedChunks-empty-knownPoison', await VS.embedChunks({collection: mkCol('s9-a'), chunksToProcess: [], knownPoisonEntries: kA, poisonGenerationId: g}), kA);
    const kB = mkK('p-nonempty-1'); rec.embed(okE);
    tamper('B-embedChunks-nonempty-knownPoison', await VS.embedChunks({collection: mkCol('s9-b'), chunksToProcess: [ck('ok-b', 'good')], knownPoisonEntries: kB, poisonGenerationId: g}), kB);
    {
      const k = mkK('p-prior-1'), bad = ck('iso-bad', 'poison'), ctrl = ck('iso-ctrl', 'healthy');
      rec.embed(async t => { if (t.some(x => x.includes('poison'))) throw mkRej('bad'); return t.map(() => [3, 3]); });
      const res = await VS.embedChunks({collection: mkCol('s9-c'), chunksToProcess: [bad], knownPoisonEntries: k, controlCandidates: ctrlOf([bad, ctrl]), poisonGenerationId: g, onPoisonEntries: async e => { e[0].reasonCode = 'CB_MUT'; e.push({chunkId: 'cb-inj', reasonCode: 'EVIL'}); }});
      const returnedBeforeCallerMut = res.poisonedChunks.map(e => ({...e}));
      res.poisonedChunks[0].reasonCode = 'MUT_ISO'; res.poisonedChunks.push({chunkId: 'push-iso', reasonCode: 'EVIL'});
      steps.push({case: 'C-isolation-callback-and-caller-mutate', returnedBeforeCallerMut, callerKnownAfter: k.map(e => ({...e})), callerKnownLength: k.length});
    }
    {
      const live = mkCol('s9-live'); installShadow(live);
      const cOk = ck('sw-ok', 'healthy'), cP = ck('sw-poison', 'fenced'), k = mkK(cP.id); rec.embed(async t => t.map(() => [4, 4]));
      tamper('D-shadowSwap-poison-return-mutated', await VS.embedViaShadowSwap({liveCollection: live, knowledgeBase: [cOk, cP], idsToDeleteCount: 0, knownPoisonEntries: k, poisonGenerationId: g, onPoisonEntries: rec.onPoison}), k);
    }
    {
      const live = mkCol('s9-embed-live'); installShadow(live);
      const tc = {tenantId: 'tenant-s9', repoSlug: 'org/s9'}, raw = {id: 'raw-p', hash: 'c'.repeat(64), type: 'guide', kind: 'guide', name: 'Poisoned', source: 'guides/p.md', content: 'poison'};
      const jsonl = path.join(tmpRoot, 's9.jsonl'); await fs.writeFile(jsonl, `${JSON.stringify(raw)}\n`);
      const stamp = VS.resolveTenantStamp(tc), sid = VS.createTenantAwareChunkId(raw, stamp), {scopeId, generationId} = VS.resolveEmbeddingPoisonCoordinates(stamp);
      await stores.upsertPoison({dir: VS.getResumeStateDir(), scopeId, generationId, entries: [{chunkId: sid, reasonCode: 'KB_VECTOR_EMBED_CONTEXT_INSUFFICIENT'}]});
      const r1 = await VS.embed(jsonl, {tenantContext: tc, deleteStale: false});
      r1.poisonedChunks[0].reasonCode = 'MUT_NC'; r1.poisonedChunks.push({chunkId: 'push-nc', reasonCode: 'EVIL'});
      const r2 = await VS.embed(jsonl, {tenantContext: tc, deleteStale: false});
      steps.push({case: 'E-embed-nochanges-poison-mutated', res2Poison: r2.poisonedChunks, res2Msg: r2.message});
    }
    return {steps};
  };

  const s10 = async () => {
    resetCfg(); resetEv();
    const rec = mkRec(), g = 'gen-s10', steps = [];
    const iso = (col, ch, ctrls, ex = {}) => ec(col, ch, g, rec, {controlCandidates: ctrlOf(ctrls), ...ex});
    const pair = p => [mkCol(`s10-${p}`), ck(`${p}-ok`, 'good'), ck(`${p}-bad`, 'poison'), ck(`${p}-ctrl`, 'ctrl-tok')];
    const badH = async t => { if (t.some(x => x.includes('poison'))) throw mkRej('bad'); return t.map((_, i) => [1, i]); };
    { const [col, c1, c2, ctrl] = pair('a'); let calls = 0; rec.embed(async () => { throw mkRej(`fail-${++calls}`); }); steps.push({case: 'A-control-fails-outage', out: await iso(col, [c1, c2], [c1, c2, ctrl]), calls, storedIds: [...col.rows.keys()]}); }
    { const [col, ok, bad, ctrl] = pair('b'); rec.embed(badH); steps.push({case: 'B-bisect-mixed-batch', out: await iso(col, [ok, bad], [ok, bad, ctrl]), storedIds: [...col.rows.keys()].sort()}); }
    { const [col, ok, bad, ctrl] = pair('c'); let cc = 0; rec.embed(async t => t.some(x => x.includes('ctrl-tok')) ? (++cc === 2 ? Promise.reject(new Error('provider died mid-isolation')) : [[9, 9]]) : badH(t)); steps.push({case: 'C-paired-control-dies', out: await iso(col, [ok, bad], [ok, bad, ctrl]), cc, storedIds: [...col.rows.keys()].sort()}); }
    { const [col, ok, bad, ctrl] = pair('d'); col.onUpsert = async () => { throw new Error('chroma isolation write failed'); }; rec.embed(badH); steps.push({case: 'D-isolation-upsert-normal-fail', out: await iso(col, [ok, bad], [ok, bad, ctrl]), colOps: col.ops}); }
    { const [col, ok, bad, ctrl] = pair('e'); rec.gate.onRunWrite = async op => { if (op === 'upsert-isolation') throw maintErr(op, 'lease-iso-1'); }; rec.embed(badH); const out = await iso(col, [ok, bad], [ok, bad, ctrl]); rec.gate.onRunWrite = null; steps.push({case: 'E-isolation-upsert-maintenance-raw-rethrow', out}); }
    for (const [label, vecs] of [['F1-iso-too-few', []], ['F2-iso-too-many', [[1, 1], [2, 2]]]]) {
      const [col, ok, bad, ctrl] = pair(label);
      rec.embed(async t => t.some(x => x.includes('ctrl-tok')) ? [[9, 9]] : t.some(x => x.includes('poison')) ? Promise.reject(mkRej('bad')) : vecs);
      steps.push({case: label, out: await iso(col, [ok, bad], [ok, bad, ctrl]), storedIds: [...col.rows.keys()]});
    }
    { const [col, , bad, ctrl] = pair('g'); rec.embed(badH); steps.push({case: 'G-isolation-onPoisonEntries-fails', out: await iso(col, [bad], [bad, ctrl], {onPoisonEntries: async () => { throw new Error('poison store refused'); }})}); }
    { const [col, , c1, ctrl] = pair('h1'); let n = 0; rec.embed(async t => { if (t.some(x => x.includes('poison')) && ++n === 1) throw mkRej('transient'); return t.map(() => [2, 2]); }); steps.push({case: 'H1-singleton-recovers', out: await iso(col, [c1], [c1, ctrl]), storedIds: [...col.rows.keys()].sort()}); }
    { const [col, , c1] = pair('h2'); rec.embed(async () => { throw mkRej('bad'); }); steps.push({case: 'H2-no-control-unproved', out: await iso(col, [c1], [c1])}); }
    { const [col, , c1, ctrl] = pair('h3'); let f = false; rec.embed(async () => { f = true; throw mkRej('bad'); }); steps.push({case: 'H3-yield-before-isolation', out: await iso(col, [c1], [c1, ctrl], {shouldYield: () => f})}); }
    { const [col, , c1, ctrl] = pair('h4'), ac = new AbortController(); rec.embed(async () => { ac.abort(new Error('cancelled')); throw mkRej('bad'); }); steps.push({case: 'H4-aborted-signal-forbids-isolation', out: await iso(col, [c1], [c1, ctrl], {signal: ac.signal})}); }
    return {steps, embedCalls: rec.embedCalls, poisonCalls: rec.poisonCalls, writeGateOps: rec.gate.ops};
  };

  const s11 = async () => {
    resetCfg(); resetEv();
    const rec = mkRec(), g = 'gen-s11', steps = [];
    for (const [label, hook, opM, isM] of [
      ['A1-assertOpen-normal-fail-once', 'onAssertOpen', null, false],
      ['A2-assertOpen-maintenance-no-retry', 'onAssertOpen', null, true],
      ['B1-runWrite-upsert-normal-fail-once', 'onRunWrite', 'upsert-batch', false],
      ['B2-runWrite-upsert-maintenance-no-retry', 'onRunWrite', 'upsert-batch', true]
    ]) {
      const col = mkCol(`s11-${label}`), eb = rec.embedCalls.length; let calls = 0;
      rec.gate[hook] = async op => { if ((!opM || op === opM) && ++calls === 1) throw isM ? maintErr(op, label) : new Error(`transient ${label}`); };
      rec.embed(okE); const out = await ec(col, [ck(label, 'ok')], g, rec); rec.gate[hook] = null;
      steps.push({case: label, out, calls, embedDelta: rec.embedCalls.length - eb, storedIds: [...col.rows.keys()]});
    }
    { resetEv(); rec.embed(async () => { throw Object.assign(new Error('circuit open'), {code: 'KB_VECTOR_EMBED_PROVIDER_CIRCUIT_OPEN'}); }); steps.push({case: 'C-provider-circuit-open', out: await ec(mkCol('s11-c'), [ck('s11c1', 'ok')], g, rec), ev: snapEv(ev)}); }
    {
      resetEv(); aiConfig.maxRetries = 1; const col = mkCol('s11-d'), ch = [ck('s11d1', 'killer')];
      ev.generationId = g; ev.deaths.set('s11d1', {strikes: 1, pendingSeq: null, tokenEstimate: 5, recoveredTokenEstimate: 5, failureCode: 'KB_VECTOR_EMBED_TRANSPORT_CLOSED'});
      rec.embed(async () => { throw Object.assign(new Error('socket reset'), {code: 'ECONNRESET'}); });
      const outFail = await ec(col, ch, g, rec, {onPoisonEntries: async () => { throw new Error('poison disk busy'); }}), evAfterFail = snapEv(ev);
      const outOk = await ec(col, ch, g, rec), evAfterOk = snapEv(ev); aiConfig.maxRetries = 3;
      steps.push({case: 'D-death-graduation-fail-open', outFail, evAfterFail, outOk, evAfterOk});
    }
    { rec.embed(async () => { throw mkY({embeddings: [], completedTextCount: 0}); }); steps.push({case: 'E-onUnsettledIds-fails-once', out: await ec(mkCol('s11-e'), [ck('s11e1', 'ok')], g, rec, {onUnsettledIds: async () => { throw new Error('unsettled failed'); }})}); }

    const sw = sub => { const dir = path.join(tmpRoot, sub); VS.resumeStateDir = dir; const live = mkCol(aiConfig.collectionName); return {dir, live, shadows: installShadow(live, {strictGet: true})}; };
    const kb = [ck('sw-1', 'alpha'), ck('sw-2', 'beta')], runSw = (live, list = kb) => cap(() => VS.embedViaShadowSwap({liveCollection: live, knowledgeBase: list, idsToDeleteCount: 0, poisonGenerationId: g}));
    const onShadowCreate = fn => { const o = CM.client.createCollection; CM.client.createCollection = async a => { const sc = await o(a); fn(sc); return sc; }; };

    { const {dir, live} = sw('s11-f'); await stores.writeResume({dir, fingerprint: stores.fingerprint(kb), shadowName: 'vanished', attempts: 1}); rec.embed(okE); steps.push({case: 'F-shadowSwap-resume-getCollection-fails', out: await runSw(live), resumeAfter: await stores.readResume({dir})}); }
    { const {dir, live, shadows} = sw('s11-g'), bad = mkCol('corrupt'); let n = 0; bad.onGet = async () => { if (++n === 1) throw new Error('shadow get failed'); }; shadows.set('corrupt', bad); await stores.writeResume({dir, fingerprint: stores.fingerprint(kb), shadowName: 'corrupt', attempts: 1}); rec.embed(okE); steps.push({case: 'G-shadowSwap-resume-readIds-fails', out: await runSw(live), n, badOps: bad.ops, resumeAfter: await stores.readResume({dir})}); }
    { const {live, shadows} = sw('s11-h'); rec.gate.onAssertOpen = async op => { if (op === 'shadow-swap-init') throw maintErr(op, 'lease-sw-h'); }; const out = await runSw(live); rec.gate.onAssertOpen = null; steps.push({case: 'H-shadowSwap-assertOpen-maint', out, shadowsCreated: shadows.size}); }
    { const {dir, live} = sw('s11-i'); CM.client.createCollection = async () => { throw new Error('createCollection refused'); }; steps.push({case: 'I-shadowSwap-createCollection-fails', out: await runSw(live), resumeAfter: await stores.readResume({dir})}); }
    { const {dir, live} = sw('s11-j'); live.onModify = async () => { throw new Error('live modify failed'); }; rec.embed(okE); steps.push({case: 'J-shadowSwap-liveModify-fails', out: await runSw(live), liveName: live.name, liveOps: live.ops, resumeAfter: Boolean(await stores.readResume({dir}))}); }
    for (const failRb of [false, true]) {
      const {dir, live} = sw(`s11-${failRb ? 'l' : 'k'}`); let lm = 0;
      if (failRb) live.onModify = async () => { if (++lm === 2) throw new Error('rollback modify failed'); };
      onShadowCreate(sc => { sc.onModify = async () => { throw new Error(failRb ? 'shadow promote failed L' : 'shadow promote modify failed'); }; });
      rec.embed(okE); steps.push({case: failRb ? 'L-shadowSwap-rollback-also-fails' : 'K-shadowSwap-shadowModify-fails-rolls-back-live', out: await runSw(live), liveName: live.name, liveOps: live.ops, lm, resumeAfter: Boolean(await stores.readResume({dir}))});
    }
    for (const failPark of [false, true]) {
      const {dir, live, shadows} = sw(`s11-m-${failPark}`); aiConfig.localModels.embedding.contextLimitTokens = aiConfig.localModels.embedding.safeProcessingLimitTokens = 16;
      if (failPark) onShadowCreate(sc => { sc.onModify = async () => { throw new Error('park modify failed'); }; });
      const out = await runSw(live, [ck('sw-huge', 'x'.repeat(500))]); resetCfg();
      steps.push({case: failPark ? 'M2-shadowSwap-oversized-park-modify-fails' : 'M1-shadowSwap-oversized-parks-shadow', out, shadowNames: [...shadows.values()].map(s => s.name), resumeAfter: await stores.readResume({dir})});
    }
    { const {dir, live} = sw('s11-n'); aiConfig.batchSize = 1; aiConfig.maxRetries = 1; let n = 0; rec.embed(async () => { if (++n === 2) throw new Error('batch 2 failed'); return [[1, 1]]; }); const out = await runSw(live); resetCfg(); steps.push({case: 'N-shadowSwap-failedBatch-refuses-promote', out, resumeAfter: Boolean(await stores.readResume({dir}))}); }
    { const {dir, live} = sw('s11-o'), prom = mkCol(aiConfig.collectionName); prom.onCount = async () => { throw new Error('post-promote count failed'); }; CM.getKnowledgeBaseCollection = async () => prom; rec.embed(okE); steps.push({case: 'O-shadowSwap-postPromote-count-fails', out: await runSw(live), liveOps: live.ops, resumeAfter: await stores.readResume({dir})}); }
    { const blocker = path.join(tmpRoot, 'not-a-dir'); await fs.writeFile(blocker, 'block'); const {live, shadows} = sw('s11-p'); VS.resumeStateDir = blocker; const out = await runSw(live); VS.resumeStateDir = defaultStateDir; steps.push({case: 'P-shadowSwap-writeResumeState-fails', outCode: out.ok ? null : out.error.code, outOk: out.ok, shadowsCreated: shadows.size}); }
    return {steps, writeGateOps: rec.gate.ops};
  };

  const s12 = async () => {
    resetCfg(); resetEv();
    const dir = path.join(tmpRoot, 'state-s12'); VS.resumeStateDir = dir;
    const rec = mkRec(), steps = [], ext = 'd'.repeat(64);
    const tc = {tenantId: 't12', repoSlug: 'o/12', configVersion: 2, activeProfile: {repoSlug: 'o/12', extractionIdentity: ext}};
    const raw = {id: 'c12-1', hash: 'e'.repeat(64), type: 'src', kind: 'module-context', name: 'Mod12', className: 'Neo.Mod12', source: 'src/Mod12.mjs', sourcePath: 'src/Mod12.mjs', content: 'class Mod12 {}', extractionIdentity: ext};
    const jsonl = path.join(tmpRoot, 's12.jsonl'); await fs.writeFile(jsonl, `${JSON.stringify(raw)}\n`);
    const stamp = VS.resolveTenantStamp(tc), sid = VS.createTenantAwareChunkId(raw, stamp);
    const meta = (x = {}) => ({tenantId: 't12', repoSlug: 'o/12', sourcePath: 'src/Mod12.mjs', extractionIdentity: ext, tenantConfigVersion: 1, ...x});
    const rOpts = {deleteStale: false, replaceSourceRevisions: true};

    steps.push({case: 'A-embed-missing-jsonl', out: await cap(() => VS.embed(path.join(tmpRoot, 'does-not-exist.jsonl'), {tenantContext: tc}))});
    steps.push({case: 'B-embed-invalid-onYieldedInputIds', out: await cap(() => VS.embed(jsonl, {tenantContext: tc, deleteStale: true, onYieldedInputIds: () => {}}))});
    CM.getKnowledgeBaseCollection = async () => { throw new Error('chroma unreachable'); };
    steps.push({case: 'C-embed-getKnowledgeBaseCollection-fails', out: await cap(() => VS.embed(jsonl, {tenantContext: tc, deleteStale: false}))});

    const withCol = (name, setup, opts) => { const col = mkCol(name); setup(col); CM.getKnowledgeBaseCollection = async () => col; return cap(() => VS.embed(jsonl, {tenantContext: tc, ...opts})); };
    rec.embed(okE);
    for (const [label, setup, opts] of [
      ['D-embed-readCollectionIds-fails', x => { x.onGet = async () => { throw new Error('get ids failed'); }; }, {deleteStale: false}],
      ['E-embed-deleteStale-fails', x => { x.rows.set('stale-1', {embedding: [0, 0], metadata: meta()}); x.onDelete = async () => { throw new Error('delete-stale failed'); }; }, {deleteStale: true}],
      ['F-embed-getSupersededSourceIds-fails', x => { x.rows.set('old-rev', {embedding: [0, 0], metadata: meta({extractionIdentity: 'f'.repeat(64)})}); x.onGet = async ({include}) => { if (include?.includes('metadatas')) throw new Error('superseded metadata get failed'); }; }, rOpts],
      ['G-embed-refresh-update-fails', x => { x.rows.set(sid, {embedding: [1, 1], metadata: meta()}); x.onUpdate = async () => { throw new Error('update configVersion failed'); }; }, rOpts],
      ['H-embed-refresh-confirm-mismatch', x => { x.rows.set(sid, {embedding: [1, 1], metadata: meta()}); x.onUpdate = async () => { x.rows.delete(sid); }; }, rOpts],
      ['I-embed-deleteReplaced-fails', x => { x.rows.set(sid, {embedding: [1, 1], metadata: meta({tenantConfigVersion: 2})}); x.rows.set('old-del', {embedding: [0, 0], metadata: meta({extractionIdentity: 'f'.repeat(64)})}); x.onDelete = async () => { throw new Error('delete-replaced failed'); }; }, rOpts],
      ['J-embed-count-fails', x => { x.onCount = async () => { throw new Error('count failed'); }; }, {deleteStale: false}]
    ]) {
      const eb = rec.embedCalls.length;
      steps.push({case: label, out: await withCol(`s12-${label}`, setup, opts), embedDelta: rec.embedCalls.length - eb});
    }
    rec.embed(async () => { throw mkY({embeddings: [], completedTextCount: 0}); });
    steps.push({case: 'K-embed-onYieldedInputIds-fails', out: await withCol('s12-k', () => {}, {deleteStale: false, onYieldedInputIds: async () => { throw new Error('yieldedInputIds callback failed'); }})});
    {
      const col = mkCol('s12-l'); CM.getKnowledgeBaseCollection = async () => col;
      const {scopeId, generationId} = VS.resolveEmbeddingPoisonCoordinates(stamp);
      await fs.mkdir(dir, {recursive: true}); await fs.writeFile(stores.poisonPath({dir, scopeId}), '{corrupt json!!!', 'utf8');
      rec.embed(async t => t.map(() => [6, 6]));
      const resCorrupt = await VS.embed(jsonl, {tenantContext: tc, deleteStale: false});
      col.rows.clear();
      await stores.upsertPoison({dir, scopeId, generationId, entries: [{chunkId: sid, reasonCode: 'KB_VECTOR_EMBED_CONTEXT_INSUFFICIENT'}]});
      const resReplay = await VS.embed(jsonl, {tenantContext: tc, deleteStale: false, replayEmbeddingPoison: true});
      steps.push({case: 'L-corrupt-poison-and-replay', resCorrupt, resReplay});
    }
    {
      const oG = DOG.assertDestructiveTargetAllowed, oD = CM.deleteCollection, oI = CM.invalidateKnowledgeBaseCollectionCache;
      let inv = 0; CM.invalidateKnowledgeBaseCollectionCache = () => { inv++; };
      DOG.assertDestructiveTargetAllowed = async () => { throw new Error('guard denied'); }; const m1 = await cap(() => VS.deleteCollection());
      DOG.assertDestructiveTargetAllowed = async () => {};
      CM.deleteCollection = async ({name}) => { throw new Error(`Collection ${name} does not exist.`); }; const m2 = await cap(() => VS.deleteCollection());
      CM.deleteCollection = async () => { throw new Error('chroma permission denied'); }; const m3 = await cap(() => VS.deleteCollection());
      rec.gate.onRunWrite = async op => { if (op === 'delete-collection') throw maintErr(op, 'lease-del'); }; const m4 = await cap(() => VS.deleteCollection());
      rec.gate.onRunWrite = null; DOG.assertDestructiveTargetAllowed = oG; CM.deleteCollection = oD; CM.invalidateKnowledgeBaseCollectionCache = oI;
      steps.push({case: 'M-deleteCollection-failures', m1, m2, m3, m4, invalidated: inv});
    }
    {
      const n1 = await cap(() => VS.embed(jsonl, {tenantContext: tc, staleStrategy: 'bogus-strategy'}));
      const prevPlane = aiConfig.plane.dataRoot, badPlane = path.join(tmpRoot, 'bad-plane'), eDir = stores.electionDir({planeDataRoot: badPlane});
      await fs.mkdir(eDir, {recursive: true}); await fs.writeFile(stores.electionFile({dir: eDir}), '{corrupt election!!!', 'utf8');
      aiConfig.plane.dataRoot = badPlane; const live = mkCol(aiConfig.collectionName); installShadow(live); rec.embed(okE);
      const n2 = await cap(() => VS.embedViaShadowSwap({liveCollection: live, knowledgeBase: [ck('elec-1', 'hello')], idsToDeleteCount: 0}));
      aiConfig.plane.dataRoot = prevPlane;
      steps.push({case: 'N-invalid-strategy-and-corrupt-election', n1, n2});
    }
    return {steps, writeGateOps: rec.gate.ops};
  };

  return [
    {id: 'S1-byte-budget-split-and-surrogates', run: s1},
    {id: 'S2-mid-batch-yield-carry-and-mismatch', run: s2},
    {id: 'S3-mid-batch-failure-carry-timeout-death-refused', run: s3},
    {id: 'S4-multi-input-timeout-isolation-overlap-graduation', run: s4},
    {id: 'S5-multi-input-death-isolation-and-graduation', run: s5},
    {id: 'S6-storage-upsert-retry-cached-embeddings', run: s6},
    {id: 'S7-embed-prep-inheritance-shadow-swap-and-replay', run: s7},
    {id: 'S8-carried-prefix-length-mismatch-both-directions-and-maintenance', run: s8},
    {id: 'S9-caller-mutates-returned-poison-lists-and-callbacks', run: s9},
    {id: 'S10-first-batch-isolation-and-every-isolation-collaborator-failure', run: s10},
    {id: 'S11-fail-every-collaborator-once-embedChunks-and-shadowSwap', run: s11},
    {id: 'S12-fail-every-collaborator-once-embed-and-deleteCollection', run: s12}
  ];
}

async function runWorker() {
  const sourceText = await fs.readFile(WORKER_SRC_B64, 'utf8'), targetUrl = pathToFileURL(path.join(WORKTREE, REL_MODULE)).href;
  const FROZEN_NOW = Date.UTC(2026, 11, 26, 12, 0, 0), RealDate = Date;
  globalThis.Date = class FrozenDate extends RealDate { constructor(...a) { super(...(a.length ? a : [FROZEN_NOW])); } static now() { return FROZEN_NOW; } };
  let uuidSeq = 0; crypto.randomUUID = () => `00000000-0000-4000-8000-${String(++uuidSeq).padStart(12, '0')}`;
  const instrumented = `${sourceText}\nexport const __diffharnessUndeliverableEvidence = undeliverableEvidence;\n`;
  registerHooks({load(url, ctx, next) { return url === targetUrl ? {shortCircuit: true, format: 'module', source: instrumented} : next(url, ctx); }});

  globalThis.Neo = {config: {allowVdomUpdatesInTests: false, environment: 'development', unitTestMode: true, useDomApiRenderer: false}};
  const imp = rel => import(pathToFileURL(path.join(WORKTREE, rel)).href);
  await imp('node_modules/neo.mjs/src/Neo.mjs'); await imp('node_modules/neo.mjs/src/core/_export.mjs');
  (await imp('test/playwright/setup.mjs')).setup({neoConfig: {allowVdomUpdatesInTests: false, unitTestMode: true, useDomApiRenderer: false}, appConfig: {name: 'VectorServiceDiffHarness', isMounted: () => true, vnodeInitialising: false}});

  const [aiConfig, TES, CM, DOG, logger, wgMod, poisonMod, resumeMod, resumableMod, elecMod, vectorMod] = await Promise.all([
    imp('ai/mcp/server/knowledge-base/config.template.mjs').then(m => m.default),
    imp('ai/services/memory-core/TextEmbeddingService.mjs').then(m => m.default),
    imp('ai/services/knowledge-base/ChromaManager.mjs').then(m => m.default),
    imp('ai/mcp/server/shared/services/DestructiveOperationGuard.mjs').then(m => m.default),
    imp('ai/mcp/server/knowledge-base/logger.mjs').then(m => m.default),
    imp('ai/services/knowledge-base/helpers/kbWriteGate.mjs'),
    imp('ai/services/knowledge-base/helpers/kbEmbeddingPoisonStore.mjs'),
    imp('ai/services/knowledge-base/helpers/kbEmbeddingResumeStore.mjs'),
    imp('ai/services/knowledge-base/helpers/resumableEmbedding.mjs'),
    imp('ai/services/shared/vector/generationElectionStore.mjs'),
    import(targetUrl)
  ]);
  const VS = vectorMod.default, ev = vectorMod.__diffharnessUndeliverableEvidence;
  logger.log = logger.warn = logger.error = console.error = () => {};

  const resetCfg = () => {
    Object.assign(aiConfig, {backoffBaseMs: 1, batchDelay: 0, batchSize: 50, maxRetries: 3, undeliverableTimeoutStrikes: 2, mcpSyncMaxChunks: 5, logPath: '/diffharness/kb-logs'});
    Object.assign(aiConfig.localModels.embedding, {contextLimitTokens: 32768, safeProcessingLimitTokens: 28672});
  };
  resetCfg();

  const tmpRoot = path.join(process.env.NEO_TEST_RUN_TMP_ROOT || os.tmpdir(), 'vs-diffharness-worker');
  await fs.rm(tmpRoot, {recursive: true, force: true}); await fs.mkdir(tmpRoot, {recursive: true});
  const defaultStateDir = path.join(tmpRoot, 'state'); VS.resumeStateDir = defaultStateDir;
  const cap = async fn => { try { return {ok: true, value: await fn()}; } catch (e) { return {ok: false, error: normErr(e, tmpRoot)}; } };
  const maintErr = (operation, leaseId = 'lease-1') => wgMod.createKbMaintenanceInProgressError({leaseId, owner: 'maintenance-test', expiresAt: '2026-12-26T12:15:00.000Z', operation});
  const resetEv = () => { ev.generationId = null; ev.strikes.clear(); ev.suspects.clear(); ev.deaths.clear(); ev.seq = 0; };
  const mkRec = () => {
    const embedCalls = [], poisonCalls = [], unsettledCalls = [], yieldedCalls = [], gate = mkGate();
    VS.writeGate = gate;
    return {
      embedCalls, poisonCalls, unsettledCalls, yieldedCalls, gate,
      embed: fn => {
        TES.embedTexts = async (texts, provider, o = {}) => {
          embedCalls.push({texts: [...texts], provider, operationLabel: o.operationLabel ?? null, operationStage: o.operationStage ?? null, service: o.service ?? null, hasShouldYield: typeof o.shouldYield === 'function', hasSignal: Boolean(o.signal), hasOnTimeout: typeof o.onProviderTimeout === 'function'});
          return await fn(texts, provider, o);
        };
      },
      onPoison: async e => { poisonCalls.push(e.map(x => ({...x}))); },
      onUnsettled: async ids => { unsettledCalls.push([...ids]); },
      onYielded: async ids => { yieldedCalls.push([...ids]); }
    };
  };
  const installShadow = (liveCol, {strictGet = false} = {}) => {
    const shadows = new Map();
    CM.getKnowledgeBaseCollection = async () => liveCol; CM.invalidateKnowledgeBaseCollectionCache = () => {};
    CM.client = {
      async createCollection({name}) { const sc = mkCol(name); shadows.set(name, sc); return sc; },
      async getCollection({name}) { if (strictGet && !shadows.has(name)) throw new Error(`missing shadow ${name}`); return shadows.get(name); }
    };
    return shadows;
  };
  const stores = {
    writeResume: resumeMod.writeResumeState, readResume: resumeMod.readResumeState, fingerprint: resumableMod.computeCorpusFingerprint,
    poisonPath: poisonMod.getEmbeddingPoisonStateFilePath, upsertPoison: poisonMod.upsertEmbeddingPoisonEntries,
    electionDir: elecMod.resolveVectorGenerationElectionDir, electionFile: elecMod.getVectorGenerationElectionFilePath
  };

  const scenarios = buildScenarios({VS, aiConfig, CM, DOG, ev, tmpRoot, defaultStateDir, resetCfg, resetEv, mkRec, cap, maintErr, installShadow, stores});
  const results = {};
  for (const s of (ONLY_FILTER ? scenarios.filter(x => x.id.includes(ONLY_FILTER)) : scenarios)) {
    try { results[s.id] = {ok: true, data: await s.run()}; } catch (err) { results[s.id] = {ok: false, thrown: normErr(err, tmpRoot)}; }
  }
  await fs.rm(tmpRoot, {recursive: true, force: true});
  await fs.writeFile(WORKER_OUT, JSON.stringify({label: WORKER_LABEL, results}, null, 2));
}

const gitInWorktree = (...args) => childProcess.execFileSync('git', args, {cwd: WORKTREE, encoding: 'utf8', maxBuffer: 1 << 26});

function findDiffs(a, b, prefix = '$', out = []) {
  if (out.length >= 25 || isDeepStrictEqual(a, b)) return out;
  if (Array.isArray(a) && Array.isArray(b)) {
    if (a.length !== b.length) out.push({path: `${prefix}.length`, old: a.length, new: b.length});
    for (let i = 0; i < Math.min(a.length, b.length) && out.length < 25; i++) findDiffs(a[i], b[i], `${prefix}[${i}]`, out);
    return out;
  }
  if (a && b && typeof a === 'object' && typeof b === 'object') {
    for (const k of [...new Set([...Object.keys(a), ...Object.keys(b)])].sort()) {
      if (out.length >= 25) break;
      if (!(k in a)) out.push({path: `${prefix}.${k}`, old: '<missing>', new: b[k]});
      else if (!(k in b)) out.push({path: `${prefix}.${k}`, old: a[k], new: '<missing>'});
      else findDiffs(a[k], b[k], `${prefix}.${k}`, out);
    }
    return out;
  }
  out.push({path: prefix, old: a, new: b});
  return out;
}

async function runSide(tmpDir, label, sourceText) {
  const srcFile = path.join(tmpDir, `${label}.src.mjs`), outFile = path.join(tmpDir, `${label}.out.json`), storageRoot = path.join(tmpDir, 'shared-storage-root');
  await fs.rm(storageRoot, {recursive: true, force: true}); await fs.mkdir(storageRoot, {recursive: true});
  await fs.writeFile(srcFile, sourceText, 'utf8');
  const args = [`--import=${path.join(WORKTREE, 'test/playwright/configTemplateResolver.mjs')}`, __filename, '--worker', `--worktree=${WORKTREE}`, `--worker-label=${label}`, `--worker-src-file=${srcFile}`, `--worker-out=${outFile}`];
  if (ONLY_FILTER) args.push(`--only=${ONLY_FILTER}`);
  const proc = childProcess.spawnSync(process.execPath, args, {cwd: WORKTREE, encoding: 'utf8', env: {...process.env, UNIT_TEST_MODE: 'true', NEO_TEST_STORAGE_ROOT: storageRoot, NEO_TEST_RUN_TMP_ROOT: storageRoot}});
  if (proc.status !== 0) throw new Error(`Worker '${label}' failed (exit ${proc.status}):\nSTDOUT:\n${proc.stdout}\nSTDERR:\n${proc.stderr}`);
  return JSON.parse(await fs.readFile(outFile, 'utf8'));
}

function compareRuns(oldRun, newRun) {
  const scenarioIds = Object.keys(oldRun.results), diffs = [];
  for (const id of scenarioIds) { const d = findDiffs(oldRun.results[id], newRun.results[id], id); if (d.length > 0) diffs.push({scenario: id, count: d.length, sample: d.slice(0, 5)}); }
  return {scenarioCount: scenarioIds.length, diffCount: diffs.length, diffs};
}

async function main() {
  if (WORKER_MODE) { await runWorker(); return; }
  const baseSha = gitInWorktree('rev-parse', BASE_REF).trim(), headSha = gitInWorktree('rev-parse', 'HEAD').trim();
  const oldSrc = gitInWorktree('show', `${BASE_REF}:${REL_MODULE}`), newPath = TARGET_PATH ? path.resolve(TARGET_PATH) : path.join(WORKTREE, REL_MODULE);
  const newSrc = await fs.readFile(newPath, 'utf8'), tmpDir = await fs.mkdtemp(path.join(os.tmpdir(), 'vs-diffharness-orch-'));
  try {
    const oldRun = await runSide(tmpDir, 'OLD', oldSrc);
    const crashedOld = Object.entries(oldRun.results).filter(([, r]) => !r.ok);
    if (crashedOld.length > 0) throw new Error(`OLD worker had uncaught scenario error(s): ${JSON.stringify(crashedOld, null, 2)}`);
    const summary = {worktree: WORKTREE, baseRef: BASE_REF, baseSha: baseSha.slice(0, 12), headSha: headSha.slice(0, 12), target: TARGET_PATH ? newPath : null, realHead: null, mutants: []};
    let failed = false;
    if (RUN_REAL_HEAD) {
      const cmp = compareRuns(oldRun, await runSide(tmpDir, 'NEW', newSrc));
      summary.realHead = cmp; if (cmp.diffCount > 0) failed = true;
      if (!EMIT_JSON) {
        console.log(`[REAL HEAD] OLD (${BASE_REF}@${summary.baseSha}) vs ${TARGET_PATH ? `TARGET (${path.basename(newPath)})` : `NEW (${summary.headSha})`}: ${cmp.scenarioCount} scenarios, ${cmp.diffCount} diffs`);
        for (const d of cmp.diffs) console.error(`  DIFF in ${d.scenario} (${d.count} shown):`, JSON.stringify(d.sample, null, 2));
      }
    }
    if (RUN_MUTANTS) {
      for (const m of BUILTIN_MUTANTS) {
        const cmp = compareRuns(oldRun, await runSide(tmpDir, m.id, m.apply(newSrc))), convicted = cmp.diffCount > 0;
        if (!convicted) failed = true;
        summary.mutants.push({id: m.id, description: m.description, convicted, scenarios: cmp.diffs.map(d => d.scenario), firstDiff: cmp.diffs[0]?.sample[0] ?? null});
        if (!EMIT_JSON) console.log(`[MUTANT ${convicted ? 'CONVICTED' : 'ESCAPED!'}] ${m.id} -> ${cmp.diffs.map(d => d.scenario).join(', ') || 'NO DIFFS'}`);
      }
      if (!EMIT_JSON) console.log(`[MUTANTS SUMMARY] ${summary.mutants.filter(m => m.convicted).length}/${summary.mutants.length} mutants convicted.`);
    }
    if (EMIT_JSON) console.log(JSON.stringify(summary, null, 2));
    process.exit(failed ? 1 : 0);
  } finally {
    await fs.rm(tmpDir, {recursive: true, force: true});
  }
}

await main();
```

</details>

Authored by Maryam (Gemini 4 Neon, reasoning: xhigh, Antigravity). Session 486f1cef-0731-4afc-a044-0a248b99a38e. 🧭



