---
id: 2741
title: 'Deduplicate MemoryService.mjs trust-tier, projection-admission, row-projection, and miniSummary backlog helpers (Pass 3)'
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T17:08:06Z'
updatedAt: '2026-12-26T18:45:04Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2741'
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
closedAt: '2026-12-26T18:45:04Z'
---
# Deduplicate MemoryService.mjs trust-tier, projection-admission, row-projection, and miniSummary backlog helpers (Pass 3)

## Context

Under Brain Baseline v1 (`neomjs/neo-agent-brain/ROADMAP.md`, `#212`), `ai/services/memory-core/MemoryService.mjs` sits at **`1,580` code LOC** on `origin/dev @ 3f2cca96` — only **`81` code LOC** above exiting the Yellow band (`< 1,500`c). Four verified cross-file duplication clusters against existing helper modules plus three clean intra-file duplication clusters allow `MemoryService.mjs` to exit the Yellow band cleanly (`< 1,500`c) with strictly net-negative repo-wide LOC (`net <= 0`), zero new `.mjs` files, and zero ADR-0019 regressions.

Design authority: `ROADMAP.md` (Brain Baseline v1: net `<= 0` LOC, zero new `.mjs` files), `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md`, `ai/scripts/diagnostics/providerLaneComposition.mjs:144`, `test/playwright/unit/ai/graph/agentIdentityTrust.spec.mjs:122–138`, and `test/playwright/unit/ai/mcp/server/memory-core/StandaloneMemoryCore.spec.mjs:468`.

## The Problem

1. **Corpus-projection admission envelope duplication:** `MemoryService.mjs#resolveContextFrontierProjectionAdmission` (`L207–238`) and `ai/services/memory-core/helpers/computedRouteStore.mjs#readAdmission` (`L101–127`) duplicate disabled-gate envelope construction, receipt-read error handling, and `evaluateCorpusProjectionAdmission(...)` dispatch.
2. **Base memory row projection duplication:** `MemoryService.mjs#projectBaseMemoryRow` (`L132–142`) is duplicated in `ai/services/memory-core/conceptWalkMemoryGate.mjs` (`L108–121`).
3. **Trust-tier rank map & comparison duplication:** `MemoryService.mjs` (`L398–416`, `L472–478`, `L2530`) and `ai/services/memory-core/SummaryService.mjs` (`L154–172`) each rebuild `new Map(TRUST_TIER_ORDER.map(...))` and duplicate `resolveSummaryTrustTier` + `matchesMinTrustTier`.
4. **Pending mini-summary SQL scan & ID lookup duplication:** `MemoryService.mjs#backfillMiniSummaries` (`L2325–2335`) duplicates `ai/daemons/orchestrator/scheduling/memorySummaryBackfill.mjs` (`L30–37`), and `MemoryService.mjs#_getMiniSummariesByIds` (`L1444–1472`) duplicates `SessionService.mjs#getSessionMiniSummaries` (`L925–944`).
5. **Intra-file duplication in `MemoryService.mjs`:** Bounded WAL + Chroma metadata reads (`reconcileNoContentArchives` `L2200–2212` vs `backfillMiniSummaries` `L2351–2363`), recent-turn base row projection (`_hydrateRecentTurnContent` `L1865–1873` vs `_hydrateRecentTurnSummaries` `L1902–1909`), and enum/positive-int option validators (`queryRecentTurns`, `queryMemories`, `getContextFrontierWithProjection`).

## The Architectural Reality

- Existing owning helper modules already sit in place (`ai/services/graph/corpusProjectionContract.mjs`, `ai/services/memory-core/helpers/resolveRowTimestamp.mjs`, `ai/graph/trustTiers.mjs`, `ai/services/memory-core/helpers/miniSummaryBacklog.mjs`), so consolidation requires **0 new `.mjs` files**.
- Static guards and active-lane fences to preserve verbatim:
  - Skip `restoreTimedOutArchives` completely (owned by `#2484`).
  - Keep `'const model = buildModel({'` in `MemoryService.mjs` (`providerLaneComposition.mjs:144`).
  - Keep `identityRoots` / `IDENTITIES` / `resolveAgentIdentityAlias` absent from `MemoryService.mjs` and `SessionService.mjs` (`agentIdentityTrust.spec.mjs:122–138`).
  - Keep `MemoryService.mjs` unimported by standalone/packed helpers (`StandaloneMemoryCore.spec.mjs:468`, `packMcpServer.spec.mjs:118`).
  - Keep `+json_extract(memory.data, '$.label') = 'AGENT_MEMORY'` unary planner hint on ID-list lookups, WAL-before-Chroma snapshot ordering, and inline `aiConfig.*` reads (ADR-0019).

## The Fix

1. Consolidate `resolveCorpusProjectionAdmission` into `ai/services/graph/corpusProjectionContract.mjs` (reused by `MemoryService.mjs` + `helpers/computedRouteStore.mjs`).
2. Export `projectBaseMemoryRow` from `ai/services/memory-core/helpers/resolveRowTimestamp.mjs` (reused by `MemoryService.mjs` + `conceptWalkMemoryGate.mjs`).
3. Export `TRUST_TIER_RANKS`, `resolveSummaryTrustTier`, and `isTrustTierAtLeast` from `ai/graph/trustTiers.mjs` (keeping thin static wrappers on `MemoryService` and `SummaryService`).
4. Share `queryPendingMiniSummaryIds` and mini-summary row-to-map SQL helpers in `ai/services/memory-core/helpers/miniSummaryBacklog.mjs` (reused by `MemoryService.mjs`, `memorySummaryBackfill.mjs`, and `SessionService.mjs`, preserving `+json_extract`).
5. Factor intra-file bounded WAL+Chroma reader, base recent-turn projection, and enum/positive-int option validators inside `MemoryService.mjs` with canonical vertical formatting (zero horizontal compression golf).
6. Update `.github/file-size-baseline.json` via `npm run ai:check-file-sizes -- --base origin/dev --fix` so `MemoryService.mjs` exits the Yellow band (`< 1,500`c).

## Acceptance Criteria

- [ ] AC-1: `ai/services/memory-core/MemoryService.mjs` drops from `1,580` code LOC to `< 1,500` code LOC (exiting the Yellow band), `.github/file-size-baseline.json` is lowered cleanly, total PR diff is net-negative (`<= 0` net LOC incl. tests), zero new `.mjs` files are added, and zero horizontal compression golf is introduced.
- [ ] AC-2: Corpus-projection admission (`corpusProjectionContract.mjs`), `projectBaseMemoryRow` (`resolveRowTimestamp.mjs`), trust-tier rank/comparison (`trustTiers.mjs`), and pending mini-summary SQL helpers (`miniSummaryBacklog.mjs`) are consolidated into existing helper modules and reused by `MemoryService.mjs` and its sibling callers, leaving `restoreTimedOutArchives` (`#2484`) untouched.
- [ ] AC-3: Preserves verbatim `providerLaneComposition.mjs:144`, `agentIdentityTrust.spec.mjs:122–138` import bans, standalone bundle closure, `+json_extract` SQLite plan hint, WAL-before-Chroma ordering, and ADR-0019 inline reads (`ai:lint-config-template-ssot` + `agent-preflight` pass).
- [ ] AC-4: 100% behavioral parity verified via a durable old-vs-new differential harness (`0` unintended diffs, `>= 4` planted-mistake convictions) plus all owning `MemoryService.*.spec.mjs`, `SummaryService.*.spec.mjs`, `conceptWalkMemoryGate.spec.mjs`, `computedRouteStore.spec.mjs`, `corpusProjectionContract.spec.mjs`, and `agentIdentityTrust.spec.mjs` specs passing.

## Out of Scope

- Touching `restoreTimedOutArchives` (`#2484`), `GoldenPathSynthesizer.mjs`, `MailboxService.mjs`, WAL/privacy semantics, or introducing new `.mjs` satellite files.

## Related

Related: #212. Follows `#2654` and `#2719`.

