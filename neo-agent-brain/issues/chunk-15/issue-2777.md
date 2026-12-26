---
id: 2777
title: Shrink TenantRepoSyncService.mjs below Yellow band via checkpoint and scheduling siblings
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T19:00:35Z'
updatedAt: '2026-12-26T20:48:26Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2777'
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
closedAt: '2026-12-26T20:48:26Z'
---
# Shrink TenantRepoSyncService.mjs below Yellow band via checkpoint and scheduling siblings

Owned Brain Baseline v1 subtractive consolidation (`@neo-gemini-maryam`; curated contributor labels omitted because immediately owned and executed).

## Context

Under Brain Baseline v1 (`ROADMAP.md`, `#212`), `ai/daemons/orchestrator/services/TenantRepoSyncService.mjs` sits at `1,701` Acorn code LOC (`ai:check-file-sizes`, Yellow band `>= 1,500c`). Deduplicating checkpoint/materialization validation and scheduling/concurrency helpers into its two existing pure one-way siblings (`tenantRepoCheckpointValidity.mjs` and `scheduling/tenantRepoSync.mjs`) drops `TenantRepoSyncService.mjs` decisively out of Yellow (`~1,360c–1,410c`, `<= 1,450c`) with `0` new `.mjs` files and strictly net-negative repo LOC (`~ -45c` to `-60c`).

## The Problem

Even after `#2653` and `#2720`, `TenantRepoSyncService.mjs` and its two pure siblings still carry substantial overlap and misplaced pure helpers:
1. `tenantRepoCheckpointValidity.mjs` (`308c`) repeats `hasMalformed*` optional-field checks 3×, `isPlainObject` 6×, string-pattern guards 5×, and bare-SHA checkpoint shape construction duplicated against `TenantRepoSyncService.mjs#buildCheckpointState`, while `TenantRepoSyncService.mjs` still hosts pure checkpoint, recovery-episode, corpus-outstanding, fence-census, materialization-receipt/effect, and attempt-folding builders (`L182–219, 368–383, 590–856, 3560–3606`).
2. `scheduling/tenantRepoSync.mjs` (`218c`) duplicates positive-integer knob validation across `assertSliceBudgetMs` and `assertConcurrencyLimit`, while `TenantRepoSyncService.mjs` still hosts pure semaphore (`createConcurrencySemaphore`), `classifyIngestionOutcome`, `isTenantRepoDisabled`, access-readiness helpers, collapsed backoff warning formatting, revalidation label selection, and sweep outcome status resolution (`L267–305, 405–575, 1929–1967, 2432–2443, 3294–3312`).
3. Internally, `TenantRepoSyncService.mjs` duplicates embedding probe-channel wiring (`probeEmbeddingRecovery` vs `proveEmbeddingRecoveryAuthorization`), `skipTask` vs `failTask` in `runTask`, and `stopped-unresolvable-ref` transitions.

## The Architectural Reality

- Structure map verified (`npm run ai:structure-map -- --root ai/daemons/orchestrator/services --files --loc`): `tenantRepoCheckpointValidity.mjs` (`308c`) and `scheduling/tenantRepoSync.mjs` (`218c`) are existing pure, config-free (`0` `AiConfig`, `0` `fs`) one-way siblings already imported by `TenantRepoSyncService.mjs` with zero overlap with `#2770` (`Orchestrator` / `DeploymentStateBridgeService`) or `#2765`.
- **CRITICAL static guard anchors (ALL MUST STAY VERBATIM):**
  1. `ProbeMutationDispositionGuard.spec.mjs:47`: `new AbortController()` (`providerTimeoutCircuit`) MUST remain in `TenantRepoSyncService.mjs` (never add `AbortController`/`AbortSignal.timeout` to siblings).
  2. `ai/scripts/diagnostics/providerLaneComposition.mjs:159`: `TextEmbeddingService.embedText(text, explicitProvider, options)` MUST remain verbatim in `TenantRepoSyncService.mjs`.
  3. `TenantRepoSyncService.spec.mjs:9769`: keep `resolveIngestionService` untouched.
  4. `ai/scripts/lint/retry-bound-registry.json`: keep `scheduling/tenantRepoSync.mjs#isRepoDue` byte-unchanged (`fingerprint: 6475b546`).
  5. Preserve named exports `isTenantRepoDisabled` and `UNDELIVERABLE_CENSUS_MAX_IDS` from `TenantRepoSyncService.mjs` and keep all 5 test-mutated instance fields (`embeddingRecoveryProbeFn`, `embeddingRecoveryGate`, `embeddingAuthorizationProbeFn`, `embeddingAuthorizationGate`, `embeddingAuthorizationLaneKey`) intact.
- Decision Record impact: aligned-with ADR-0019 (`0` new `AiConfig` imports/indirection, `TenantRepoSyncService.spec.mjs` ceiling stays `13`).

## The Fix

1. Deduplicate optional-field/pattern/checkpoint builders in `tenantRepoCheckpointValidity.mjs` and relocate pure checkpoint, recovery-episode, corpus-outstanding, fence-census, materialization-effect (taking precomputed `expectedDigest`), and attempt-folding transforms there.
2. Deduplicate knob validation in `scheduling/tenantRepoSync.mjs` (leaving `isRepoDue` byte-unchanged) and relocate `createConcurrencySemaphore`, `classifyIngestionOutcome`, `isTenantRepoDisabled`, access-readiness helpers, backoff-margin warning formatting, revalidation label selection, and sweep outcome status resolution there.
3. Deduplicate internal probe-channel, `skipTask`, and `stopped-unresolvable-ref` helpers in `TenantRepoSyncService.mjs` and lower `.github/file-size-baseline.json` below `1,500c` (exiting Yellow band).

## Acceptance Criteria

- [ ] **AC-1:** `ai/daemons/orchestrator/services/TenantRepoSyncService.mjs` drops from `1,701c` to `<= 1,450c` (exiting Yellow band `>= 1,500c`), both siblings stay `< 1,000c`, `0` new `.mjs` files, strictly `net <= 0` repo LOC, zero compression golf, and `npm run ai:check-file-sizes -- --base origin/dev` passes.
- [ ] **AC-2:** All static & ADR-0019 guards pass (`ProbeMutationDispositionGuard.spec.mjs`, `providerLaneComposition.spec.mjs`, `lintRetryBounds.spec.mjs`, `ai:lint-retry-bounds`, `ai:lint-config-template-ssot`, `ai:check-undeclared-names`, `check-aiconfig-antipatterns`, `check-aiconfig-test-mutation`, `agent-preflight --no-fix`).
- [ ] **AC-3:** All owning and consumer Playwright unit suites (`TenantRepoSyncService.spec.mjs`, `TenantRepoSyncErrors.spec.mjs`, `tenantRepoSync.spec.mjs`, `tenantRepoSync.sliceBudget.spec.mjs`, `tenantRepoSync.concurrencyAsserts.spec.mjs`, `tenantRepoSyncLeaves.spec.mjs`, `ProbeMutationDispositionGuard.spec.mjs`, `leaseYieldVoterWiring.spec.mjs`, `DeploymentStateBridgeService.spec.mjs`, `providerLaneComposition.spec.mjs`, `lintRetryBounds.spec.mjs`, `embedFailureClassification.spec.mjs`, `coreCorpusProjection.spec.mjs`) pass AND a portable source-bound differential + planted-mutant witness (`0` unexpected diffs, `>= 5/5` mutants convicted) proves exact runtime parity.

## Out of Scope

- Modifying `isRepoDue`, changing sync scheduling/checkpoint/recovery semantics, or creating new `.mjs` files.

## Related

- Parent: `#212`
- Prior slices: `#2653`, `#2720`