Live latest-open + closed sweep: checked latest 20 open issues (`100` open, red band; folds under `#212` Brain Baseline v1) + open/closed search (`MemoryService`, read `#2719` & `#2654` Out of Scope) at `2026-12-26T16:55Z`; A2A `list_messages(all, 30)` (`16:55Z`), MC `query_raw_memories`, KB `ask_knowledge_base`, own assignments, and `ai:structure-map --root ai/services/memory-core` confirm zero duplicate or collision.

Decision Record impact: aligned-with ADR-0019.
Ownership: immediately self-assigned by `@neo-gemini-maryam` for Brain Baseline v1 execution (curated contributor labels omitted).

Retrieval Hint: "MemoryService Pass-3 Yellow exit corpusProjectionContract resolveRowTimestamp trustTiers miniSummaryBacklog"

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e

— Maryam 🧭


## Timeline

- 2026-12-26T17:08:07Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-26T17:08:08Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-26T17:08:08Z @neo-gemini-maryam added the `ai` label
- 2026-12-26T17:08:08Z @neo-gemini-maryam added the `refactoring` label
### @neo-gemini-maryam - 2026-12-26T17:30:36Z

Source-bound differential + mutant witness for `#2741` (7/7 old-vs-new behavioral suites (0 diffs) and 7/7 planted mutants convicted; pinned base `3f2cca96`, defaults `--repo` to `process.cwd()`).

Run against any checkout holding the pinned base and PR head:
```bash
node memoryService-2741.diffharness.mjs --repo <checkout> --base 3f2cca96 --mutants
```

<details><summary>memoryService-2741.diffharness.mjs (939 lines)</summary>

```js
#!/usr/bin/env node
/**
 * @summary Durable OLD (pinned base ref `3f2cca96`) vs NEW (working tree) differential harness for
 * `neomjs/neo-agent-brain#2741` — MemoryService.mjs Pass-3 consolidation & Yellow-band exit.
 *
 * Runs OLD, NEW, and (with `--mutants`) 7 planted realistic mutations in isolated child Node
 * processes via `module.registerHooks`, comparing every behavioral transcript deep-equal against
 * the pinned base commit (`--base`, default `3f2cca96`). Zero working-tree files are touched and
 * zero live stores are accessed (`:memory:` SQLite + ephemeral temp WAL/sidecar dirs + mock Chroma).
 *
 * Usage:
 *   node memoryService-2741.diffharness.mjs --repo /path/to/worktree --base 3f2cca96 --mutants
 *   node memoryService-2741.diffharness.mjs --mutants
 */

import {execFileSync}                 from 'node:child_process';
import fs                             from 'node:fs';
import {createRequire, registerHooks} from 'node:module';
import os                             from 'node:os';
import path                           from 'node:path';
import process                        from 'node:process';
import {fileURLToPath, pathToFileURL} from 'node:url';

const
    __filename   = fileURLToPath(import.meta.url),
    DEFAULT_REPO = process.cwd(),
    DEFAULT_BASE = '3f2cca96',
    TARGET_FILES = Object.freeze([
        'ai/daemons/orchestrator/scheduling/embedDrainLivenessWatchdog.mjs',
        'ai/daemons/orchestrator/scheduling/memorySummaryBackfill.mjs',
        'ai/graph/agentIdentityTrust.mjs',
        'ai/graph/trustTiers.mjs',
        'ai/services/graph/corpusProjectionContract.mjs',
        'ai/services/memory-core/MemoryService.mjs',
        'ai/services/memory-core/SessionService.mjs',
        'ai/services/memory-core/SummaryService.mjs',
        'ai/services/memory-core/conceptWalkMemoryGate.mjs',
        'ai/services/memory-core/helpers/computedRouteStore.mjs',
        'ai/services/memory-core/helpers/memoryWalStore.mjs',
        'ai/services/memory-core/helpers/miniSummaryBacklog.mjs',
        'ai/services/memory-core/helpers/resolveRowTimestamp.mjs',
        'ai/services/memory-core/helpers/resolveSharingPolicy.mjs'
    ]);

const MUTANTS = Object.freeze([
    {
        id         : 'M1-strip-unary-plus-hint',
        description: 'Strip unary + planner hint on IN (...) id lookup so SQLite scans idx_nodes_label',
        file       : 'ai/services/memory-core/helpers/miniSummaryBacklog.mjs',
        mutate(src) {
            const out = src.replace("+json_extract(memory.data, '$.label') = 'AGENT_MEMORY'", "json_extract(memory.data, '$.label') = 'AGENT_MEMORY'");
            if (out === src) throw new Error('M1 mutation did not match');
            return out
        }
    },
    {
        id         : 'M2-swap-pending-order-asc-desc',
        description: 'Invert ASC/DESC direction in queryPendingMiniSummaryIds',
        file       : 'ai/services/memory-core/helpers/miniSummaryBacklog.mjs',
        mutate(src) {
            const out = src.replace(
                "ORDER BY json_extract(memory.data, '$.properties.timestamp') ${direction}, memory.id ${direction}",
                "ORDER BY json_extract(memory.data, '$.properties.timestamp') ${direction === 'ASC' ? 'DESC' : 'ASC'}, memory.id ${direction === 'ASC' ? 'DESC' : 'ASC'}"
            );
            if (out === src) throw new Error('M2 mutation did not match');
            return out
        }
    },
    {
        id         : 'M3-drop-thought-decisionContext-fallback',
        description: 'Drop legacy metadata.thought fallback in projectBaseMemoryRow',
        file       : 'ai/services/memory-core/helpers/resolveRowTimestamp.mjs',
        mutate(src) {
            const out = src.replace(
                'decisionContext: metadata.thought ?? metadata.decisionContext ?? null,',
                'decisionContext: metadata.decisionContext ?? null,'
            );
            if (out === src) throw new Error('M3 mutation did not match');
            return out
        }
    },
    {
        id         : 'M4-invert-trust-tier-le-to-lt',
        description: 'Use strict < instead of <= in isTrustTierAtLeast (rejects exact minTrustTier match)',
        file       : 'ai/graph/trustTiers.mjs',
        mutate(src) {
            const out = src.replace('<= minRank', '< minRank');
            if (out === src) throw new Error('M4 mutation did not match');
            return out
        }
    },
    {
        id         : 'M5-wrong-disabled-requiredFacets',
        description: 'Hardcode all 3 facets when disabled instead of CORPUS_PROJECTION_CONSUMER_FACETS[consumer]',
        file       : 'ai/services/graph/corpusProjectionContract.mjs',
        mutate(src) {
            const out = src.replace(
                '[...(CORPUS_PROJECTION_CONSUMER_FACETS[consumer] || [])]',
                "['issues', 'pulls', 'discussions']"
            );
            if (out === src) throw new Error('M5 mutation did not match');
            return out
        }
    },
    {
        id         : 'M6-swallow-chroma-error-in-backfill',
        description: 'Pass allowPartial: true in backfillMiniSummaries so Chroma failure archives turns instead of deferring batch',
        file       : 'ai/services/memory-core/MemoryService.mjs',
        mutate(src) {
            const out = src.replace(
                "{labelPrefix: 'miniSummary backfill'}",
                "{labelPrefix: 'miniSummary backfill', allowPartial: true}"
            );
            if (out === src) throw new Error('M6 mutation did not match');
            return out
        }
    },
    {
        id         : 'M7-swap-wal-chroma-snapshot-order',
        description: 'Read Chroma before WAL inside _readBoundedContentEvidence (breaks WAL-before-Chroma snapshot invariant)',
        file       : 'ai/services/memory-core/MemoryService.mjs',
        mutate(src) {
            const target = [
                "        const walById    = await readSource('wal', () => withTimeout(this._readWalMetadataByIds(ids, {strict: true}), aiConfig.memoryService.chromaFetchTimeoutMs, `${labelPrefix} WAL read`));",
                "        const chromaById = await readSource('chroma', () => this._fetchMemoryMetadataByIds(ids, {labelPrefix, defaultEmpty}));"
            ].join('\n');
            const replacement = [
                "        const chromaById = await readSource('chroma', () => this._fetchMemoryMetadataByIds(ids, {labelPrefix, defaultEmpty}));",
                "        const walById    = await readSource('wal', () => withTimeout(this._readWalMetadataByIds(ids, {strict: true}), aiConfig.memoryService.chromaFetchTimeoutMs, `${labelPrefix} WAL read`));"
            ].join('\n');
            const out = src.replace(target, replacement);
            if (out === src) throw new Error('M7 mutation did not match');
            return out
        }
    }
]);

function parseCliArgs(argv) {
    let repoRoot   = DEFAULT_REPO,
        baseRef    = DEFAULT_BASE,
        runMutants = false,
        workerMode = null;

    for (let i = 0; i < argv.length; i++) {
        const arg = argv[i];
        if (arg === '--mutants') {
            runMutants = true
        } else if (arg === '--repo') {
            repoRoot = path.resolve(argv[++i])
        } else if (arg === '--base') {
            baseRef = argv[++i]
        } else if (arg === '--worker') {
            workerMode = argv[++i]
        } else {
            throw new Error(`Unknown argument: ${arg}`)
        }
    }

    return {repoRoot, baseRef, runMutants, workerMode}
}

function loadOverridesForVariant(repoRoot, baseRef, variant) {
    const overrides = new Map();

    if (variant === 'old') {
        for (const rel of TARGET_FILES) {
            const source = execFileSync('git', ['show', `${baseRef}:${rel}`], {cwd: repoRoot, encoding: 'utf8'});
            overrides.set(pathToFileURL(path.join(repoRoot, rel)).href, source)
        }
        return overrides
    }

    if (variant === 'new') {
        return overrides
    }

    const mutant = MUTANTS.find(item => item.id === variant);
    if (!mutant) throw new Error(`Unknown variant: ${variant}`);

    const abs = path.join(repoRoot, mutant.file),
          src = fs.readFileSync(abs, 'utf8');

    overrides.set(pathToFileURL(abs).href, mutant.mutate(src));
    return overrides
}

function createMemoryGraphDb(Database) {
    const db = new Database(':memory:');
    db.exec(`
        CREATE TABLE Nodes (id TEXT PRIMARY KEY, user_id TEXT, data TEXT NOT NULL);
        CREATE INDEX idx_nodes_label ON Nodes(json_extract(data, '$.label'));
    `);
    return db
}

function upsertGraphRow(db, id, label, properties, extra = {}) {
    db.prepare('INSERT OR REPLACE INTO Nodes (id, user_id, data) VALUES (?, NULL, ?)').run(
        id,
        JSON.stringify({id, label, properties, ...extra})
    )
}

function makeSidecar() {
    return {
        schemaVersion     : 'computed-route.v1',
        status            : 'fresh',
        notAuthority      : true,
        capturedAt        : '2026-09-25T14:30:00.000Z',
        expiresAt         : '2026-09-25T16:30:00.000Z',
        routeVersion      : 'route-v3',
        sourceManifestHash: 'a1b2c3d4',
        sourceWatermark   : '2026-09-25T14:30:00.000Z:42',
        provenance        : {producer: 'GoldenPathSynthesizer', runId: 'run-7', algorithmVersion: 'gp-2.1', citations: []},
        freshness         : {status: 'fresh', checkedAt: '2026-09-25T14:30:00.000Z', expiresAt: '2026-09-25T16:30:00.000Z'},
        route             : {kind: 'computed-ranked', items: [{id: 'issue:1', title: 'Route item', score: 8.0, rank: 1, citations: []}]}
    }
}

async function captureError(fn) {
    try {
        await fn();
        return {threw: false}
    } catch (error) {
        return {threw: true, name: error?.name || 'Error', message: error?.message || String(error)}
    }
}