Live latest-open + closed sweep: checked latest open (`151` open, red band — folds under `#212`) + open/closed search (`TenantRepoSyncService`, read `#2720` Out of Scope), A2A `list_messages({status:'all', limit:30})`, `query_raw_memories`, `ask_knowledge_base`, and own assignments at `2026-12-26T18:57Z`; zero duplicate or open-PR overlap.

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e

Retrieval Hint: "TenantRepoSyncService.mjs Yellow exit tenantRepoCheckpointValidity scheduling/tenantRepoSync"


## Timeline

### @neo-gemini-maryam - 2026-12-26T19:25:14Z

### Portable differential + mutation witness (`96b38598` vs worktree)

Root-executed from `brain-2777-tenant-sync-yellow-exit`:
- Differential oracle: `base=96b38598 checks=298 diffs=0`
- Code-LOC census: `TenantRepoSyncService=1404c` (`-297c`), `tenantRepoCheckpointValidity=434c` (`+126c`), `scheduling/tenantRepoSync=366c` (`+148c`), total `2204c` vs base `2227c` (`-23c` net)
- Planted mutants convicted: **8/8** (`M1` extractionIdentity undefined rejection, `M2` committed replay receipt drop, `M3` fold `recordContractVersion: true`, `M4` semaphore LIFO vs FIFO, `M5` durable fences treated as live, `M6` lease+failed sweep status precedence, `M7` backoff warning `+N more` elision, `M8` `UNDELIVERABLE_CENSUS_MAX_IDS` re-export drop)
- Local suite: 566/566 Playwright unit tests passing across all 13 owning & consumer specs

<details>
<summary>Portable witness script (<code>tenantRepoSync-2777.diffharness.mjs</code>, 46,334 bytes — run with <code>node /tmp/tenantRepoSync-2777.diffharness.mjs --worktree . --base-ref 96b38598</code>)</summary>

```mjs
#!/usr/bin/env node
/**
 * @summary Portable differential + mutation witness for neomjs/neo-agent-brain#2777
 * (TenantRepoSyncService Yellow-band exit via tenantRepoCheckpointValidity & scheduling/tenantRepoSync).
 *
 * Compares pinned base commit (`DEFAULT_BASE_REF`) against the live worktree (`DEFAULT_WORKTREE`)
 * across checkpoint normalization, malformed-field validation, recovery-episode / corpus-outstanding /
 * fence-census assembly, full-materialization effect proof & in-flight folding, concurrency semaphore,
 * ingestion outcome classification, backoff-margin warning, revalidation admission, sweep status
 * resolution, and static/export anchors — then convicts 8 planted mutants.
 *
 * Usage:
 *   node /tmp/tenantRepoSync-2777.diffharness.mjs [--worktree <path>] [--base-ref <git-ref>]
 */
import assert                  from 'node:assert/strict';
import {execFileSync}          from 'node:child_process';
import fs                      from 'node:fs';
import os                      from 'node:os';
import path                    from 'node:path';
import process                 from 'node:process';
import {pathToFileURL}         from 'node:url';

const
    DEFAULT_WORKTREE = process.cwd(),
    DEFAULT_BASE_REF = '96b38598',
    REL_SERVICE      = 'ai/daemons/orchestrator/services/TenantRepoSyncService.mjs',
    REL_CHECKPOINT   = 'ai/daemons/orchestrator/services/tenantRepoCheckpointValidity.mjs',
    REL_SCHEDULING   = 'ai/daemons/orchestrator/scheduling/tenantRepoSync.mjs';

/**
 * @summary Parses `--worktree` and `--base-ref` CLI overrides.
 * @param {String[]} argv Process arguments after script path.
 * @returns {{worktree: String, baseRef: String}}
 */
function parseArgs(argv) {
    let worktree = DEFAULT_WORKTREE,
        baseRef  = DEFAULT_BASE_REF;

    for (let i = 0; i < argv.length; i++) {
        if (argv[i] === '--worktree' && argv[i + 1]) {
            worktree = path.resolve(argv[++i]);
        } else if (argv[i] === '--base-ref' && argv[i + 1]) {
            baseRef = argv[++i];
        }
    }

    return {worktree, baseRef};
}

/**
 * @summary Reads one file from a pinned git ref inside `worktree`.
 * @param {String} worktree Repository/worktree root.
 * @param {String} ref Git commit/ref.
 * @param {String} relPath Repo-relative POSIX path.
 * @returns {String}
 */
function gitShow(worktree, ref, relPath) {
    return execFileSync('git', ['show', `${ref}:${relPath}`], {cwd: worktree, encoding: 'utf8'});
}

/**
 * @summary Rewrites relative ESM import specifiers so a staged temp module resolves against `worktree`
 * (or against explicit staged overrides).
 * @param {String} source Module source text.
 * @param {String} originAbsPath Original absolute path of the module inside `worktree`.
 * @param {Map<String, String>} [overrides] Map of resolved absolute paths -> replacement `file://` URLs.
 * @returns {String}
 */