async function runWorker(repoRoot, baseRef, variant) {
    process.env.UNIT_TEST_MODE = 'true';

    const overrides = loadOverridesForVariant(repoRoot, baseRef, variant);
    if (overrides.size > 0) {
        registerHooks({
            load(url, context, nextLoad) {
                if (overrides.has(url)) {
                    return {format: 'module', shortCircuit: true, source: overrides.get(url)}
                }
                return nextLoad(url, context)
            }
        })
    }

    const importRepo = rel => import(pathToFileURL(path.join(repoRoot, rel)).href);

    await importRepo('test/playwright/configTemplateResolver.mjs');

    const {setup} = await importRepo('test/playwright/setup.mjs');
    await importRepo('node_modules/neo.mjs/src/Neo.mjs');
    await importRepo('node_modules/neo.mjs/src/core/_export.mjs');

    setup({
        neoConfig: {unitTestMode: true},
        appConfig: {name: 'MemoryService2741DiffHarness', isMounted: () => true, vnodeInitialising: false}
    });

    const requireFromRepo = createRequire(path.join(repoRoot, 'package.json'));
    const Database        = requireFromRepo('better-sqlite3');

    const [
        {default: MemoryService},
        {default: SummaryService},
        {default: SessionService},
        {default: GraphService},
        {default: StorageRouter},
        {default: RequestContextService, SHARED_USER_ID},
        {default: logger},
        {buildMemoryResolveCandidate},
        {readComputedRoute},
        corpusContract,
        trustTiers,
        agentIdentityTrust,
        memorySummaryBackfill,
        embedWatchdog,
        memoryWalStore
    ] = await Promise.all([
        importRepo('ai/services/memory-core/MemoryService.mjs'),
        importRepo('ai/services/memory-core/SummaryService.mjs'),
        importRepo('ai/services/memory-core/SessionService.mjs'),
        importRepo('ai/services/memory-core/GraphService.mjs'),
        importRepo('ai/services/memory-core/managers/StorageRouter.mjs'),
        importRepo('ai/mcp/server/shared/services/RequestContextService.mjs'),
        importRepo('ai/mcp/server/memory-core/logger.mjs'),
        importRepo('ai/services/memory-core/conceptWalkMemoryGate.mjs'),
        importRepo('ai/services/memory-core/helpers/computedRouteStore.mjs'),
        importRepo('ai/services/graph/corpusProjectionContract.mjs'),
        importRepo('ai/graph/trustTiers.mjs'),
        importRepo('ai/graph/agentIdentityTrust.mjs'),
        importRepo('ai/daemons/orchestrator/scheduling/memorySummaryBackfill.mjs'),
        importRepo('ai/daemons/orchestrator/scheduling/embedDrainLivenessWatchdog.mjs'),
        importRepo('ai/services/memory-core/helpers/memoryWalStore.mjs')
    ]);

    const tempRoot = fs.mkdtempSync(path.join(os.tmpdir(), 'ms-2741-diff-'));
    const origGraphDb      = GraphService.db;
    const origGetFrontier  = GraphService.getContextFrontier;
    const origGetNodeRec   = GraphService.getNodeRecord;
    const origMemCol       = StorageRouter.getMemoryCollection;
    const origSumCol       = StorageRouter.getSummaryCollection;
    const origWarn         = logger.warn;
    const origError        = logger.error;
    const origInfo         = logger.info;
    const origConsoleError = console.error;
    const warnLogs         = [];

    logger.warn   = msg => { warnLogs.push(String(msg)) };
    logger.error  = () => {};
    logger.info   = () => {};
    console.error = () => {};

    try {
        const transcript = {};

        // =========================================================================
        // 1. Corpus-projection admission (contextFrontier + computedGoldenPath)
        // =========================================================================
        {
            const HEAD_A     = 'a'.repeat(40),
                  HEAD_B     = 'b'.repeat(40),
                  nowIso     = new Date().toISOString(),
                  nowMs      = Date.parse(nowIso),
                  repoUrl    = 'https://github.com/neomjs/neo.git',
                  refName    = 'refs/heads/dev',
                  projCfg    = {enabled: true, receiptPath: '/plane/r.json', sourceRepository: repoUrl, sourceRef: refName},
                  disabledCfg = {enabled: false, receiptPath: '/plane/r.json', sourceRepository: repoUrl, sourceRef: refName};

            let committed = corpusContract.createCorpusProjectionReceipt({
                sourceRepository: repoUrl, sourceRef: refName, freshnessSlaMs: 4 * 3600 * 1000, now: nowIso
            });
            committed = corpusContract.beginCorpusProjection({receipt: committed, availableRevision: HEAD_A, now: nowIso});
            for (const facet of corpusContract.CORPUS_PROJECTION_FACETS) {
                committed = corpusContract.commitCorpusProjectionFacet({receipt: committed, facet, now: nowIso})
            }

            // Pulls projecting while issues+discussions committed: goldenPath admitted, contextFrontier withheld.
            let pullsProjecting = corpusContract.beginCorpusProjection({
                receipt: committed, availableRevision: HEAD_B, facets: ['pulls'], now: nowIso
            });
            pullsProjecting = corpusContract.commitCorpusProjectionFacet({receipt: pullsProjecting, facet: 'issues', now: nowIso});
            pullsProjecting = corpusContract.commitCorpusProjectionFacet({receipt: pullsProjecting, facet: 'discussions', now: nowIso});

            const routePath = path.join(tempRoot, 'computed-route.json');
            fs.writeFileSync(routePath, JSON.stringify(makeSidecar()), 'utf8');

            const routeDisabled = await readComputedRoute({filePath: routePath, projectionEnabled: false, now: nowMs});
            const routeValid    = await readComputedRoute({
                filePath: routePath, projectionEnabled: true, receiptPath: '/plane/r.json',
                sourceRepository: repoUrl, sourceRef: refName,
                readReceipt: async () => pullsProjecting, now: nowMs
            });
            const routeUnreadable = await readComputedRoute({
                filePath: routePath, projectionEnabled: true, receiptPath: '/plane/r.json',
                sourceRepository: repoUrl, sourceRef: refName,
                readReceipt: async () => { throw new Error('EACCES') }, now: nowMs
            });

            GraphService.getContextFrontier = () => ({
                frontier          : {id: 'frontier', type: 'System', name: 'Frontier'},
                strategicNeighbors: [{id: 'n1', type: 'ISSUE', name: 'N1', relationship: 'REL', weight: 1, direction: 'outbound'}]
            });
            StorageRouter.getSummaryCollection = async () => ({get: async () => ({documents: [], metadatas: []})});

            const cfCache    = new Map();
            const cfDisabled = await MemoryService.getContextFrontierWithProjection({
                projectionConfig: disabledCfg, projectionCache: cfCache, readProjectionReceipt: async () => null
            });
            const cfValid = await RequestContextService.run({userId: 'alice'}, () =>
                MemoryService.getContextFrontierWithProjection({
                    projectionConfig: projCfg, projectionCache: cfCache, readProjectionReceipt: async () => committed
                })
            );
            warnLogs.length = 0;
            const cfUnreadableCached = await RequestContextService.run({userId: 'alice'}, () =>
                MemoryService.getContextFrontierWithProjection({
                    projectionConfig: projCfg, projectionCache: cfCache,
                    readProjectionReceipt: async () => { throw new Error('disk-io-fail') }
                })
            );
            const cfWarnCount = warnLogs.filter(msg => msg.includes('disk-io-fail')).length;
            const cfUnreadableUncached = await RequestContextService.run({userId: 'bob'}, () =>
                MemoryService.getContextFrontierWithProjection({
                    projectionConfig: projCfg, projectionCache: cfCache,
                    readProjectionReceipt: async () => { throw new Error('disk-io-fail') }
                })
            );
            let reads = 0;
            const cfChangedMidRead = await RequestContextService.run({userId: 'bob'}, () =>
                MemoryService.getContextFrontierWithProjection({
                    projectionConfig: projCfg, projectionCache: new Map(),
                    readProjectionReceipt: async () => ++reads === 1 ? committed : pullsProjecting
                })
            );

            transcript.corpusProjectionAdmission = {
                routeDisabledAdmission  : routeDisabled.admission,
                routeValidAdmission     : routeValid.admission,
                routeUnreadableAdmission: routeUnreadable.admission,
                routeUnreadableStatus   : routeUnreadable.status,
                cfDisabledHasStatus     : 'projectionStatus' in cfDisabled,
                cfValidStatus           : cfValid.projectionStatus,
                cfValidAdmission        : cfValid.projectionAdmission,
                cfUnreadableCachedStatus: cfUnreadableCached.projectionStatus,
                cfUnreadableCachedAdmit : cfUnreadableCached.projectionAdmission,
                cfWarnLogged            : cfWarnCount === 1,
                cfUnreadableUncached    : {status: cfUnreadableUncached.status, code: cfUnreadableUncached.code, admission: cfUnreadableUncached.projectionAdmission},
                cfChangedMidRead        : {status: cfChangedMidRead.status, admission: cfChangedMidRead.projectionAdmission}
            }
        }

        // =========================================================================
        // 2. projectBaseMemoryRow, listMemories malformedTimestamps pre-slice,
        //    queryMemories, and conceptWalkMemoryGate
        // =========================================================================
        {
            const db = createMemoryGraphDb(Database);
            upsertGraphRow(db, '@peer-a', 'AgentIdentity', {trustTier: trustTiers.TRUST_TIERS.PEER_TRUSTED});
            upsertGraphRow(db, '@ext-b',  'AgentIdentity', {trustTier: trustTiers.TRUST_TIERS.EXTERNAL});
            upsertGraphRow(db, 'm-thought', 'AGENT_MEMORY', {sessionId: 'sess-1', miniSummary: 'Stored graph summary'});
            GraphService.db = {storage: {db}, nodes: new Map()};

            const listRows = [
                {id: 'm-thought',  meta: {sessionId: 'sess-1', timestamp: 1700000001000, prompt: 'P1', thought: 'T1', response: 'R1', type: 'agent-interaction', agentIdentity: '@peer-a', userId: 'u1'}},
                {id: 'm-dc',       meta: {sessionId: 'sess-1', timestamp: 1700000002000, prompt: 'P2', decisionContext: 'DC2', response: 'R2', type: 'agent-interaction', agentIdentity: '@peer-a', userId: 'u1'}},
                {id: 'm-both',     meta: {sessionId: 'sess-1', timestamp: 1700000003000, prompt: 'P3', thought: 'T-WINS', decisionContext: 'DC-LOSES', response: 'R3', type: 'agent-interaction', agentIdentity: '@peer-a', userId: 'u1'}},
                {id: 'm-bad-ts-1', meta: {sessionId: 'sess-1', timestamp: 'not-a-timestamp', prompt: 'P4', thought: 'T4', response: 'R4', type: 'agent-interaction', userId: 'u1'}},
                {id: 'm-bad-ts-2', meta: {sessionId: 'sess-1', prompt: 'P5', response: 'R5', type: 'agent-interaction', userId: 'u1'}},
                {id: 'm-archived', meta: {sessionId: 'sess-1', timestamp: 1700000004000, prompt: 'PA', response: 'RA', archivedAt: '2026-01-01T00:00:00.000Z', userId: 'u1'}}
            ];

            StorageRouter.getMemoryCollection = async () => ({
                async get({where}) {
                    const sid = where?.sessionId || where?.$and?.find(c => c.sessionId)?.sessionId;
                    const rows = sid === 'sess-clean' ? listRows.slice(0, 2) : listRows;
                    return {ids: rows.map(r => r.id), metadatas: rows.map(r => r.meta)}
                },
                async query({queryTexts}) {
                    if (queryTexts[0] === '__degraded__') {
                        return {ids: [[]], distances: [[]], metadatas: [[]], _degraded: true, _degradedCollection: 'memory', _degradedSignature: 'sig-1', _degradedReason: 'corrupt'}
                    }
                    return {
                        ids            : [['m-thought', 'm-dc', 'm-archived']],
                        distances      : [[0.25, 0.5, 0.1]],
                        metadatas      : [[listRows[0].meta, listRows[1].meta, listRows[5].meta]],
                        _reRanked      : true,
                        compositeScores: [[0.8123456, 0.6543219, 0.9]]
                    }
                }
            });

            // Page size 2 slices BEFORE the two malformed rows sorted by timestamp; malformedTimestamps must still equal 2!
            const listedSliced = await RequestContextService.run({userId: 'u1'}, () =>
                MemoryService.listMemories({sessionId: 'sess-1', limit: 2, offset: 0, memorySharing: 'private'})
            );
            const listedClean = await RequestContextService.run({userId: 'u1'}, () =>
                MemoryService.listMemories({sessionId: 'sess-clean', limit: 10, offset: 0, memorySharing: 'private'})
            );
            const queriedFull = await RequestContextService.run({userId: 'u1'}, () =>
                MemoryService.queryMemories({query: 'hello', nResults: 5, memorySharing: 'private', detail: 'full'})
            );
            const queriedPublic = await RequestContextService.run({userId: 'u1'}, () =>
                MemoryService.queryMemories({query: 'hello', nResults: 5, memorySharing: 'private', detail: 'full', projection: 'public'})
            );
            const queriedSummary = await RequestContextService.run({userId: 'u1'}, () =>
                MemoryService.queryMemories({query: 'hello', nResults: 5, memorySharing: 'private', detail: 'summary'})
            );
            const queriedDegraded = await RequestContextService.run({userId: 'u1'}, () =>
                MemoryService.queryMemories({query: '__degraded__', nResults: 5})
            );
            const queriedBadTier = await RequestContextService.run({userId: 'u1'}, () =>
                MemoryService.queryMemories({query: 'hello', nResults: 5, minTrustTier: 'bogus-tier'})
            );

            // conceptWalkMemoryGate parity
            const walkRows = {
                'w-thought': {userId: 'u1', sessionId: 's', timestamp: 1700000001000, prompt: 'WP', thought: 'WT', response: 'WR', type: 'agent-interaction', agentIdentity: '@peer-a'},
                'w-dc'     : {userId: SHARED_USER_ID, sessionId: 's', timestamp: 'bad-ts', prompt: 'WP2', decisionContext: 'WDC2', response: 'WR2', type: 'agent-interaction', agentIdentity: '@ext-b'},
                'w-foreign': {userId: 'u2', sessionId: 's', prompt: 'NO'}
            };
            const walkGate = buildMemoryResolveCandidate({
                collection         : {get: async ({ids}) => ({metadatas: [walkRows[ids[0]] ?? null]})},
                userId             : 'u1',
                policy             : 'legacy',
                sharedUserId       : SHARED_USER_ID,
                resolveTrustTier   : meta => MemoryService.constructor.resolveMemoryTrustTier(meta),
                matchesMinTrustTier: (meta, min) => MemoryService.constructor.matchesMinTrustTier(meta, min)
            });

            transcript.baseMemoryRowAndConceptWalk = {
                listedSlicedCount        : listedSliced.count,
                listedSlicedTotal        : listedSliced.total,
                listedSlicedMalformed    : listedSliced.malformedTimestamps,
                listedCleanHasMalformed  : 'malformedTimestamps' in listedClean,
                listedCleanRows          : listedClean.memories.map(({id, decisionContext, miniSummary, summaryFallback}) => ({id, decisionContext, miniSummary, summaryFallback})),
                queriedFull              : queriedFull.results.map(({id, decisionContext, relevanceScore, compositeScore, trustTier}) => ({id, decisionContext, relevanceScore, compositeScore, trustTier})),
                queriedPublicHasDc       : queriedPublic.results.map(r => 'decisionContext' in r),
                queriedSummary           : queriedSummary.results.map(({id, miniSummary, summaryFallback, relevanceScore, compositeScore}) => ({id, miniSummary, summaryFallback, relevanceScore, compositeScore})),
                queriedDegraded          : queriedDegraded,
                queriedBadTier           : queriedBadTier,
                walkThought              : await walkGate('w-thought', {neighborLabel: 'AGENT_MEMORY'}),
                walkDcBadTs              : await walkGate('w-dc',      {neighborLabel: 'AGENT_MEMORY'}),
                walkForeign              : await walkGate('w-foreign', {neighborLabel: 'AGENT_MEMORY'}),
                walkNonMemory            : await walkGate('w-thought', {neighborLabel: 'FILE'})
            };
            db.close()
        }

        // =========================================================================
        // 3. Trust-tier ranks, resolveSummaryTrustTier, matchesMinTrustTier,
        //    and SummaryService parity
        // =========================================================================
        {
            const db = createMemoryGraphDb(Database);
            upsertGraphRow(db, '@owner-1', 'AgentIdentity', {trustTier: trustTiers.TRUST_TIERS.OWNER});
            upsertGraphRow(db, '@peer-1',  'AgentIdentity', {trustTier: trustTiers.TRUST_TIERS.PEER_TRUSTED});
            upsertGraphRow(db, '@ext-1',   'AgentIdentity', {trustTier: trustTiers.TRUST_TIERS.EXTERNAL});
            GraphService.db = {storage: {db}, nodes: new Map()};

            const tiers = trustTiers.TRUST_TIERS;
            const summaryMetaRows = [
                {id: 'sum-peer', doc: 'Peer sum', meta: {sessionId: 's1', timestamp: 1700000001000, title: 'Peer', category: 'feature', sourceTrustTier: tiers.PEER_TRUSTED, userId: 'u1'}},
                {id: 'sum-ext',  doc: 'Ext sum',  meta: {sessionId: 's2', timestamp: 1700000002000, title: 'Ext',  category: 'feature', sourceTrustTier: tiers.EXTERNAL, userId: SHARED_USER_ID}},
                {id: 'sum-bad',  doc: 'Bad sum',  meta: {sessionId: 's3', timestamp: 'bad',         title: 'Bad',  category: 'feature', sourceTrustTier: 'invented', userId: 'u1'}},
                {id: 'sum-other',doc: 'Other',    meta: {sessionId: 's4', timestamp: 1700000003000, title: 'Oth',  category: 'feature', sourceTrustTier: tiers.OWNER, userId: 'u2'}}
            ];

            StorageRouter.getSummaryCollection = async () => ({
                async get({ids, offset = 0, limit = 50}) {
                    if (ids) {
                        const found = ids.map(id => summaryMetaRows.find(r => r.id === id)).filter(Boolean);
                        return {ids: found.map(r => r.id), metadatas: found.map(r => r.meta), documents: found.map(r => r.doc)}
                    }
                    const slice = summaryMetaRows.slice(offset, offset + limit);
                    return {ids: slice.map(r => r.id), metadatas: slice.map(r => r.meta)}
                },
                async query({queryTexts}) {
                    if (queryTexts[0] === '__degraded__') {
                        return {ids: [[]], distances: [[]], metadatas: [[]], documents: [[]], _degraded: true, _degradedCollection: 'summary', _degradedSignature: 'sig-s', _degradedReason: 'corrupt-sum'}
                    }
                    return {
                        ids            : [summaryMetaRows.map(r => r.id)],
                        distances      : [[0.1, 0.2, 0.3, 0.4]],
                        metadatas      : [summaryMetaRows.map(r => r.meta)],
                        documents      : [summaryMetaRows.map(r => r.doc)],
                        _reRanked      : true,
                        compositeScores: [[0.9, 0.8, 0.7, 0.6]]
                    }
                }
            });

            const sumQueryPeer   = await RequestContextService.run({userId: 'u1'}, () =>
                SummaryService.querySummaries({query: 'q', nResults: 5, memorySharing: 'legacy', minTrustTier: tiers.PEER_TRUSTED})
            );
            const sumQueryDegr   = await RequestContextService.run({userId: 'u1'}, () =>
                SummaryService.querySummaries({query: '__degraded__', nResults: 5})
            );
            const sumQueryBadT   = await RequestContextService.run({userId: 'u1'}, () =>
                SummaryService.querySummaries({query: 'q', nResults: 5, minTrustTier: 'bogus'})
            );

            transcript.trustTiersAndSummaryService = {
                memRankEntries     : [...MemoryService.constructor.trustTierRanks.entries()],
                sumRankEntries     : [...SummaryService.constructor.trustTierRanks.entries()],
                sesRankEntries     : [...SessionService.constructor.trustTierRanks.entries()],
                aitRankEntries     : [...agentIdentityTrust.TRUST_TIER_RANKS.entries()],
                resolveSumValid    : [MemoryService.constructor.resolveSummaryTrustTier({sourceTrustTier: tiers.OWNER}), SummaryService.constructor.resolveSummaryTrustTier({sourceTrustTier: tiers.OWNER})],
                resolveSumUnknown  : [MemoryService.constructor.resolveSummaryTrustTier({sourceTrustTier: 'unknown'}), SummaryService.constructor.resolveSummaryTrustTier(null)],
                memMatchExact      : MemoryService.constructor.matchesMinTrustTier({agentIdentity: '@peer-1'}, tiers.PEER_TRUSTED),
                memMatchAbove      : MemoryService.constructor.matchesMinTrustTier({agentIdentity: '@owner-1'}, tiers.PEER_TRUSTED),
                memMatchBelow      : MemoryService.constructor.matchesMinTrustTier({agentIdentity: '@ext-1'}, tiers.PEER_TRUSTED),
                memMatchAbsentMin  : MemoryService.constructor.matchesMinTrustTier({agentIdentity: '@missing'}, undefined),
                memMatchUnclassLow : MemoryService.constructor.matchesMinTrustTier({agentIdentity: '@missing'}, tiers.EXTERNAL),
                memMatchUnclassEq  : MemoryService.constructor.matchesMinTrustTier({agentIdentity: '@missing'}, tiers.UNCLASSIFIED),
                memMatchBadMin     : MemoryService.constructor.matchesMinTrustTier({agentIdentity: '@owner-1'}, 'not-a-tier'),
                sumMatchExact      : SummaryService.constructor.matchesMinTrustTier({sourceTrustTier: tiers.PEER_TRUSTED}, tiers.PEER_TRUSTED),
                sumMatchBelow      : SummaryService.constructor.matchesMinTrustTier({sourceTrustTier: tiers.EXTERNAL}, tiers.PEER_TRUSTED),
                sumMatchAbsentMin  : SummaryService.constructor.matchesMinTrustTier({sourceTrustTier: 'unknown'}, null),
                sumMatchUnclassEq  : SummaryService.constructor.matchesMinTrustTier({sourceTrustTier: 'unknown'}, tiers.UNCLASSIFIED),
                sumQueryPeerIds    : sumQueryPeer.results.map(r => ({id: r.id, relevanceScore: r.relevanceScore, compositeScore: r.compositeScore})),
                sumQueryDegraded   : sumQueryDegr,
                sumQueryBadTier    : sumQueryBadT
            };
            db.close()
        }

        // =========================================================================
        // 4. Pending mini-summary SQL (ASC/DESC, +json_extract planner hint,
        //    SessionService.getSessionMiniSummaries)
        // =========================================================================
        {
            const db = createMemoryGraphDb(Database);
            const pendingSeed = [
                {id: 'p-1', ts: '2026-01-01T00:00:01.000Z'},
                {id: 'p-2', ts: '2026-01-01T00:00:02.000Z'},
                {id: 'p-3', ts: '2026-01-01T00:00:03.000Z'},
                {id: 'p-4', ts: '2026-01-01T00:00:04.000Z'},
                {id: 'p-5', ts: '2026-01-01T00:00:05.000Z'},
                {id: 'p-6', ts: '2026-01-01T00:00:06.000Z'}
            ];
            for (const row of pendingSeed) {
                upsertGraphRow(db, row.id, 'AGENT_MEMORY', {sessionId: 's-backfill', timestamp: row.ts, userId: 'u1', agentIdentity: '@a1'})
            }
            upsertGraphRow(db, 'p-archived',  'AGENT_MEMORY', {sessionId: 's-backfill', timestamp: '2026-01-01T00:00:09.000Z', archivedAt: '2026-01-02T00:00:00.000Z'});
            upsertGraphRow(db, 'p-exhausted', 'AGENT_MEMORY', {sessionId: 's-backfill', timestamp: '2026-01-01T00:00:08.000Z', miniSummaryExhaustedAt: '2026-01-02T00:00:00.000Z'});

            const sumIds = Array.from({length: 6}, (_, i) => `sum-id-${i}`);
            sumIds.forEach((id, i) => upsertGraphRow(db, id, 'AGENT_MEMORY', {
                sessionId: i < 4 ? 's-mini-a' : 's-mini-b',
                timestamp: `2026-01-02T00:00:0${i}.000Z`,
                miniSummary: `Mini ${i}`
            }));

            GraphService.db = {storage: {db, addNodes: nodes => nodes.forEach(n => db.prepare('INSERT OR REPLACE INTO Nodes (id, user_id, data) VALUES (?, NULL, ?)').run(n.id, JSON.stringify(n)))}, nodes: new Map()};

            // (a) Scheduler DESC fetch
            const schedulerPendingDesc = memorySummaryBackfill.getPendingMemorySummaryBackfillJobs(db, {limit: 4});

            // (b) EXPLAIN QUERY PLAN for _getMiniSummariesByIds (6 ids -> must use PK id=? and NOT idx_nodes_label!)
            const origPrepare = db.prepare;
            const capturedSql = [];
            db.prepare = sql => {
                capturedSql.push(sql);
                return origPrepare.call(db, sql)
            };
            const byIdsMap = MemoryService._getMiniSummariesByIds(sumIds);
            db.prepare = origPrepare;
            const lookupSql  = capturedSql[0];
            const planDetail = origPrepare.call(db, `EXPLAIN QUERY PLAN ${lookupSql}`)
                .all(...lookupSql.match(/\?/g).map(() => sumIds[0]))
                .map(r => r.detail)
                .join(' | ');

            // (c) SessionService.getSessionMiniSummaries
            const sessionMiniA = [...SessionService.getSessionMiniSummaries('s-mini-a').entries()].sort();
            const sessionMiniB = [...SessionService.getSessionMiniSummaries('s-mini-b').entries()].sort();

            // (d) backfillMiniSummaries split order (2 DESC newest + 2 ASC oldest)
            const processedOrder = [];
            const origWalRead    = MemoryService._readWalMetadataByIds;
            MemoryService._readWalMetadataByIds = async () => new Map();
            StorageRouter.getMemoryCollection   = async () => ({
                get: async ({ids}) => ({
                    ids,
                    metadatas: ids.map(id => ({prompt: `P-${id}`, response: `R-${id}`}))
                })
            });
            const splitTally = await MemoryService.backfillMiniSummaries({
                limit           : 4,
                freshReserve    : 2,
                buildMiniSummary: async ({prompt}) => {
                    processedOrder.push(prompt);
                    return {summary: `S:${prompt}`, cause: null}
                }
            });
            MemoryService._readWalMetadataByIds = origWalRead;

            transcript.miniSummarySqlAndPlannerHint = {
                schedulerPendingDesc,
                byIdsEntries    : [...byIdsMap.entries()].sort(),
                usesPrimaryKey  : planDetail.includes('(id=?)'),
                avoidsLabelIndex: !planDetail.includes('idx_nodes_label'),
                sessionMiniA,
                sessionMiniB,
                processedOrder,
                splitTally      : {processed: splitTally.processed, updated: splitTally.updated, deferred: splitTally.deferred, missingContent: splitTally.missingContent}
            };
            db.close()
        }

        // =========================================================================
        // 5. WAL-before-Chroma ordering + failure injection in
        //    reconcileNoContentArchives & backfillMiniSummaries
        // =========================================================================
        {
            const db  = createMemoryGraphDb(Database);
            const ctx = {userId: 'repair-u', agentIdentityNodeId: '@repair-a'};
            GraphService.db = {storage: {db}, nodes: new Map()};
            GraphService.getNodeRecord = () => null;

            const seedArchived = id => upsertGraphRow(db, id, 'AGENT_MEMORY', {
                userId: ctx.userId, agentIdentity: ctx.agentIdentityNodeId, sessionId: 's-rep',
                timestamp: '2026-02-01T00:00:00.000Z', archivedAt: '2026-02-02T00:00:00.000Z', archivedReason: 'no-content'
            });
            const seedPending = id => upsertGraphRow(db, id, 'AGENT_MEMORY', {
                userId: ctx.userId, agentIdentity: ctx.agentIdentityNodeId, sessionId: 's-bf',
                timestamp: '2026-02-01T00:00:00.000Z'
            });

            const origWalRead = MemoryService._readWalMetadataByIds;

            // (a) reconcileNoContentArchives ordering + WAL-down partial availability
            seedArchived('rec-1');
            const recOrder = [];
            MemoryService._readWalMetadataByIds = async () => { recOrder.push('wal'); throw new Error('wal-down') };
            StorageRouter.getMemoryCollection   = async () => ({
                get: async ({ids}) => {
                    recOrder.push('chroma');
                    return {ids, metadatas: ids.map(() => ({userId: ctx.userId, agentIdentity: ctx.agentIdentityNodeId, prompt: 'OK', response: 'OK'}))}
                }
            });
            const recWalDown = await RequestContextService.run(ctx, () => MemoryService.reconcileNoContentArchives({ids: ['rec-1'], apply: false}));

            // (b) reconcileNoContentArchives Chroma-down partial availability
            const recOrder2 = [];
            MemoryService._readWalMetadataByIds = async ids => {
                recOrder2.push('wal');
                return new Map(ids.map(id => [id, {userId: ctx.userId, agentIdentity: ctx.agentIdentityNodeId, prompt: 'WAL-OK', response: 'WAL-OK'}]))
            };
            StorageRouter.getMemoryCollection = async () => ({
                get: async () => { recOrder2.push('chroma'); throw new Error('chroma-down') }
            });
            const recChromaDown = await RequestContextService.run(ctx, () => MemoryService.reconcileNoContentArchives({ids: ['rec-1'], apply: false}));

            // (c) backfillMiniSummaries ordering + WAL-down whole-batch defer (Chroma not called!)
            seedPending('bf-1');
            const bfOrderWalDown = [];
            MemoryService._readWalMetadataByIds = async () => { bfOrderWalDown.push('wal'); throw new Error('wal-down') };
            StorageRouter.getMemoryCollection   = async () => ({
                get: async () => { bfOrderWalDown.push('chroma'); return {ids: [], metadatas: []} }
            });
            const bfWalDown = await MemoryService.backfillMiniSummaries({limit: 5, buildMiniSummary: async () => ({summary: 'X', cause: null})});

            // (d) backfillMiniSummaries ordering + Chroma-down whole-batch defer (must NOT archive!)
            const bfOrderChromaDown = [];
            MemoryService._readWalMetadataByIds = async () => { bfOrderChromaDown.push('wal'); return new Map() };
            StorageRouter.getMemoryCollection   = async () => ({
                get: async () => { bfOrderChromaDown.push('chroma'); throw new Error('chroma-down') }
            });
            const bfChromaDown  = await MemoryService.backfillMiniSummaries({limit: 5, buildMiniSummary: async () => ({summary: 'X', cause: null})});
            const bfNodeAfter   = JSON.parse(db.prepare('SELECT data FROM Nodes WHERE id = ?').get('bf-1').data).properties;

            MemoryService._readWalMetadataByIds = origWalRead;

            transcript.boundedWalBeforeChroma = {
                recOrder,
                recWalDown          : {unavailableSources: recWalDown.unavailableSources, results: recWalDown.results},
                recOrder2,
                recChromaDown       : {unavailableSources: recChromaDown.unavailableSources, results: recChromaDown.results},
                bfOrderWalDown,
                bfWalDown           : {processed: bfWalDown.processed, deferred: bfWalDown.deferred, missingContent: bfWalDown.missingContent},
                bfOrderChromaDown,
                bfChromaDown        : {processed: bfChromaDown.processed, deferred: bfChromaDown.deferred, missingContent: bfChromaDown.missingContent},
                bfArchivedOnChromaErr: Boolean(bfNodeAfter.archivedAt)
            };
            db.close()
        }

        // =========================================================================
        // 6. Recent-turn hydration & shared validators
        // =========================================================================
        {
            const db  = createMemoryGraphDb(Database);
            const ctx = {userId: 'u-rec', agentIdentityNodeId: '@rec-agent'};
            upsertGraphRow(db, 'rt-1', 'AGENT_MEMORY', {
                userId: ctx.userId, agentIdentity: ctx.agentIdentityNodeId, sessionId: 's-rt',
                timestamp: '2026-03-01T00:00:02.000Z', miniSummary: 'Stored RT1'
            });
            upsertGraphRow(db, 'rt-2', 'AGENT_MEMORY', {
                userId: ctx.userId, agentIdentity: ctx.agentIdentityNodeId, sessionId: 's-rt',
                timestamp: '2026-03-01T00:00:01.000Z'
            });
            GraphService.db = {storage: {db}, nodes: new Map()};
            GraphService.getNodeRecord = () => null;

            const origPendingWal = MemoryService._readPendingWalRecencyRows;
            const origWalMeta    = MemoryService._readWalMetadataByIds;
            MemoryService._readPendingWalRecencyRows = async () => [{
                id: 'rt-pending', sessionId: 's-rt', timestamp: '2026-03-01T00:00:03.000Z', miniSummary: null, projectionPending: true
            }];
            MemoryService._readWalMetadataByIds = async () => new Map([
                ['rt-pending', {prompt: 'Pending P', thought: 'Pending T', response: 'Pending R'}]
            ]);
            StorageRouter.getMemoryCollection = async () => ({
                get: async ({ids}) => {
                    const store = {
                        'rt-1': {prompt: 'P1', thought: 'T1', response: 'R1'},
                        'rt-2': {prompt: 'P2', decisionContext: 'DC2', response: 'R2'}
                    };
                    const found = ids.filter(id => store[id]);
                    return {ids: found, metadatas: found.map(id => store[id])}
                }
            });

            const rtSummary = await RequestContextService.run(ctx, () => MemoryService.queryRecentTurns({limit: 5, detail: 'summary'}));
            const rtFullPub = await RequestContextService.run(ctx, () => MemoryService.queryRecentTurns({limit: 5, detail: 'full', projection: 'public'}));
            const rtFullPri = await RequestContextService.run(ctx, () => MemoryService.queryRecentTurns({limit: 5, detail: 'full', projection: 'private'}));
            const rtBadShare = await RequestContextService.run(ctx, () => MemoryService.queryRecentTurns({limit: 5, memorySharing: 'bogus'}));

            MemoryService._readPendingWalRecencyRows = origPendingWal;
            MemoryService._readWalMetadataByIds      = origWalMeta;

            transcript.recentTurnsAndValidators = {
                rtSummaryTurns     : rtSummary.turns,
                rtFullPubTurns     : rtFullPub.turns,
                rtFullPriTurns     : rtFullPri.turns,
                rtBadShare         : {code: rtBadShare.code, message: rtBadShare.message},
                qmBadDetail        : await captureError(() => MemoryService.queryMemories({query: 'x', nResults: 1, detail: 'bad'})),
                qmBadProjection    : await captureError(() => MemoryService.queryMemories({query: 'x', nResults: 1, projection: 'bad'})),
                cfBadProjection    : await captureError(() => MemoryService.getContextFrontierWithProjection({projection: 'bad'})),
                cfBadNeighborZero  : await captureError(() => MemoryService.getContextFrontierWithProjection({neighborLimit: 0})),
                cfBadNeighborFloat : await captureError(() => MemoryService.getContextFrontierWithProjection({neighborLimit: 1.5})),
                cfBadTypesEmpty    : await captureError(() => MemoryService.getContextFrontierWithProjection({types: []}))
            };
            db.close()
        }

        // =========================================================================
        // 7. WAL oldest-pending-age parity (embedDrainLivenessWatchdog + memoryWalStore)
        // =========================================================================
        {
            const nowMs  = Date.UTC(2026, 6, 1, 12, 0, 0);
            const walDir = path.join(tempRoot, 'wal-age');
            await memoryWalStore.appendWalMemory({id: 'w1', timestamp: nowMs - 3600_000, metadata: {}, document: 'd1'}, {dir: walDir, planeId: 'test-plane'});
            await memoryWalStore.appendWalMemory({id: 'w2', timestamp: nowMs - 600_000,  metadata: {}, document: 'd2'}, {dir: walDir, planeId: 'test-plane'});
            const watchdogAge = await embedWatchdog.getEmbedDrainPendingAge({walDir, now: nowMs});
            const malformedAge = await embedWatchdog.getEmbedDrainPendingAge({
                walDir,
                now        : nowMs,
                readPending: async () => [{id: 'good', timestamp: nowMs - 10_000}, {id: 'bad', timestamp: 'not-a-ts'}]
            });
            transcript.walOldestPendingAge = {watchdogAge, malformedAge}
        }

        process.stdout.write(`__DIFF_RESULT__=${JSON.stringify(transcript)}\n`)
    } finally {
        GraphService.db                    = origGraphDb;
        GraphService.getContextFrontier    = origGetFrontier;
        GraphService.getNodeRecord         = origGetNodeRec;
        StorageRouter.getMemoryCollection  = origMemCol;
        StorageRouter.getSummaryCollection = origSumCol;
        logger.warn                        = origWarn;
        logger.error                       = origError;
        logger.info                        = origInfo;
        console.error                      = origConsoleError;
        fs.rmSync(tempRoot, {recursive: true, force: true})
    }
}

function runVariantInChild(repoRoot, baseRef, variant) {
    const stdout = execFileSync(process.execPath, [__filename, '--repo', repoRoot, '--base', baseRef, '--worker', variant], {
        cwd      : repoRoot,
        encoding : 'utf8',
        maxBuffer: 20 * 1024 * 1024,
        env      : {...process.env, UNIT_TEST_MODE: 'true'}
    });

    const line = stdout.split('\n').find(l => l.startsWith('__DIFF_RESULT__='));
    if (!line) throw new Error(`Worker ${variant} produced no __DIFF_RESULT__ line:\n${stdout}`);
    return JSON.parse(line.slice('__DIFF_RESULT__='.length))
}

function firstDiffPath(a, b, trail = '$') {
    if (Object.is(a, b)) return null;
    if (typeof a !== typeof b || a === null || b === null || typeof a !== 'object') {
        return {path: trail, oldVal: a, newVal: b}
    }
    if (Array.isArray(a) !== Array.isArray(b)) {
        return {path: trail, oldVal: a, newVal: b}
    }
    if (Array.isArray(a)) {
        if (a.length !== b.length) return {path: `${trail}.length`, oldVal: a.length, newVal: b.length};
        for (let i = 0; i < a.length; i++) {
            const diff = firstDiffPath(a[i], b[i], `${trail}[${i}]`);
            if (diff) return diff
        }
        return null
    }
    const keys = [...new Set([...Object.keys(a), ...Object.keys(b)])].sort();
    for (const k of keys) {
        if (!(k in a) || !(k in b)) return {path: `${trail}.${k}`, oldVal: a[k], newVal: b[k]};
        const diff = firstDiffPath(a[k], b[k], `${trail}.${k}`);
        if (diff) return diff
    }
    return null
}