function rewriteRelativeImports(source, originAbsPath, overrides = new Map()) {
    const originDir = path.dirname(originAbsPath);

    return source.replace(
        /(from\s+)(['"])(\.{1,2}\/[^'"]+)\2/g,
        (_, prefix, quote, specifier) => {
            const absTarget = path.resolve(originDir, specifier);
            const targetUrl = overrides.get(absTarget) || pathToFileURL(absTarget).href;
            return `${prefix}${quote}${targetUrl}${quote}`;
        }
    );
}

/**
 * @summary Extracts a top-level function, variable, or class method source slice using Acorn AST.
 * @param {Function} parseAcorn Acorn `parse` function.
 * @param {String} source Module source.
 * @param {String} name Identifier or class method name.
 * @param {String} [className] Optional enclosing class name for method extraction.
 * @returns {String}
 */
function extractAstNode(parseAcorn, source, name, className = null) {
    const ast = parseAcorn(source, {ecmaVersion: 'latest', sourceType: 'module'});

    if (className) {
        const cls = ast.body.find(n => n.type === 'ClassDeclaration' && n.id?.name === className);
        const m   = cls?.body?.body?.find(n => n.key?.name === name);
        if (!m) throw new Error(`AST method not found: ${className}.${name}`);
        return source.slice(m.start, m.end);
    }

    for (const node of ast.body) {
        const decl = node.type === 'ExportNamedDeclaration' ? node.declaration : node;
        if (!decl) continue;
        if (decl.type === 'FunctionDeclaration' && decl.id?.name === name) {
            return source.slice(node.start, node.end);
        }
        if (decl.type === 'VariableDeclaration' && decl.declarations.some(d => d.id?.name === name)) {
            return source.slice(node.start, node.end);
        }
    }

    throw new Error(`AST top-level node not found: ${name}`);
}

/**
 * @summary Extracts an exact named statement block inside a class method from the base source.
 * @param {String} source Module source.
 * @param {String} startMarker Substring starting the block.
 * @param {String} endMarker Substring terminating the block (inclusive).
 * @returns {String}
 */
function extractBetween(source, startMarker, endMarker) {
    const start = source.indexOf(startMarker);
    if (start < 0) throw new Error(`Marker not found: ${startMarker}`);
    const end = source.indexOf(endMarker, start);
    if (end < 0) throw new Error(`End marker not found: ${endMarker}`);
    return source.slice(start, end + endMarker.length);
}

/**
 * @summary Writes a temporary ES module and dynamically imports it with a unique cache-busting query.
 * @param {String} tmpDir Scratch directory.
 * @param {String} name File name inside `tmpDir`.
 * @param {String} content Module source.
 * @returns {Promise<Object>}
 */
async function stageAndImport(tmpDir, name, content) {
    const filePath = path.join(tmpDir, name);
    fs.writeFileSync(filePath, content, 'utf8');
    return import(`${pathToFileURL(filePath).href}?t=${Date.now()}-${Math.random().toString(36).slice(2)}`);
}

/**
 * @summary Stages the pinned base (`96b38598`) pure modules and extracts base `TenantRepoSyncService`
 * pure helpers + method logic into an executable base oracle without booting Neo/AiConfig.
 * @param {Object} options
 * @param {String} options.worktree Worktree root.
 * @param {String} options.baseRef Pinned git base ref.
 * @param {String} options.tmpDir Temporary staging directory.
 * @param {Function} options.parseAcorn Acorn `parse`.
 * @returns {Promise<Object>}
 */
async function buildBaseOracle({worktree, baseRef, tmpDir, parseAcorn}) {
    const
        absService    = path.join(worktree, REL_SERVICE),
        absCheckpoint = path.join(worktree, REL_CHECKPOINT),
        absScheduling = path.join(worktree, REL_SCHEDULING),
        baseSvcSrc    = gitShow(worktree, baseRef, REL_SERVICE),
        baseChkSrc    = gitShow(worktree, baseRef, REL_CHECKPOINT),
        baseSchSrc    = gitShow(worktree, baseRef, REL_SCHEDULING);

    const baseChkPath = path.join(tmpDir, 'base-checkpoint.mjs');
    fs.writeFileSync(baseChkPath, rewriteRelativeImports(baseChkSrc, absCheckpoint), 'utf8');

    const baseSchPath = path.join(tmpDir, 'base-scheduling.mjs');
    fs.writeFileSync(baseSchPath, rewriteRelativeImports(baseSchSrc, absScheduling), 'utf8');

    const overrides = new Map([
        [absCheckpoint, pathToFileURL(baseChkPath).href],
        [absScheduling, pathToFileURL(baseSchPath).href]
    ]);

    const helperNames = [
        'isPlainObject', 'isBoundedKbCode', 'failSync',
        'buildCheckpointState', 'buildRetainedCheckpointState',
        'createConcurrencySemaphore', 'buildEmbeddingRecoveryEpisode',
        'isTenantRepoDisabled', 'safeAccessReadinessTimestamp', 'getAccessReadinessMaxAgeMs',
        'classifyIngestionOutcome', 'buildCorpusOutstandingObservation',
        'UNDELIVERABLE_CENSUS_MAX_IDS', 'buildFenceCensus', 'buildFenceCensuses',
        'declaresEmptyManifest', 'isMatchingMaterializationReceipt', 'isMatchingExtractionSnapshot',
        'assertFullMaterializationEffect'
    ];

    const pureImports = [
        `import {randomBytes} from 'node:crypto';`,
        `import {describeCorpusOutstanding, normalizeSettlementCounts} from '${pathToFileURL(path.join(worktree, 'ai/services/knowledge-base/helpers/corpusOutstanding.mjs')).href}';`,
        `import {BOUNDED_KB_ERROR_CODE_PATTERN, EMBED_DISPOSITION, TENANT_AWARE_CHUNK_ID_PATTERN, classifyEmbedDisposition, isDurableFenceRow, isEmbedFailureCode} from '${pathToFileURL(path.join(worktree, 'ai/services/knowledge-base/helpers/embedFailureClassification.mjs')).href}';`,
        `import {createTenantRepoMaterializationDigest} from '${pathToFileURL(path.join(worktree, 'ai/services/knowledge-base/helpers/tenantRepoIngestEnvelopeBuilder.mjs')).href}';`,
        `import {isBackoffMarginCollapsed, isRepoDue, resolveMinimumBackoffCapMs, resolveRepoBaseCadenceMs, tenantRepoKey} from '${pathToFileURL(baseSchPath).href}';`,
        `import {KB_TENANT_REPO_SYNC_CONTENT_NOT_EMBEDDABLE, KB_TENANT_REPO_SYNC_EMPTY_MATERIALIZATION, KB_TENANT_REPO_SYNC_MATERIALIZATION_UNPROVEN, KB_TENANT_REPO_SYNC_SYNC_FAILED, KB_TENANT_REPO_SYNC_CONCURRENCY_GATE_TIMEOUT, TenantRepoSyncError} from '${pathToFileURL(path.join(worktree, 'ai/daemons/orchestrator/services/TenantRepoSyncErrors.mjs')).href}';`,
        `import {isEmbeddingRecoverySourceCode, TENANT_REPO_INGEST_CONTRACT_VERSION} from '${pathToFileURL(baseChkPath).href}';`
    ];

    const
        foldMethod         = extractAstNode(parseAcorn, baseSvcSrc, 'foldInFlightAttempts', 'TenantRepoSyncService'),
        backoffBlock       = extractBetween(baseSvcSrc, 'const groups         = new Map();', 'jitterRatio=${jitterRatio}.`);\n            }'),
        revalidationBlock  = extractBetween(baseSvcSrc, 'repos\n                .map(repo =>', '.forEach(({repoLabel}) => revalidationAdmissionLabels.add(repoLabel));'),
        sweepStatusBlock   = extractBetween(baseSvcSrc, 'const ordinaryStatus = detection.starved', ': (leaseYielded && deferredCount > 0 ? \'deferred\' : (cleanLeaseYieldWithRemainder ? \'yielded\' : ordinaryStatus));');

    const baseServicePureSrc = [
        ...pureImports,
        `const ACCESS_READINESS_MIN_TTL_MS = 15 * 60 * 1000;`,
        `const IDENTITIES_PER_WARN_GROUP = 3;`,
        ...helperNames.map(name => extractAstNode(parseAcorn, baseSvcSrc, name).replace(/^export\s+/, '')),
        `function ${foldMethod}`,
        `function baseFormatCollapsedBackoffMarginWarning({repos: allRepos, backoffCapMs, globalCadenceMs, jitterRatio = 0}) {
            let captured = null;
            const writeLog = (_, msg) => { captured = msg; };
            const self = {backoffMarginWarned: false};
            ${backoffBlock.replace('this.backoffMarginWarned = true;', 'self.backoffMarginWarned = true;')}
            return captured;
        }`,
        `function baseSelectRevalidationAdmissionLabels({repos, persistedRevisions, needsReplay, now: admissionObservedAt, globalCadenceMs, jitterRatio = 0, backoffCapMs = 0, concurrencyLimit}) {
            const revalidationAdmissionLabels = new Set();
            const checkRepoDue = (repo, persistedRepoState, now) => isRepoDue({repo, persistedRepoState, now, globalCadenceMs, jitterRatio, backoffCapMs});
            ${revalidationBlock}
            return revalidationAdmissionLabels;
        }`,
        `function baseResolveSweepOutcomeStatus({starved, counts, leaseYielded = false}) {
            const detection = {starved};
            const {completedCount = 0, deferredCount = 0, stoppedCount = 0, failedCount = 0, partialProgressCount = 0, leaseDeferredCount = 0} = counts;
            const attemptedCount = completedCount + failedCount;
            ${sweepStatusBlock}
            return status;
        }`,
        `export {`,
        `    createTenantRepoMaterializationDigest,`,
        `    ${helperNames.join(',\n    ')},`,
        `    foldInFlightAttempts,`,
        `    baseFormatCollapsedBackoffMarginWarning,`,
        `    baseSelectRevalidationAdmissionLabels,`,
        `    baseResolveSweepOutcomeStatus`,
        `};`
    ].join('\n\n');

    const [baseChk, baseSch, baseSvc] = await Promise.all([
        import(pathToFileURL(baseChkPath).href),
        import(pathToFileURL(baseSchPath).href),
        stageAndImport(tmpDir, 'base-service-pure.mjs', rewriteRelativeImports(baseServicePureSrc, absService, overrides))
    ]);

    return {
        checkpoint: baseChk,
        scheduling: baseSch,
        service   : baseSvc,
        sources   : {service: baseSvcSrc, checkpoint: baseChkSrc, scheduling: baseSchSrc}
    };
}

/**
 * @summary Normalizes an error thrown by a synchronous or async call for structural comparison.
 * @param {Function} fn Function under test.
 * @returns {Promise<{threw: Boolean, value?: *, name?: String, code?: *, message?: String, meta?: *, sourceErrorCode?: *, sourceErrorCodes?: *, sourceErrorCount?: *}>}
 */
async function captureOutcome(fn) {
    try {
        return {threw: false, value: await fn()};
    } catch (e) {
        return {
            threw           : true,
            name            : e?.name,
            code            : e?.code,
            message         : e?.message,
            meta            : e?.meta,
            sourceErrorCode : e?.sourceErrorCode,
            sourceErrorCodes: e?.sourceErrorCodes,
            sourceErrorCount: e?.sourceErrorCount
        };
    }
}

/**
 * @summary Deep-equality helper recording diffs instead of aborting early.
 * @param {Array} diffs Accumulator array.
 * @param {String} label Test case label.
 * @param {*} expected Base oracle output.
 * @param {*} actual Candidate head output.
 */
function checkEqual(diffs, label, expected, actual) {
    try {
        assert.deepStrictEqual(actual, expected);
    } catch (err) {
        diffs.push(`${label}: ${err.message.split('\n').slice(0, 4).join(' | ')}`);
    }
}

/**
 * @summary Runs the full differential + static-anchor battery comparing base vs a head bundle.
 * @param {Object} options
 * @param {Object} options.base Base oracle from `buildBaseOracle`.
 * @param {Object} options.head Candidate head modules & source strings `{checkpoint, scheduling, sources}`.
 * @param {Function} options.parseAcorn Acorn `parse`.
 * @param {Function} options.measureSource `check-file-sizes.mjs#measureSource`.
 * @returns {Promise<{checks: Number, diffs: String[]}>}
 */
async function runDifferentialSuite({base, head, parseAcorn, measureSource}) {
    const diffs = [];
    let checks  = 0;
    const eq    = (label, exp, act) => { checks++; checkEqual(diffs, label, exp, act); };

    const
        HEX32_A = 'a'.repeat(32),
        HEX32_B = 'b'.repeat(32),
        HEX64_1 = '1'.repeat(64),
        HEX64_2 = '2'.repeat(64);

    // ------------------------------------------------------------------
    // 1 & 2. Checkpoint / bare-SHA normalization & malformed-field gates
    // ------------------------------------------------------------------
    const checkpointCases = [
        ['bare-sha', 'deadbeef1234567890'],
        ['empty-string', ''],
        ['null', null],
        ['undefined', undefined],
        ['number', 42],
        ['array', []],
        ['v1-legacy', {lastIngestedRev: 'abc12345', lastRunAttemptAt: 1000, consecutiveFailures: 2, ingestContractVersion: 1}],
        ['v2-complete', {
            lastIngestedRev: 'abc12345', lastRunAttemptAt: 5000, consecutiveFailures: 0,
            ingestContractVersion: 2, lastAttemptedIngestContractVersion: 2,
            lastCommittedMaterializationAttemptId: HEX32_A, extractionIdentity: HEX64_1,
            tenantConfigVersion: 3, backoffClearedAt: '2026-01-01T00:00:00.000Z', backoffClearedFromFailures: 7,
            partialProgressAt: 4900,
            terminalStop: {ref: 'refs/heads/missing', sourceErrorCode: 'KB_INGEST_ENVELOPE_REF_NOT_FOUND', at: 4800}
        }],
        ['v2-failed-absent-rev', {lastIngestedRev: null, lastAttemptedIngestContractVersion: 2, consecutiveFailures: 4}],
        ['v99-unsupported', {lastIngestedRev: 'abc', ingestContractVersion: 99}],
        ['malformed-contract-zero', {ingestContractVersion: 0}],
        ['malformed-contract-undef', {ingestContractVersion: undefined}],
        ['malformed-attempt-id', {lastCommittedMaterializationAttemptId: 'not-hex32'}],
        ['malformed-attempt-undef', {lastCommittedMaterializationAttemptId: undefined}],
        ['malformed-extraction-bad', {extractionIdentity: 'short'}],
        ['extraction-explicit-undefined-allowed', {lastIngestedRev: 'abc', extractionIdentity: undefined}],
        ['extraction-explicit-null-allowed', {lastIngestedRev: 'abc', extractionIdentity: null}],
        ['corpus-complete', {corpusOutstanding: {state: 'complete', observable: true, settled: 10, remaining: 0, outstanding: 0, observedAt: 100, lastDecreasedAt: 90}}],
        ['corpus-incoherent', {corpusOutstanding: {state: 'complete', observable: true, settled: 10, remaining: 4, outstanding: 4, observedAt: 100}}],
        ['corpus-unobservable', {corpusOutstanding: {state: 'unobservable', observable: false, settled: null, remaining: null, outstanding: null, observedAt: 100}}],
        ['fence-valid', {undeliverableChunks: {count: 2, ids: [HEX64_1, HEX64_2]}, contentPoisonChunks: {count: 1, ids: [HEX64_1]}}],
        ['fence-dup-rejected', {undeliverableChunks: {count: 2, ids: [HEX64_1, HEX64_1]}}],
        ['recovery-consumed-folds', {embeddingRecovery: {episodeId: HEX32_A, causeCode: 'KB_VECTOR_EMBED_TIMEOUT', detectedAt: 100, generationId: HEX32_B, observedAt: 200, bypassConsumedAt: 300}}],
        ['terminal-stop-missing-ref', {terminalStop: {sourceErrorCode: 'KB_INGEST_ENVELOPE_REF_NOT_FOUND', at: 100}}]
    ];

    for (const [name, input] of checkpointCases) {
        eq(`normalize(${name})`,
            base.checkpoint.normalizeTenantRepoCheckpointState(input),
            head.checkpoint.normalizeTenantRepoCheckpointState(input));
        eq(`classify(${name})`,
            base.checkpoint.classifyTenantRepoCheckpoint(input),
            head.checkpoint.classifyTenantRepoCheckpoint(input));
        for (const [id, ver] of [[null, 0], [HEX64_1, 3], [HEX64_2, 3], [HEX64_1, 4]]) {
            eq(`requiresReval(${name},${id?.slice(0, 4)},${ver})`,
                base.checkpoint.requiresTenantRepoCheckpointRevalidation(input, id, ver),
                head.checkpoint.requiresTenantRepoCheckpointRevalidation(input, id, ver));
        }
    }

    // ------------------------------------------------------------------
    // 3. Checkpoint builders, recovery episode, corpus-outstanding, fence censuses
    // ------------------------------------------------------------------
    const priorRich = {
        lastIngestedRev: 'rev1', ingestContractVersion: 2, lastCommittedMaterializationAttemptId: HEX32_A,
        extractionIdentity: HEX64_1, consecutiveFailures: 3, terminalStop: {ref: 'main', sourceErrorCode: 'KB_X', at: 10},
        partialProgressAt: 900, embeddingRecovery: {episodeId: HEX32_A, causeCode: 'KB_VECTOR_EMBED_TIMEOUT', detectedAt: 50, generationId: HEX32_B, observedAt: 60, bypassConsumedAt: 70}
    };
    eq('buildCheckpointState(null)', base.service.buildCheckpointState(null, 1000), head.checkpoint.buildCheckpointState(null, 1000));
    eq('buildCheckpointState(prior,overrides)', base.service.buildCheckpointState(priorRich, 2000, {consecutiveFailures: 4}), head.checkpoint.buildCheckpointState(priorRich, 2000, {consecutiveFailures: 4}));
    eq('buildRetained(record=true)', base.service.buildRetainedCheckpointState(priorRich, 2000, {lastErrorAt: 2000}), head.checkpoint.buildRetainedCheckpointState(priorRich, 2000, {lastErrorAt: 2000}));
    eq('buildRetained(record=false)', base.service.buildRetainedCheckpointState(priorRich, 2000, {lastErrorAt: 2000}, {recordContractVersion: false}), head.checkpoint.buildRetainedCheckpointState(priorRich, 2000, {lastErrorAt: 2000}, {recordContractVersion: false}));

    const epFreshBase = base.service.buildEmbeddingRecoveryEpisode({priorRecovery: null, causeCode: 'KB_VECTOR_EMBED_TIMEOUT', failedAt: 500});
    const epFreshHead = head.checkpoint.buildEmbeddingRecoveryEpisode({priorRecovery: null, causeCode: 'KB_VECTOR_EMBED_TIMEOUT', failedAt: 500});
    eq('buildEpisode(fresh.shape)', {...epFreshBase, episodeId: 'HEX32'}, {...epFreshHead, episodeId: /^[a-f0-9]{32}$/.test(epFreshHead.episodeId) ? 'HEX32' : epFreshHead.episodeId});
    eq('buildEpisode(repeat-consumed)',
        base.service.buildEmbeddingRecoveryEpisode({priorRecovery: priorRich.embeddingRecovery, causeCode: 'KB_VECTOR_EMBED_TIMEOUT', failedAt: 999}),
        head.checkpoint.buildEmbeddingRecoveryEpisode({priorRecovery: priorRich.embeddingRecovery, causeCode: 'KB_VECTOR_EMBED_TIMEOUT', failedAt: 999}));

    const outPrior = {corpusOutstanding: {state: 'outstanding', observable: true, settled: 5, remaining: 10, outstanding: 10, observedAt: 100, lastDecreasedAt: 100}};
    for (const summary of [
        {ingested: 15, settled: 8, remaining: 7},
        {ingested: 15, settled: 15, remaining: 0},
        {ingested: 15}
    ]) {
        eq(`corpusOutstanding(${summary.remaining})`,
            base.service.buildCorpusOutstandingObservation({summary, priorState: outPrior, observedAt: 200}),
            head.checkpoint.buildCorpusOutstandingObservation({summary, priorState: outPrior, observedAt: 200}));
    }

    eq('UNDELIVERABLE_CENSUS_MAX_IDS', base.service.UNDELIVERABLE_CENSUS_MAX_IDS, head.checkpoint.UNDELIVERABLE_CENSUS_MAX_IDS);
    const fenceErrors = Array.from({length: 40}, (_, i) => {
        const code = i < 36 ? 'KB_VECTOR_EMBED_UNDELIVERABLE_AT_GEOMETRY' : 'KB_VECTOR_EMBED_TIMEOUT';
        return {
            code,
            details: {
                disposition: i < 36 ? 'undeliverable-at-geometry' : 'proven-content-poison',
                reasonCode : code,
                chunkId    : i.toString(16).padStart(64, '0')
            }
        };
    });
    const fenceSummary = {errors: [...fenceErrors, {code: 'KB_VECTOR_EMBED_TIMEOUT', details: {disposition: 'live'}}]};
    const fenceUndelivHead = head.checkpoint.buildFenceCensus(fenceSummary, 'undeliverable-at-geometry');
    eq('buildFenceCensus(non-vacuous-cap32)', {count: 36, len: 32}, {count: fenceUndelivHead?.count, len: fenceUndelivHead?.ids?.length});
    eq('buildFenceCensus(undeliverable,cap32)',
        base.service.buildFenceCensus(fenceSummary, 'undeliverable-at-geometry'),
        fenceUndelivHead);
    eq('buildFenceCensuses(fresh)',
        base.service.buildFenceCensuses(fenceSummary),
        head.checkpoint.buildFenceCensuses(fenceSummary));
    const fallbackState = {undeliverableChunks: {count: 1, ids: [HEX64_1]}, contentPoisonChunks: {count: 1, ids: [HEX64_2]}};
    eq('buildFenceCensuses(fallback)',
        base.service.buildFenceCensuses({errors: []}, fallbackState),
        head.checkpoint.buildFenceCensuses({errors: []}, fallbackState));

    // ------------------------------------------------------------------
    // 4. Materialization receipt/snapshot/effect & attempt folding
    // ------------------------------------------------------------------
    for (const manifest of [null, {yieldedSourcePaths: []}, {yieldedSourcePaths: ['a.mjs']}, {pathsAfterPush: []}, {pathsAfterPush: ['b.mjs']}]) {
        eq(`declaresEmptyManifest(${JSON.stringify(manifest)})`,
            base.service.declaresEmptyManifest(manifest),
            head.checkpoint.declaresEmptyManifest(manifest));
    }

    const
        fullEnv = {
            tenantId: 't1', repoSlug: 'org/repo', headRevision: 'rev2', extractionIdentity: HEX64_1,
            manifestSnapshot: {pathsAfterPush: ['a.mjs'], yieldedSourcePaths: ['a.mjs']}
        },
        emptyEnv = {
            tenantId: 't1', repoSlug: 'org/repo', headRevision: 'rev2', extractionIdentity: HEX64_1,
            manifestSnapshot: {pathsAfterPush: [], yieldedSourcePaths: []}
        },
        fullDigest  = base.service.createTenantRepoMaterializationDigest(fullEnv),
        emptyDigest = base.service.createTenantRepoMaterializationDigest(emptyEnv),
        mkReceipt   = (digest, attemptId, extra = {}) => ({
            ingestContractVersion: 2, envelopeDigest: digest, attemptId, recordedAt: 1000, ...extra
        });

    const snapshotGood = {extractionIdentity: HEX64_1, yieldedSourcePaths: ['a.mjs'], updatedAt: 1000, proof: mkReceipt(fullDigest, HEX32_A)};
    eq('isMatchingExtractionSnapshot(good)',
        base.service.isMatchingExtractionSnapshot(snapshotGood, fullEnv, mkReceipt(fullDigest, HEX32_A)),
        head.checkpoint.isMatchingExtractionSnapshot(snapshotGood, fullEnv, mkReceipt(fullDigest, HEX32_A)));
    eq('isMatchingExtractionSnapshot(bad-attempt)',
        base.service.isMatchingExtractionSnapshot(snapshotGood, fullEnv, mkReceipt(fullDigest, HEX32_B)),
        head.checkpoint.isMatchingExtractionSnapshot(snapshotGood, fullEnv, mkReceipt(fullDigest, HEX32_B)));

    const matCases = [
        ['incremental', {headRevision: 'r'}, {ingested: 0, deleted: 0}, null, null, null],
        ['effect-proved', fullEnv, {ingested: 3, deleted: 0, materializationReceipt: mkReceipt(fullDigest, HEX32_A)}, null, {attemptId: HEX32_A}, fullDigest],
        ['effect-unproven', fullEnv, {ingested: 3, deleted: 0, materializationReceipt: null}, null, {attemptId: HEX32_A}, fullDigest],
        ['empty-current', emptyEnv, {ingested: 0, deleted: 0, materializationReceipt: mkReceipt(emptyDigest, HEX32_A)}, null, {attemptId: HEX32_A}, emptyDigest],
        ['empty-committed-replay', emptyEnv, {ingested: 0, deleted: 0, materializationReceipt: mkReceipt(emptyDigest, HEX32_B)}, {lastCommittedMaterializationAttemptId: HEX32_B}, {attemptId: HEX32_A}, emptyDigest],
        ['nonempty-committed-fails', fullEnv, {ingested: 0, deleted: 0, materializationReceipt: mkReceipt(fullDigest, HEX32_B)}, {lastCommittedMaterializationAttemptId: HEX32_B}, {attemptId: HEX32_A}, fullDigest],
        ['oversized-not-embeddable', fullEnv, {ingested: 0, deleted: 0, skippedOversized: 4, materializationReceipt: null}, null, {attemptId: HEX32_A}, fullDigest],
        ['uncommitted-retry', fullEnv, {ingested: 0, deleted: 0, materializationReceipt: mkReceipt(fullDigest, HEX32_B)}, {lastCommittedMaterializationAttemptId: null}, {attemptId: HEX32_A}, fullDigest],
        ['empty-no-receipt', fullEnv, {ingested: 0, deleted: 0, materializationReceipt: null}, null, {attemptId: HEX32_A}, fullDigest]
    ];

    for (const [name, env, summary, prior, attempt, digest] of matCases) {
        eq(`assertFullMaterializationEffect(${name})`,
            await captureOutcome(() => base.service.assertFullMaterializationEffect(env, summary, prior, attempt)),
            await captureOutcome(() => head.checkpoint.assertFullMaterializationEffect(env, summary, prior, attempt, digest)));
    }

    const attemptsFixture = {
        't1/skip-nan': {startedMs: 'not-a-num'},
        't1/crashed' : {
            startedMs: 5000, priorFailures: 4, priorSourceErrorCode: 'KB_SECRET=leak',
            recoveryEpisodeId: HEX32_A, recoveryGenerationId: HEX32_B
        },
        't1/bounded' : {startedMs: 6000, priorFailures: 1, priorSourceErrorCode: 'KB_GITMIRROR_FETCH_FAILED'}
    };
    const revBase = {
        't1/crashed': {
            lastIngestedRev: 'r1', consecutiveFailures: 2, lastSourceErrorCode: 'KB_VECTOR_EMBED_TIMEOUT',
            lastAccessCode: 'KB_TENANT_REPO_ACCESS_READY', partialProgressAt: 4000,
            embeddingRecovery: {episodeId: HEX32_A, causeCode: 'KB_VECTOR_EMBED_TIMEOUT', detectedAt: 100, generationId: HEX32_B, observedAt: 200, bypassConsumedAt: null}
        }
    };
    const revHead = structuredClone(revBase);
    const logsBase = [], logsHead = [];
    const countBase = base.service.foldInFlightAttempts({attempts: attemptsFixture, persistedRevisions: revBase, writeLog: (l, m) => logsBase.push([l, m])});
    const countHead = head.checkpoint.foldInFlightAttemptsIntoRevisions({attempts: attemptsFixture, persistedRevisions: revHead, writeLog: (l, m) => logsHead.push([l, m])});
    eq('foldInFlight.count', countBase, countHead);
    eq('foldInFlight.revisions', revBase, revHead);
    eq('foldInFlight.logs', logsBase, logsHead);

    // ------------------------------------------------------------------
    // 5. Knob asserts & concurrency semaphore FIFO / limit / timeout
    // ------------------------------------------------------------------
    for (const val of [1, 500, 0, -1, 1.5, '5', NaN, null, Infinity]) {
        eq(`assertSliceBudgetMs(${String(val)})`,
            await captureOutcome(() => base.scheduling.assertSliceBudgetMs(val)),
            await captureOutcome(() => head.scheduling.assertSliceBudgetMs(val)));
        eq(`assertConcurrencyLimit(${String(val)})`,
            await captureOutcome(() => base.scheduling.assertConcurrencyLimit(val)),
            await captureOutcome(() => head.scheduling.assertConcurrencyLimit(val)));
        eq(`assertConcurrencyGateTimeoutMs(${String(val)})`,
            await captureOutcome(() => base.scheduling.assertConcurrencyGateTimeoutMs(val)),
            await captureOutcome(() => head.scheduling.assertConcurrencyGateTimeoutMs(val)));
    }

    const exerciseSemaphore = async (createSem) => {
        const sem   = createSem({limit: 1});
        const order = [];
        await sem.acquire();
        const p1 = sem.acquire().then(() => { order.push(1); sem.release(); });
        const p2 = sem.acquire().then(() => { order.push(2); sem.release(); });
        const p3 = sem.acquire().then(() => { order.push(3); sem.release(); });
        sem.release();
        await Promise.all([p1, p2, p3]);

        const semTimeout = createSem({limit: 1, timeoutMs: 25});
        await semTimeout.acquire();
        const timedOut = await captureOutcome(() => semTimeout.acquire());
        semTimeout.release();
        return {order, timedOut};
    };
    eq('createConcurrencySemaphore(fifo+timeout)',
        await exerciseSemaphore(base.service.createConcurrencySemaphore),
        await exerciseSemaphore(head.scheduling.createConcurrencySemaphore));

    // ------------------------------------------------------------------
    // 6. classifyIngestionOutcome & readiness/disabled helpers
    // ------------------------------------------------------------------
    const fenceRow = {code: 'KB_VECTOR_EMBED_UNDELIVERABLE_AT_GEOMETRY', details: {disposition: 'undeliverable-at-geometry', reasonCode: 'KB_VECTOR_EMBED_UNDELIVERABLE_AT_GEOMETRY', chunkId: HEX64_1}};
    const poisonRow = {code: 'KB_VECTOR_EMBED_TIMEOUT', details: {disposition: 'proven-content-poison', reasonCode: 'KB_VECTOR_EMBED_TIMEOUT', chunkId: HEX64_2}};
    const liveEmbed = {code: 'KB_VECTOR_EMBED_TIMEOUT', details: {disposition: 'live'}};
    const ingestCases = [
        ['invalid-null', null],
        ['invalid-array', []],
        ['invalid-no-errors', {}],
        ['clean', {errors: [], ingested: 5}],
        ['clean-yielded', {errors: [], ingested: 5, yielded: true}],
        ['deferrable-live', {errors: [liveEmbed, liveEmbed]}],
        ['deferrable-fence-only', {errors: [fenceRow, poisonRow]}],
        ['deferrable-mixed', {errors: [fenceRow, poisonRow, liveEmbed]}],
        ['non-deferrable-multi', {errors: [{code: 'KB_PARSE_FAILED'}, {code: 'KB_VECTOR_EMBED_TIMEOUT'}, {code: 'raw-unbounded'}, {}], yielded: true}]
    ];
    for (const [name, summary] of ingestCases) {
        eq(`classifyIngestionOutcome(${name})`,
            await captureOutcome(() => base.service.classifyIngestionOutcome(summary)),
            await captureOutcome(() => head.scheduling.classifyIngestionOutcome(summary)));
    }

    for (const repo of [{disabled: true}, {enabled: false}, {enabled: true}, {}]) {
        eq(`isTenantRepoDisabled(${JSON.stringify(repo)})`,
            base.service.isTenantRepoDisabled(repo),
            head.scheduling.isTenantRepoDisabled(repo));
    }
    for (const v of ['2026-06-01T12:00:00Z', 'not-a-date', null, 123]) {
        eq(`safeAccessReadinessTimestamp(${String(v)})`,
            base.service.safeAccessReadinessTimestamp(v, 'FALLBACK'),
            head.scheduling.safeAccessReadinessTimestamp(v, 'FALLBACK'));
    }
    for (const [repo, globalCadence] of [[{}, 60_000], [{cadenceMs: 30 * 60 * 1000}, 60_000], [{}, 20 * 60 * 1000], [{}, 0]]) {
        eq(`getAccessReadinessMaxAgeMs(${JSON.stringify(repo)},${globalCadence})`,
            base.service.getAccessReadinessMaxAgeMs(repo, globalCadence),
            head.scheduling.getAccessReadinessMaxAgeMs(repo, globalCadence));
    }

    // ------------------------------------------------------------------
    // 7. Backoff-margin warning, revalidation admission, isRepoDue, sweep status
    // ------------------------------------------------------------------
    const warnRepos = [
        {tenantId: 't1', repoSlug: 'a'},
        {tenantId: 't1', repoSlug: 'b'},
        {tenantId: 't1', repoSlug: 'c'},
        {tenantId: 't1', repoSlug: 'd'},
        {tenantId: 't1', repoSlug: 'e'},
        {tenantId: 't2', repoSlug: 'slow', cadenceMs: 600_000}
    ];
    for (const cap of [0, 1_000_000, 300_000, 100_000]) {
        eq(`formatCollapsedBackoffMarginWarning(cap=${cap})`,
            base.service.baseFormatCollapsedBackoffMarginWarning({repos: warnRepos, backoffCapMs: cap, globalCadenceMs: 120_000, jitterRatio: 0.2}),
            head.scheduling.formatCollapsedBackoffMarginWarning({repos: warnRepos, backoffCapMs: cap, globalCadenceMs: 120_000, jitterRatio: 0.2}));
    }

    const admRepos = [
        {tenantId: 't1', repoSlug: 'z-old'},
        {tenantId: 't1', repoSlug: 'a-tie'},
        {tenantId: 't1', repoSlug: 'b-tie'},
        {tenantId: 't1', repoSlug: 'complete-ok'}
    ];
    const admRevs = {
        't1/z-old'      : {lastIngestedRev: 'r1', lastRunAttemptAt: 100, ingestContractVersion: 1},
        't1/a-tie'      : {lastIngestedRev: 'r1', lastRunAttemptAt: 200, ingestContractVersion: 1},
        't1/b-tie'      : {lastIngestedRev: 'r1', lastRunAttemptAt: 200, ingestContractVersion: 1},
        't1/complete-ok': {lastIngestedRev: 'r1', lastRunAttemptAt: 50, ingestContractVersion: 2, lastCommittedMaterializationAttemptId: HEX32_A}
    };
    const needsReplay = (r, s) => head.checkpoint.requiresTenantRepoCheckpointRevalidation(s, r.extractionIdentity, r.tenantConfigVersion);
    eq('selectRevalidationAdmissionLabels',
        [...base.service.baseSelectRevalidationAdmissionLabels({repos: admRepos, persistedRevisions: admRevs, needsReplay, now: 10_000_000, globalCadenceMs: 1000, concurrencyLimit: 2})],
        [...head.scheduling.selectRevalidationAdmissionLabels({repos: admRepos, persistedRevisions: admRevs, needsReplay, now: 10_000_000, globalCadenceMs: 1000, concurrencyLimit: 2})]);

    for (const [state, now] of [
        [null, 100_000],
        [{lastRunAttemptAt: 90_000, consecutiveFailures: 2}, 100_000],
        [{lastRunAttemptAt: 99_999, consecutiveFailures: 0, partialProgressAt: 99_999}, 100_000],
        [{lastRunAttemptAt: 99_999, consecutiveFailures: 3, embeddingRecovery: {episodeId: HEX32_A, generationId: HEX32_B, observedAt: 99_900, bypassConsumedAt: null}}, 100_000]
    ]) {
        eq(`isRepoDue(${JSON.stringify(state)?.slice(0, 32)})`,
            base.scheduling.isRepoDue({repo: {tenantId: 't1', repoSlug: 'r1'}, persistedRepoState: state, now, globalCadenceMs: 30_000, jitterRatio: 0.2, backoffCapMs: 60_000}),
            head.scheduling.isRepoDue({repo: {tenantId: 't1', repoSlug: 'r1'}, persistedRepoState: state, now, globalCadenceMs: 30_000, jitterRatio: 0.2, backoffCapMs: 60_000}));
    }

    const statusCountCases = [
        {completedCount: 0, deferredCount: 0, stoppedCount: 0, failedCount: 0, partialProgressCount: 0, leaseDeferredCount: 0},
        {completedCount: 2, deferredCount: 0, stoppedCount: 0, failedCount: 0, partialProgressCount: 0, leaseDeferredCount: 0},
        {completedCount: 0, deferredCount: 0, stoppedCount: 0, failedCount: 2, partialProgressCount: 0, leaseDeferredCount: 0},
        {completedCount: 1, deferredCount: 0, stoppedCount: 0, failedCount: 1, partialProgressCount: 0, leaseDeferredCount: 0},
        {completedCount: 0, deferredCount: 2, stoppedCount: 0, failedCount: 0, partialProgressCount: 0, leaseDeferredCount: 0},
        {completedCount: 0, deferredCount: 0, stoppedCount: 2, failedCount: 0, partialProgressCount: 0, leaseDeferredCount: 0},
        {completedCount: 0, deferredCount: 1, stoppedCount: 1, failedCount: 0, partialProgressCount: 0, leaseDeferredCount: 0},
        {completedCount: 0, deferredCount: 0, stoppedCount: 0, failedCount: 0, partialProgressCount: 1, leaseDeferredCount: 0},
        {completedCount: 0, deferredCount: 0, stoppedCount: 0, failedCount: 0, partialProgressCount: 0, leaseDeferredCount: 1},
        {completedCount: 0, deferredCount: 1, stoppedCount: 0, failedCount: 0, partialProgressCount: 1, leaseDeferredCount: 1},
        {completedCount: 0, deferredCount: 0, stoppedCount: 0, failedCount: 1, partialProgressCount: 1, leaseDeferredCount: 1}
    ];
    for (const starved of [false, true]) {
        for (const leaseYielded of [false, true]) {
            for (let i = 0; i < statusCountCases.length; i++) {
                const counts = statusCountCases[i];
                eq(`resolveSweepOutcomeStatus(${starved},${leaseYielded},#${i})`,
                    base.service.baseResolveSweepOutcomeStatus({starved, counts, leaseYielded}),
                    head.scheduling.resolveSweepOutcomeStatus({starved, counts, leaseYielded}));
            }
        }
    }

    // ------------------------------------------------------------------
    // 8. Export, static-anchor, & LOC-budget parity
    // ------------------------------------------------------------------
    const {service: hSvc, checkpoint: hChk, scheduling: hSch} = head.sources;
    const {service: bSvc, checkpoint: bChk, scheduling: bSch} = base.sources;

    const hasForbiddenSiblingImport = src => {
        const ast = parseAcorn(src, {ecmaVersion: 'latest', sourceType: 'module'});
        return ast.body.some(node => node.type === 'ImportDeclaration' && (
            /(?:^|\/)config(?:\.template)?\.mjs$|^node:fs$|^fs(?:-extra)?$|^neo\.mjs\//.test(node.source.value)
            || node.specifiers.some(s => s.local?.name === 'AiConfig')
        ));
    };

    eq('anchor:AbortController-in-service', true, /\bnew\s+AbortController\s*\(/.test(hSvc));
    eq('anchor:no-AbortController-in-checkpoint', false, /\bnew\s+AbortController\s*\(/.test(hChk) || /\bAbortSignal\.timeout\s*\(/.test(hChk));
    eq('anchor:no-AbortController-in-scheduling', false, /\bnew\s+AbortController\s*\(/.test(hSch) || /\bAbortSignal\.timeout\s*\(/.test(hSch));
    eq('anchor:no-AiConfig-or-fs-in-siblings', false, hasForbiddenSiblingImport(hChk) || hasForbiddenSiblingImport(hSch));
    eq('anchor:TextEmbeddingService.embedText-verbatim', true, hSvc.includes('TextEmbeddingService.embedText(text, explicitProvider, options)'));
    eq('anchor:resolveIngestionService-unchanged',
        extractAstNode(parseAcorn, bSvc, 'resolveIngestionService', 'TenantRepoSyncService'),
        extractAstNode(parseAcorn, hSvc, 'resolveIngestionService', 'TenantRepoSyncService'));
    eq('anchor:isRepoDue-byte-identical',
        extractAstNode(parseAcorn, bSch, 'isRepoDue'),
        extractAstNode(parseAcorn, hSch, 'isRepoDue'));
    eq('anchor:service-reexports-isTenantRepoDisabled', true, /export\s*\{[^}]*\bisTenantRepoDisabled\b[^}]*\}/.test(hSvc));
    eq('anchor:service-reexports-UNDELIVERABLE_CENSUS_MAX_IDS', true, /export\s*\{[^}]*\bUNDELIVERABLE_CENSUS_MAX_IDS\b[^}]*\}/.test(hSvc));
    eq('anchor:foldInFlightAttempts-delegate', true, /foldInFlightAttempts\s*\([^)]*\)\s*\{[\s\S]*?foldInFlightAttemptsIntoRevisions/.test(hSvc));

    for (const seam of ['embeddingRecoveryProbeFn', 'embeddingRecoveryGate', 'embeddingAuthorizationProbeFn', 'embeddingAuthorizationGate', 'embeddingAuthorizationLaneKey']) {
        eq(`anchor:probe-seam:${seam}`, true, hSvc.includes(`${seam} = null`) && hSvc.includes(`'${seam}'`));
    }

    const
        bCode = measureSource(bSvc, REL_SERVICE).codeLines + measureSource(bChk, REL_CHECKPOINT).codeLines + measureSource(bSch, REL_SCHEDULING).codeLines,
        hSvcC = measureSource(hSvc, REL_SERVICE).codeLines,
        hChkC = measureSource(hChk, REL_CHECKPOINT).codeLines,
        hSchC = measureSource(hSch, REL_SCHEDULING).codeLines;

    eq('budget:TenantRepoSyncService<=1450', true, hSvcC <= 1450);
    eq('budget:checkpoint<520', true, hChkC < 520);
    eq('budget:scheduling<420', true, hSchC < 420);
    eq('budget:net-code-LOC<=0', true, (hSvcC + hChkC + hSchC) <= bCode);

    return {checks, diffs, metrics: {baseTotal: bCode, headService: hSvcC, headCheckpoint: hChkC, headScheduling: hSchC, headTotal: hSvcC + hChkC + hSchC}};
}

/**
 * @summary Main entrypoint: runs live differential parity + 8 planted mutation convictions.
 */
async function main() {
    const {worktree, baseRef} = parseArgs(process.argv.slice(2));
    const tmpDir              = fs.mkdtempSync(path.join(os.tmpdir(), 'tenant-repo-sync-2777-'));

    try {
        const
            {parse: parseAcorn} = await import(pathToFileURL(path.join(worktree, 'node_modules/acorn/dist/acorn.mjs')).href),
            {measureSource}     = await import(pathToFileURL(path.join(worktree, 'node_modules/neo.mjs/buildScripts/util/check-file-sizes.mjs')).href),
            absCheckpoint       = path.join(worktree, REL_CHECKPOINT),
            absScheduling       = path.join(worktree, REL_SCHEDULING),
            headSources         = {
                service   : fs.readFileSync(path.join(worktree, REL_SERVICE), 'utf8'),
                checkpoint: fs.readFileSync(absCheckpoint, 'utf8'),
                scheduling: fs.readFileSync(absScheduling, 'utf8')
            };

        const base = await buildBaseOracle({worktree, baseRef, tmpDir, parseAcorn});

        const loadHead = async (sources, tag) => {
            const [checkpoint, scheduling] = await Promise.all([
                stageAndImport(tmpDir, `head-${tag}-chk.mjs`, rewriteRelativeImports(sources.checkpoint, absCheckpoint)),
                stageAndImport(tmpDir, `head-${tag}-sch.mjs`, rewriteRelativeImports(sources.scheduling, absScheduling))
            ]);
            return {checkpoint, scheduling, sources};
        };

        const live = await runDifferentialSuite({
            base,
            head: await loadHead(headSources, 'live'),
            parseAcorn,
            measureSource
        });

        console.log(`[diffharness] base=${baseRef} checks=${live.checks} diffs=${live.diffs.length}`);
        console.log(`[diffharness] code-LOC: TenantRepoSyncService=${live.metrics.headService}c checkpoint=${live.metrics.headCheckpoint}c scheduling=${live.metrics.headScheduling}c total=${live.metrics.headTotal}c (base=${live.metrics.baseTotal}c, delta=${live.metrics.headTotal - live.metrics.baseTotal}c)`);

        if (live.diffs.length > 0) {
            console.error('[diffharness] UNEXPECTED DIFFS:\n' + live.diffs.join('\n'));
            process.exitCode = 1;
            return;
        }

        const mutants = [
            {
                name  : 'M1:checkpoint-disallow-undefined-extractionIdentity',
                target: 'checkpoint',
                mutate: s => s.replace('{allowUndefined: true}', '{allowUndefined: false}')
            },
            {
                name  : 'M2:checkpoint-drop-committed-replay-receipt',
                target: 'checkpoint',
                mutate: s => s.replace('(provesCurrentAttempt || provesCommittedSuccess)', 'provesCurrentAttempt')
            },
            {
                name  : 'M3:checkpoint-fold-records-contract-version',
                target: 'checkpoint',
                mutate: s => s.replace('{recordContractVersion: false}', '{recordContractVersion: true}')
            },
            {
                name  : 'M4:scheduling-semaphore-lifo-instead-of-fifo',
                target: 'scheduling',
                mutate: s => s.replace('waiters.shift()', 'waiters.pop()')
            },
            {
                name  : 'M5:scheduling-classify-treats-fences-as-live',
                target: 'scheduling',
                mutate: s => s.replace('summary.errors.filter(item => !isDurableFenceRow(item))', 'summary.errors')
            },
            {
                name  : 'M6:scheduling-sweep-status-drops-lease-failed-precedence',
                target: 'scheduling',
                mutate: s => s.replace("leaseYielded && failedCount > 0\n        ? 'failed'", "false\n        ? 'failed'")
            },
            {
                name  : 'M7:scheduling-backoff-warning-drops-elision',
                target: 'scheduling',
                mutate: s => s.replace("elided > 0 ? `, +${elided} more` : ''", "''")
            },
            {
                name  : 'M8:service-drops-reexport-UNDELIVERABLE_CENSUS_MAX_IDS',
                target: 'service',
                mutate: s => s.replace('export {isTenantRepoDisabled, UNDELIVERABLE_CENSUS_MAX_IDS};', 'export {isTenantRepoDisabled};')
            }
        ];

        let convicted = 0;

        for (const mutant of mutants) {
            const mutated = mutant.mutate(headSources[mutant.target]);
            if (mutated === headSources[mutant.target]) {
                throw new Error(`Mutant ${mutant.name} failed to apply (pattern not matched).`);
            }

            const res = await runDifferentialSuite({
                base,
                head: await loadHead({...headSources, [mutant.target]: mutated}, mutant.name.slice(0, 2)),
                parseAcorn,
                measureSource
            });

            if (res.diffs.length > 0) {
                convicted++;
                console.log(`[mutant] CONVICTED ${mutant.name} (${res.diffs.length} diff(s), first: ${res.diffs[0].slice(0, 100)})`);
            } else {
                console.error(`[mutant] SURVIVED  ${mutant.name}`);
            }
        }

        console.log(`[diffharness] mutants convicted: ${convicted}/${mutants.length}`);

        if (convicted !== mutants.length) {
            process.exitCode = 1;
        }
    } finally {
        fs.rmSync(tmpDir, {recursive: true, force: true});
    }
}

await main();
```

</details>


- 2026-12-26T19:26:57Z @neo-gemini-maryam cross-referenced by PR #2787