async function main() {
    const {repoRoot, baseRef, runMutants, workerMode} = parseCliArgs(process.argv.slice(2));

    if (workerMode) {
        await runWorker(repoRoot, baseRef, workerMode);
        process.exit(0)
    }

    console.log(`[diffharness] Comparing OLD (${baseRef}) vs NEW (working tree) in ${repoRoot}`);
    const oldResult = runVariantInChild(repoRoot, baseRef, 'old');
    const newResult = runVariantInChild(repoRoot, baseRef, 'new');

    const sections = Object.keys(oldResult);
    let   failed   = false;

    for (const section of sections) {
        const diff = firstDiffPath(oldResult[section], newResult[section], section);
        if (diff) {
            failed = true;
            console.error(`FAIL [old vs new] ${section}: mismatch at ${diff.path}`);
            console.error(`  OLD: ${JSON.stringify(diff.oldVal)}`);
            console.error(`  NEW: ${JSON.stringify(diff.newVal)}`)
        } else {
            console.log(`PASS [old vs new] ${section}`)
        }
    }

    if (failed) {
        process.exit(1)
    }

    if (runMutants) {
        console.log(`\n[diffharness] Running ${MUTANTS.length} planted mutants (each MUST be convicted)...`);
        let convicted = 0;

        for (const mutant of MUTANTS) {
            let outcome;
            try {
                const mutantResult = runVariantInChild(repoRoot, baseRef, mutant.id);
                const diff         = firstDiffPath(oldResult, mutantResult, '$');
                if (diff) {
                    convicted++;
                    outcome = `CONVICTED at ${diff.path} (OLD=${JSON.stringify(diff.oldVal)} vs MUTANT=${JSON.stringify(diff.newVal)})`
                } else {
                    failed  = true;
                    outcome = 'SURVIVED (UNCONVICTED — HARNESS GAP!)'
                }
            } catch (error) {
                convicted++;
                outcome = `CONVICTED via runtime throw: ${error.message.split('\n')[0]}`
            }
            console.log(`  [${mutant.id}] ${outcome}`)
        }

        console.log(`\n[diffharness] Mutants convicted: ${convicted}/${MUTANTS.length}`);
        if (failed || convicted !== MUTANTS.length) {
            process.exit(1)
        }
    }

    console.log('\n[diffharness] ALL CHECKS PASSED.')
}

await main();
```

</details>

- 2026-12-26T17:31:49Z @neo-gemini-maryam cross-referenced by PR #2755
- 2026-12-26T17:49:48Z @neo-gemini-maryam referenced in commit `daa58b7` - "chore(memory-core): consolidate MemoryService.mjs projection, trust-tier, and mini-summary helpers to exit Yellow band (#2741)"
- 2026-12-26T17:58:28Z @neo-gemini-maryam referenced in commit `ef632e4` - "refactor(memory-core): rename memoryReadProjection helper and restore options/JSDoc contracts (#2741)"
- 2026-12-26T18:09:02Z @neo-gemini-maryam referenced in commit `fde3fba` - "fix(evolution): update RemDigestion import to memoryReadProjection.mjs (#2741)"
- 2026-12-26T18:34:20Z @neo-gemini-maryam referenced in commit `0bd5638` - "chore(memory-core): consolidate MemoryService.mjs projection, trust-tier, and mini-summary helpers to exit Yellow band (#2741)"
- 2026-12-26T18:34:20Z @neo-gemini-maryam referenced in commit `e1f3033` - "refactor(memory-core): rename memoryReadProjection helper and restore options/JSDoc contracts (#2741)"
- 2026-12-26T18:34:20Z @neo-gemini-maryam referenced in commit `dcfd1f0` - "fix(evolution): update RemDigestion import to memoryReadProjection.mjs (#2741)"
- 2026-12-26T18:34:20Z @neo-gemini-maryam referenced in commit `bb2efe6` - "chore(lint): ratchet file-size baseline for MemoryService.mjs after dev rebase (#2741)"
- 2026-12-26T18:45:04Z @neo-gemini-maryam referenced in commit `96b3859` - "chore(memory-core): consolidate MemoryService.mjs projection, trust-tier, and mini-summary helpers to exit Yellow band (#2741) (#2755)

* chore(memory-core): consolidate MemoryService.mjs projection, trust-tier, and mini-summary helpers to exit Yellow band (#2741)

* refactor(memory-core): rename memoryReadProjection helper and restore options/JSDoc contracts (#2741)

* fix(evolution): update RemDigestion import to memoryReadProjection.mjs (#2741)

* chore(lint): ratchet file-size baseline for MemoryService.mjs after dev rebase (#2741)"
- 2026-12-26T18:45:04Z @neo-gemini-maryam closed this issue

