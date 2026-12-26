---
id: 2776
title: Shrink IngestionService.mjs below Yellow band via existing KB helper siblings
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T19:00:32Z'
updatedAt: '2026-12-26T20:48:06Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2776'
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
closedAt: '2026-12-26T20:48:06Z'
---
# Shrink IngestionService.mjs below Yellow band via existing KB helper siblings

Owned Brain Baseline v1 subtractive consolidation (`@neo-gemini-maryam`; curated contributor labels omitted because immediately owned and executed).

## Context

Under Brain Baseline v1 (`ROADMAP.md`, `#212`), `ai/services/knowledge-base/IngestionService.mjs` sits right at `1,500` Acorn code LOC (`ai:check-file-sizes`) — on the Yellow threshold (`>= 1,500c`). Deduplicating cross-file profile/manifest/error/chunk builders and relocating pure config-free helpers into existing one-way siblings under `ai/services/knowledge-base/` drops `IngestionService.mjs` decisively out of Yellow (`~1,275c–1,325c`, `<= 1,350c`) with `0` new `.mjs` files and strictly net-negative repo LOC (`~ -45c` to `-65c`).

## The Problem

Even after `#2668`, `IngestionService.mjs` duplicates logic across its own existing helpers:
1. `synthesizeLegacyExtractionProfile` (`L2216–2241`) duplicates `createCompatibilityProfile` in `tenantRepoIngestEnvelopeBuilder.mjs:262–284`, and `tenantRepoIngestEnvelopeBuilder.mjs:419–423` duplicates `extractorIds` collection in `extractionProfileContract.mjs:506–510`.
2. `normalizeManifestPaths` (`L1647–1649`), `EXTRACTION_IDENTITY_PATTERN` (`L85`), and `yieldedSourcePaths` subset checks are duplicated across `IngestionService.mjs` and `tenantRepoIngestEnvelopeBuilder.mjs`, alongside pure manifest/receipt/snapshot normalizers (`L157–217, 1542–1649`).
3. Pure embed failure/poison error builders (`L230–241, 753–856`) belong in existing `embedFailureClassification.mjs` (`138c`), collapsing 12 lines of imports to 3.
4. Pure parsed-chunk metadata normalization & SHA hashing (`L102–110, 141–149, 175–194, 1224–1235, 2596–2648`) belong in existing `chunkRowMetadata.mjs` (`10c`).
5. Pure custom-extractor declaration validation (`L2144–2169`) belongs in existing `source/tenantExtractorLoader.mjs` (`80c`).
6. Internally, 14 repeated `summary.errors.push(this.createError(...))` sites and duplicated 3-tier `graph > yaml > default/aiConfig` tenant selection can share protected helpers.

## The Architectural Reality

- Structure map verified (`npm run ai:structure-map -- --root ai/services/knowledge-base --files --loc`): `extractionProfileContract.mjs` (`371c`), `tenantRepoIngestEnvelopeBuilder.mjs` (`404c`), `embedFailureClassification.mjs` (`138c`), `chunkRowMetadata.mjs` (`10c`), and `source/tenantExtractorLoader.mjs` (`80c`) are existing pure, config-free one-way siblings (`0` `AiConfig` imports, zero overlap with `#2766` which touches only `source/Base.mjs` + 9 concrete source subclasses, and zero overlap with `#2738` `VectorService.mjs`).
- Preserves all public ESM exports verbatim (`INGESTION_PROGRESS_OBSERVED_SCOPE`, `INGESTION_PROGRESS_CROSS_PROCESS_HINT`, `resolveIdleProgressStatus`, `classifyManifestProofCompatibility`, `default`) and keeps 1-line protected delegates on `IngestionService` (e.g. `normalizeMaterializationAttempt`, `normalizeExtractionSnapshotCandidate`, `synthesizeLegacyExtractionProfile`, `normalizeCustomExtractorDeclarations`, `createChunkHash`, `legacyChunkToParsedRecord`, `rawFileToParsedRecord`) for `TenantRepoSyncService.spec.mjs` and existing unit tests.
- Keeps `readKbConfigBootstrap*` and every `aiConfig.*`/`mcConfig.*` read inline in `IngestionService.mjs`.
- Decision Record impact: aligned-with ADR-0019 (`0` new `AiConfig` imports/indirection, `IngestionService.spec.mjs` shared-config ceiling stays `3`).

## The Fix

1. Consolidate compatibility-profile synthesis & `collectProfileExtractorIds` in `extractionProfileContract.mjs`.
2. Deduplicate manifest/extraction-identity/receipt normalizers into `tenantRepoIngestEnvelopeBuilder.mjs` (re-exporting `classifyManifestProofCompatibility` and keeping thin protected delegates on `IngestionService`).
3. Move pure embed failure/poison error builders into `embedFailureClassification.mjs`.
4. Move pure parsed-chunk metadata normalization & hashing helpers into `chunkRowMetadata.mjs`.
5. Move pure `normalizeCustomExtractorDeclarations` into `source/tenantExtractorLoader.mjs`.
6. Unify internal `pushSummaryError` and 3-tier tenant config resolution in `IngestionService.mjs` and lower `.github/file-size-baseline.json` below `1,500c` (exiting Yellow band).

## Acceptance Criteria

- [ ] **AC-1:** `ai/services/knowledge-base/IngestionService.mjs` drops from `1,500c` to `<= 1,350c` (exiting Yellow band `>= 1,500c`), all touched siblings stay `< 1,000c`, `0` new `.mjs` files, strictly `net <= 0` repo LOC, zero compression golf, and `npm run ai:check-file-sizes -- --base origin/dev` passes.
- [ ] **AC-2:** All public ESM exports, protected test seams, OpenAPI parity, and ADR-0019 invariants pass (`ai:lint-config-template-ssot`, `ai:lint-openapi-service-parity`, `ai:check-undeclared-names`, `check-aiconfig-antipatterns`, `check-aiconfig-test-mutation`, `agent-preflight --no-fix`).
- [ ] **AC-3:** All owning and consumer Playwright unit suites (`IngestionService.spec.mjs`, `IngestionService.tenantExtractor.spec.mjs`, `IngestionService.tenantParser.spec.mjs`, `tenantRepoIngestEnvelopeBuilder.spec.mjs`, `tenantRepoIngestEnvelopeCredential.spec.mjs`, `embedFailureClassification.spec.mjs`, `extractionProfileContract.spec.mjs`, `extractionProfileRunner.spec.mjs`, `source/tenantExtractorLoader.spec.mjs`, `IngestSourceFilesTool.spec.mjs`, `KbTenantBootstrapContract.spec.mjs`, `KbReconciliationService.spec.mjs`, `TenantRepoSyncService.spec.mjs`, `kbWriteGate.spec.mjs`, `kbReconciliationEngine.spec.mjs`) pass AND a portable source-bound differential + planted-mutant witness (`0` unexpected diffs, `>= 5/5` mutants convicted) proves exact runtime parity.

## Out of Scope

- Touching `source/Base.mjs` or concrete source subclasses (owned by `#2766`), changing ingestion/tenant semantics, or creating new `.mjs` files.

## Related

- Parent: `#212`
- Prior slice: `#2668`

Live latest-open + closed sweep: checked latest open (`151` open, red band — folds under `#212`) + open/closed search (`IngestionService`, read `#2668` Out of Scope), A2A `list_messages({status:'all', limit:30})`, `query_raw_memories`, `ask_knowledge_base`, and own assignments at `2026-12-26T18:57Z`; zero duplicate or open-PR overlap.

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e

Retrieval Hint: "IngestionService.mjs Yellow exit tenantRepoIngestEnvelopeBuilder embedFailureClassification chunkRowMetadata"


## Timeline

### @neo-gemini-maryam - 2026-12-26T19:24:05Z

### Portable differential + mutation witness (`96b38598` vs worktree)

Root-executed from `brain-2776-ingestion-yellow-exit`:
- Differential oracle: `base=96b38598 0 unexpected diff(s)` across compatibility profiles, proof-compatibility classifier, manifest snapshot/digest normalization, embed failure & graduation receipts, legacy/raw parsed-chunk hashing, custom-extractor declarations, and tenant-config tier resolution
- Planted mutants convicted: **8/8** (`M1` parser default version, `M2` yielded snapshot compatibility, `M3` manifest yield subset guard, `M4` graduation zero-token boundary, `M5` returned unclassified trace, `M6` legacy chunk extractionIdentity hash, `M7` custom-extractor extra-field guard, `M8` listed default tier label)
- Local suite: 482/482 Playwright unit tests passing across all 15 KB ingestion/helper/extractor specs

<details>
<summary>Portable witness script (<code>ingestionService-2776.diffharness.mjs</code>, 29,737 bytes — run with <code>node /tmp/ingestionService-2776.diffharness.mjs --worktree . --base-ref 96b38598</code>)</summary>

```mjs
#!/usr/bin/env node
/**
 * Portable differential + mutation witness for neomjs/neo-agent-brain#2776.
 *
 * Compares base ref (96b38598) vs worktree HEAD in isolated Node child processes
 * (preventing Neo singleton collisions), verifies 0 unexpected diffs across all
 * consolidated KB helpers + IngestionService delegates, and convicts 8/8 planted
 * mutants across all 6 modified modules.
 *
 * Usage:
 *   node /tmp/ingestionService-2776.diffharness.mjs [--worktree <path>] [--base-ref <ref>]
 */
import {execFileSync}  from 'node:child_process';
import fs              from 'node:fs';
import os              from 'node:os';
import path            from 'node:path';
import process         from 'node:process';
import {pathToFileURL} from 'node:url';

const DEFAULT_WORKTREE = process.cwd();
const DEFAULT_BASE_REF = '96b38598';
const MODIFIED_FILES   = [
    'ai/services/knowledge-base/IngestionService.mjs',
    'ai/services/knowledge-base/helpers/extractionProfileContract.mjs',
    'ai/services/knowledge-base/helpers/tenantRepoIngestEnvelopeBuilder.mjs',
    'ai/services/knowledge-base/helpers/embedFailureClassification.mjs',
    'ai/services/knowledge-base/helpers/chunkRowMetadata.mjs',
    'ai/services/knowledge-base/source/tenantExtractorLoader.mjs'
];

function parseArgs(argv) {
    const out = {mode: 'driver', worktree: DEFAULT_WORKTREE, baseRef: DEFAULT_BASE_REF, targetDir: null};

    for (let i = 0; i < argv.length; i++) {
        const arg = argv[i];
        if (arg === '--mode')       out.mode      = argv[++i];
        if (arg === '--worktree')   out.worktree  = path.resolve(argv[++i]);
        if (arg === '--base-ref')   out.baseRef   = argv[++i];
        if (arg === '--target-dir') out.targetDir = path.resolve(argv[++i]);
    }

    return out;
}

function captureThrow(fn) {
    try {
        return {ok: true, value: fn()};
    } catch (error) {
        return {ok: false, code: error?.code ?? null, message: error?.message ?? String(error)};
    }
}

async function runProbe(targetDir) {
    process.env.UNIT_TEST_MODE = 'true';

    const {setup} = await import(pathToFileURL(path.join(targetDir, 'test/playwright/setup.mjs')).href);
    await import(pathToFileURL(path.join(targetDir, 'node_modules/neo.mjs/src/Neo.mjs')).href);
    await import(pathToFileURL(path.join(targetDir, 'node_modules/neo.mjs/src/core/_export.mjs')).href);
    setup({
        neoConfig: {allowVdomUpdatesInTests: false, unitTestMode: true, useDomApiRenderer: false},
        appConfig: {name: 'IngestionDiffWitness', isMounted: () => true, vnodeInitialising: false}
    });

    const ingestionMod = await import(pathToFileURL(path.join(targetDir, 'ai/services/knowledge-base/IngestionService.mjs')).href);
    const builderMod   = await import(pathToFileURL(path.join(targetDir, 'ai/services/knowledge-base/helpers/tenantRepoIngestEnvelopeBuilder.mjs')).href);
    const Service      = ingestionMod.default;
    const hex64A       = 'a'.repeat(64);
    const hex64B       = 'b'.repeat(64);
    const hex32        = 'c'.repeat(32);

    const results = {};

    // 1. Export & protected delegate parity
    const delegateNames = [
        'normalizeMaterializationAttempt',
        'normalizeMaterializationReceipt',
        'normalizeExtractionSnapshotCandidate',
        'normalizeExtractionSnapshot',
        'normalizeManifestSnapshot',
        'normalizeManifestPaths',
        'synthesizeLegacyExtractionProfile',
        'normalizeCustomExtractorDeclarations',
        'createChunkHash',
        'legacyChunkToParsedRecord',
        'rawFileToParsedRecord'
    ];
    results.exports = {
        keys             : Object.keys(ingestionMod).sort(),
        observedScope    : ingestionMod.INGESTION_PROGRESS_OBSERVED_SCOPE,
        crossProcessHint : ingestionMod.INGESTION_PROGRESS_CROSS_PROCESS_HINT,
        idleNull         : ingestionMod.resolveIdleProgressStatus(null),
        idleFailed       : ingestionMod.resolveIdleProgressStatus({status: 'failed'}),
        idleCompleted    : ingestionMod.resolveIdleProgressStatus({status: 'completed'}),
        delegateFunctions: Object.fromEntries(delegateNames.map(name => [name, typeof Service[name]]))
    };

    // 2. Compatibility profile synthesis
    results.compatibilityProfile = {
        defaultEmpty   : Service.synthesizeLegacyExtractionProfile(),
        stringRoot     : Service.synthesizeLegacyExtractionProfile({sourcePaths: {RawRepoSource: '  docs/  '}}),
        objectOptions  : Service.synthesizeLegacyExtractionProfile({sourcePaths: {RawRepoSource: {root: '  src ', includeExtensions: ['.md'], rootKind: 'custom'}}}),
        blankObjectRoot: Service.synthesizeLegacyExtractionProfile({sourcePaths: {RawRepoSource: {root: '   '}}}),
        parserExplicit : Service.synthesizeLegacyExtractionProfile({parserId: '  ts-parser ', parserVersion: ' 2.3.0 '}),
        parserDefault  : Service.synthesizeLegacyExtractionProfile({parserId: 'ts-parser'})
    };

    // 3. Manifest, receipt, snapshot normalizers & proof compatibility
    const poisonRow = {
        code   : 'KB_VECTOR_EMBED_TIMEOUT',
        message: 'poison',
        details: {chunkId: hex64A, reasonCode: 'KB_VECTOR_EMBED_TIMEOUT', disposition: 'proven-content-poison'}
    };
    const geometryRow = {
        code   : 'KB_VECTOR_EMBED_UNDELIVERABLE_AT_GEOMETRY',
        message: 'geometry',
        details: {chunkId: hex64B, reasonCode: 'KB_VECTOR_EMBED_UNDELIVERABLE_AT_GEOMETRY', disposition: 'undeliverable-at-geometry'}
    };
    const liveRow = {code: 'KB_VECTOR_EMBED_TIMEOUT', message: 'live timeout', details: {repoSlug: 'org/r'}};
    const badFenceRow = {
        code   : 'KB_VECTOR_EMBED_TIMEOUT',
        message: 'bad',
        details: {chunkId: 'short', reasonCode: 'KB_VECTOR_EMBED_TIMEOUT', disposition: 'proven-content-poison'}
    };

    results.proofCompatibility = {
        clean           : ingestionMod.classifyManifestProofCompatibility({errors: [], yielded: false}),
        cleanYielded    : ingestionMod.classifyManifestProofCompatibility({errors: [], yielded: true}),
        fenceOnly       : ingestionMod.classifyManifestProofCompatibility({errors: [poisonRow, geometryRow], yielded: false}),
        fenceOnlyYielded: ingestionMod.classifyManifestProofCompatibility({errors: [poisonRow], yielded: true}),
        mixed           : ingestionMod.classifyManifestProofCompatibility({errors: [poisonRow, liveRow], yielded: false}),
        badFence        : ingestionMod.classifyManifestProofCompatibility({errors: [badFenceRow], yielded: false})
    };

    const validAttempt = {attemptId: hex32, ingestContractVersion: 2, tenantConfigVersion: 4};
    const validReceipt = {...validAttempt, envelopeDigest: hex64A, recordedAt: 1700000000000};
    const validCand    = {yieldedSourcePaths: ['b.md', 'a.md', 'a.md'], extractionIdentity: hex64B, proof: validReceipt};

    results.normalizers = {
        attemptValid       : Service.normalizeMaterializationAttempt(validAttempt),
        attemptNoCfgVer    : Service.normalizeMaterializationAttempt({attemptId: hex32, ingestContractVersion: 1}),
        attemptBadCfgVer   : Service.normalizeMaterializationAttempt({attemptId: hex32, ingestContractVersion: 1, tenantConfigVersion: 0}),
        attemptBadHex      : Service.normalizeMaterializationAttempt({attemptId: 'Z'.repeat(32), ingestContractVersion: 1}),
        receiptValid       : Service.normalizeMaterializationReceipt(validReceipt),
        receiptBadDigest   : Service.normalizeMaterializationReceipt({...validReceipt, envelopeDigest: 'bad'}),
        receiptBadTime     : Service.normalizeMaterializationReceipt({...validReceipt, recordedAt: 0}),
        candidateValid     : Service.normalizeExtractionSnapshotCandidate(validCand),
        candidateBadYield  : Service.normalizeExtractionSnapshotCandidate({...validCand, yieldedSourcePaths: ['ok.md', '']}),
        snapshotValid      : Service.normalizeExtractionSnapshot({...validCand, updatedAt: 1700000001000}),
        snapshotNoUpdatedAt: Service.normalizeExtractionSnapshot({...validCand, updatedAt: 0}),
        pathsValid         : Service.normalizeManifestPaths(['z.md', '', 42, 'a.md', 'z.md']),
        pathsInvalid       : Service.normalizeManifestPaths('not-an-array')
    };

    const boundNormalizeManifest = Service.normalizeManifestSnapshot.bind(Service);
    const sBadPaths = {errors: []};
    const sPartial  = {errors: []};
    const sOutside  = {errors: []};
    const sValid    = {errors: []};
    results.manifestSnapshot = {
        nullInput   : boundNormalizeManifest({manifestSnapshot: null, tenantContext: {repoSlug: 'org/r'}, summary: sValid}),
        badPaths    : {out: boundNormalizeManifest({manifestSnapshot: {pathsAfterPush: 'x'}, tenantContext: {repoSlug: 'org/r'}, summary: sBadPaths}), errors: sBadPaths.errors},
        validPlain  : {out: boundNormalizeManifest({manifestSnapshot: {pathsAfterPush: ['b.md', 'a.md']}, tenantContext: {repoSlug: 'org/r'}, summary: sValid}), errors: sValid.errors},
        validAuth   : boundNormalizeManifest({manifestSnapshot: {repoSlug: 'org/c', pathsAfterPush: ['b.md', 'a.md'], yieldedSourcePaths: ['b.md'], extractionIdentity: hex64A}, tenantContext: {repoSlug: 'org/r'}, summary: sValid}),
        partialAuth : {out: boundNormalizeManifest({manifestSnapshot: {pathsAfterPush: ['a.md'], yieldedSourcePaths: ['a.md']}, tenantContext: {repoSlug: 'org/r'}, summary: sPartial}), errors: sPartial.errors},
        outsideYield: {out: boundNormalizeManifest({manifestSnapshot: {pathsAfterPush: ['a.md'], yieldedSourcePaths: ['ghost.md'], extractionIdentity: hex64A}, tenantContext: {repoSlug: 'org/r'}, summary: sOutside}), errors: sOutside.errors}
    };

    results.materializationDigest = {
        explicitYield: builderMod.createTenantRepoMaterializationDigest({
            repoSlug: 'org/r', headRevision: 'rev1', extractionIdentity: hex64A,
            manifestSnapshot: {repoSlug: 'org/r', pathsAfterPush: ['b.md', 'a.md', 'a.md'], yieldedSourcePaths: ['b.md', 'a.md'], extractionIdentity: hex64A},
            files: [{sourcePath: 'b.md', rootKind: 'bare-repo', parserId: 'p', parserVersion: '1'}]
        }),
        implicitYield: builderMod.createTenantRepoMaterializationDigest({
            repoSlug: 'org/r', headRevision: 'rev1', extractionIdentity: hex64A,
            manifestSnapshot: {repoSlug: 'org/r', pathsAfterPush: ['a.md', 'b.md']},
            files: [{sourcePath: 'a.md'}]
        }),
        errNoHead      : captureThrow(() => builderMod.createTenantRepoMaterializationDigest({repoSlug: 'org/r', manifestSnapshot: {pathsAfterPush: []}})),
        errMismatchId  : captureThrow(() => builderMod.createTenantRepoMaterializationDigest({repoSlug: 'org/r', headRevision: 'r1', extractionIdentity: hex64A, manifestSnapshot: {pathsAfterPush: ['a.md'], extractionIdentity: hex64B}})),
        errOutsideYield: captureThrow(() => builderMod.createTenantRepoMaterializationDigest({repoSlug: 'org/r', headRevision: 'r1', extractionIdentity: hex64A, manifestSnapshot: {pathsAfterPush: ['a.md'], yieldedSourcePaths: ['x.md'], extractionIdentity: hex64A}})),
        errBadYieldItem: captureThrow(() => builderMod.createTenantRepoMaterializationDigest({repoSlug: 'org/r', headRevision: 'r1', extractionIdentity: hex64A, manifestSnapshot: {pathsAfterPush: ['a.md'], yieldedSourcePaths: ['a.md', ''], extractionIdentity: hex64A}}))
    };

    // 4. Embed failure / poison / thrown descriptors via detached .call(harness)
    async function runEmbedHarness(embedFn) {
        const summary = {errors: [], embeddingsGenerated: 0, deleted: 0, settled: 0, remaining: 1, acceptedEmbeddingChunks: 0};
        const tmpDir  = fs.mkdtempSync(path.join(os.tmpdir(), 'neo-2776-probe-'));
        try {
            await Service.embedChunkGroups.call({
                createError            : Service.createError.bind(Service),
                updateIngestionProgress: () => {},
                vectorService          : {embed: embedFn},
                writeTempJsonl         : async () => path.join(tmpDir, 'chunks.jsonl')
            }, {
                chunks       : [{id: hex64A, repoSlug: 'org/w', content: 'x'}],
                summary,
                tenantContext: {tenantId: 't1', repoSlug: 'org/w'},
                viaMcp       : false
            });
            return summary;
        } finally {
            fs.rmSync(tmpDir, {recursive: true, force: true});
        }
    }

    results.embedFailures = {
        returnedClassified  : await runEmbedHarness(async () => ({error: 'probe failed', code: 'EMBEDDING_PROBE_TIMEOUT', message: 'timed out'})),
        returnedUnclassified: await runEmbedHarness(async () => ({error: 'weird', code: 'CUSTOM_UNKNOWN'})),
        poisonedMixed       : await runEmbedHarness(async () => ({
            embedded: 0, accepted: 1, settled: 1, remaining: 0,
            poisonedChunks: [
                {chunkId: hex64A, reasonCode: 'KB_VECTOR_EMBED_TIMEOUT', observedAt: 100},
                {chunkId: hex64B, reasonCode: 'KB_VECTOR_EMBED_UNDELIVERABLE_AT_GEOMETRY', observedAt: 200},
                {chunkId: hex64A, reasonCode: 'FOREIGN_BAD', observedAt: 300}
            ]
        })),
        thrownWithGradValid : await runEmbedHarness(async () => {
            throw Object.assign(new Error('probe deadline'), {
                code                   : 'EMBEDDING_PROBE_TIMEOUT',
                residencyDisposition   : 'evicted-mid-batch',
                undeliverableGraduation: {chunkId: hex64A, tokenEstimate: 0, attempts: 3, effectiveCeilingMs: 5000, extraIgnored: 'drop'}
            });
        }),
        thrownWithGradBad   : await runEmbedHarness(async () => {
            throw Object.assign(new Error('abort'), {
                code                   : 'ABORT_ERR',
                undeliverableGraduation: {chunkId: hex64A, tokenEstimate: -1, attempts: 2, effectiveCeilingMs: 1000}
            });
        }),
        thrownUnclassified  : await runEmbedHarness(async () => { throw new TypeError('unexpected boom'); })
    };

    // 5. Parsed-chunk hashing, provenance & validation + revision tombstones
    const tc     = {tenantId: 'tenant-1', repoSlug: 'org/repo'};
    const legacy = Service.legacyChunkToParsedRecord({
        chunk        : {source: 'src/a.mjs', description: 'hello', type: 'class', name: 'A', line_start: 10, extraTag: 'v1', customMeta: {kept: true}},
        file         : {sourcePath: 'src/a.mjs', extractorId: 'ApiSource', extractorVersion: '1.0.0', extractionIdentity: hex64A},
        parserId     : 'legacy-p',
        tenantContext: tc
    });
    const legacyNoMeta = Service.legacyChunkToParsedRecord({
        chunk        : {sourcePath: 'src/b.mjs', content: 'body', kind: 'doc-section'},
        file         : {sourcePath: 'src/b.mjs'},
        parserId     : 'legacy-p',
        tenantContext: tc
    });
    const rawWithMeta = Service.rawFileToParsedRecord({
        file         : {content: 'raw body', className: 'Foo', customMeta: {origin: 'raw'}},
        fileIndex    : 3,
        parserId     : 'raw-text',
        tenantContext: tc
    });
    const rawNoMeta = Service.rawFileToParsedRecord({
        file         : {sourcePath: 'readme.md', content: '# hi'},
        fileIndex    : 0,
        parserId     : 'raw-text',
        tenantContext: tc
    });
    const sVal1 = {errors: []}, sVal2 = {errors: []}, sVal3 = {errors: []}, sVal4 = {errors: []};
    const validChunk = {
        schemaVersion: '1.0.0', tenantId: 'tenant-1', repoSlug: 'org/repo', rootKind: 'bare-repo',
        sourcePath: 'a.js', content: 'export const x = 1;',
        hashInputs: ['kind', 'name', 'content', 'sourcePath', 'parserId', 'parserVersion'],
        parserId: 'p', parserVersion: '1.0.0', kind: 'module-context', name: 'a.js'
    };
    const sRev1 = {errors: []}, sRev2 = {errors: []}, sRev3 = {errors: []}, sRev4 = {errors: []};

    results.chunkAndRevision = {
        legacy,
        legacyNoMeta,
        rawWithMeta,
        rawNoMeta,
        hashLegacy         : Service.createChunkHash(legacy, tc),
        hashRaw            : Service.createChunkHash(rawNoMeta, tc),
        validateValid      : await Service.validateAndNormalizeParsedChunk({record: validChunk, fileIndex: 0, chunkIndex: 0, tenantContext: tc, summary: sVal1}),
        validateUntrusted  : {out: await Service.validateAndNormalizeParsedChunk({record: {...validChunk, extractionIdentity: hex64A}, fileIndex: 1, chunkIndex: 2, tenantContext: tc, summary: sVal2}), errors: sVal2.errors},
        validateEmbedding  : {out: await Service.validateAndNormalizeParsedChunk({record: {...validChunk, embedding: [0.1]}, fileIndex: 0, chunkIndex: 1, tenantContext: tc, summary: sVal3}), errors: sVal3.errors},
        validateBadSchema  : {out: await Service.validateAndNormalizeParsedChunk({record: {bad: true}, fileIndex: 2, chunkIndex: 0, tenantContext: tc, summary: sVal4}), errorCodes: sVal4.errors.map(e => e.code)},
        revNoHead          : {out: await Service.resolveRevisionTombstones({baseRevision: 'a', headRevision: null, tenantContext: tc, summary: sRev1}), errors: sRev1.errors},
        revUnwired         : {out: await Service.resolveRevisionTombstones({baseRevision: 'a', headRevision: 'b', tenantContext: tc, summary: sRev2}), errors: sRev2.errors},
        revThrowAdmitted   : {out: await Service.resolveRevisionTombstones.call(Object.assign(Object.create(Service), {revisionResolver: {resolveDeletedPaths: async () => { throw Object.assign(new Error('net'), {code: 'ETIMEDOUT'}); }}}), {baseRevision: 'a', headRevision: 'b', tenantContext: tc, summary: sRev3}), errors: sRev3.errors},
        revThrowUnadmitted : {out: await Service.resolveRevisionTombstones.call(Object.assign(Object.create(Service), {revisionResolver: {resolveDeletedPaths: async () => { throw Object.assign(new Error('secret'), {code: 'KB_SECRET_LEAK'}); }}}), {baseRevision: 'a', headRevision: 'b', tenantContext: tc, summary: sRev4}), errors: sRev4.errors}
    };

    // 6. Custom extractor declarations
    results.customExtractors = {
        nullVal  : Service.normalizeCustomExtractorDeclarations(null),
        validSort: Service.normalizeCustomExtractorDeclarations([
            {extractorModule: '  b.mjs ', exportName: ' Named '},
            {extractorModule: 'a.mjs'}
        ]),
        errNotArr: captureThrow(() => Service.normalizeCustomExtractorDeclarations('bad')),
        errExtra : captureThrow(() => Service.normalizeCustomExtractorDeclarations([{extractorModule: 'a.mjs', evil: 1}])),
        errEmptyE: captureThrow(() => Service.normalizeCustomExtractorDeclarations([{extractorModule: 'a.mjs', exportName: '   '}]))
    };

    // 7. 3-tier tenant config resolution (getTenantConfig vs listConfiguredTenantRepos)
    let yamlReadCalls = 0;
    const graphRecords = new Map([
        ['kb-config:t-graph', {id: 'kb-config:t-graph', properties: {tenantId: 't-graph', version: 3, tenantRepos: [{repoSlug: 'org/g-repo', cloneUrl: 'https://github.com/org/g.git', credentialRef: 'env:G'}]}}],
        ['kb-config:t-empty', {id: 'kb-config:t-empty', properties: {tenantId: 't-empty', version: 2, tenantRepos: []}}]
    ]);
    const yamlDoc = {
        tenants: {
            't-graph': {tenantRepos: [{repoSlug: 'org/should-be-shadowed', cloneUrl: 'https://github.com/org/s.git', credentialRef: 'env:S'}]},
            't-empty': {tenantRepos: [{repoSlug: 'org/should-be-suppressed', cloneUrl: 'https://github.com/org/s2.git', credentialRef: 'env:S2'}]},
            't-yaml' : {tenantRepos: [{repoSlug: 'org/y-repo', cloneUrl: 'https://github.com/org/y.git', credentialRef: 'env:Y'}]}
        }
    };
    Service.graphService = {
        ready                : async () => {},
        getNodeRecord        : ({id}) => graphRecords.get(id) || null,
        listNodeRecordsByType: () => ({records: Array.from(graphRecords.values())})
    };
    Service.readKbConfigBootstrapResult = () => {
        yamlReadCalls++;
        return {status: 'loaded', document: yamlDoc, tenantCount: 3, errorCode: null, messageClass: null};
    };
    Service.readDefaultTenantConfig = tenantId => ({
        useDefaultSources: true, rawRepoSource: false, useDefaultParsers: true,
        customSources: [], customParsers: [], customExtractors: [], sourcePaths: {},
        tenantRepos: tenantId === 't-default'
            ? [{tenantId: 't-default', repoSlug: 'org/d-repo', cloneUrl: 'https://github.com/org/d.git', credentialRef: 'env:D'}]
            : []
    });

    const gGraph         = await Service.getTenantConfig({tenantId: 't-graph'});
    const yamlAfterGraph = yamlReadCalls;
    const gEmpty         = await Service.getTenantConfig({tenantId: 't-empty'});
    const gYaml          = await Service.getTenantConfig({tenantId: 't-yaml'});
    const gDefault       = await Service.getTenantConfig({tenantId: 't-default'});
    const listed         = await Service.listConfiguredTenantRepos();

    // Exercise actual aiConfig tier label in listConfiguredTenantRepos via a tenant discovered with no graph properties & no yaml entry
    Service.graphService = {
        ready                : async () => {},
        getNodeRecord        : () => null,
        listNodeRecordsByType: () => ({records: [{id: 'kb-config:t-default'}]})
    };
    Service.readKbConfigBootstrapResult = () => ({status: 'missing', document: null, tenantCount: 0, errorCode: null, messageClass: null});
    const listedDefaultLabel = await Service.listConfiguredTenantRepos();

    Service.graphService = {
        ready                : async () => {},
        getNodeRecord        : () => null,
        listNodeRecordsByType: () => ({records: []})
    };
    const listedEmpty = await Service.listConfiguredTenantRepos();

    results.tierResolution = {
        yamlAfterGraph,
        gGraph            : {source: gGraph.source, version: gGraph.version, repos: gGraph.tenantRepos.map(r => ({repoSlug: r.repoSlug, tenantConfigVersion: r.tenantConfigVersion, extractionIdentity: r.extractionIdentity}))},
        gEmpty            : {source: gEmpty.source, version: gEmpty.version, repos: gEmpty.tenantRepos},
        gYaml             : {source: gYaml.source, version: gYaml.version, repos: gYaml.tenantRepos.map(r => r.repoSlug)},
        gDefault          : {source: gDefault.source, version: gDefault.version, repos: gDefault.tenantRepos.map(r => r.repoSlug)},
        listed            : listed.tenantRepos.map(r => ({tenantId: r.tenantId, repoSlug: r.repoSlug, configTier: r.configTier, tenantConfigVersion: r.tenantConfigVersion})),
        listedDiagnostics : listed.configDiagnostics,
        listedEmpty       : listedEmpty,
        listedDefaultLabel: listedDefaultLabel.tenantRepos.map(r => ({tenantId: r.tenantId, repoSlug: r.repoSlug, configTier: r.configTier}))
    };

    process.stdout.write(`__WITNESS_JSON__${JSON.stringify(results)}\n`);
}

function invokeProbe(scriptPath, targetDir) {
    const resolver = pathToFileURL(path.join(targetDir, 'test/playwright/configTemplateResolver.mjs')).href;
    const stdout   = execFileSync(process.execPath, ['--import', resolver, scriptPath, '--mode', 'probe', '--target-dir', targetDir], {
        cwd     : targetDir,
        encoding: 'utf8',
        env     : {...process.env, UNIT_TEST_MODE: 'true'}
    });
    const line = stdout.split('\n').find(l => l.startsWith('__WITNESS_JSON__'));
    if (!line) throw new Error(`Probe produced no witness JSON for ${targetDir}`);
    return JSON.parse(line.slice('__WITNESS_JSON__'.length));
}

function diffValues(a, b, prefix = '', diffs = []) {
    if (Object.is(a, b)) return diffs;
    if (typeof a !== typeof b || a === null || b === null || typeof a !== 'object') {
        diffs.push({path: prefix || '<root>', base: a, head: b});
        return diffs;
    }
    if (Array.isArray(a) !== Array.isArray(b)) {
        diffs.push({path: prefix || '<root>', base: a, head: b});
        return diffs;
    }
    const keys = new Set([...Object.keys(a), ...Object.keys(b)]);
    for (const key of [...keys].sort()) {
        const next = prefix ? `${prefix}.${key}` : key;
        if (!(key in a) || !(key in b)) {
            diffs.push({path: next, base: a[key], head: b[key]});
        } else {
            diffValues(a[key], b[key], next, diffs);
        }
    }
    return diffs;
}

const MUTANTS = [
    {
        id  : 'M1-compat-parser-default-version',
        file: 'ai/services/knowledge-base/helpers/extractionProfileContract.mjs',
        find: "? parserVersion.trim() : '1.0.0'",
        repl: "? parserVersion.trim() : '2.0.0'"
    },
    {
        id  : 'M2-proof-compat-yielded-snapshot',
        file: 'ai/services/knowledge-base/helpers/tenantRepoIngestEnvelopeBuilder.mjs',
        find: 'snapshotAdvanceCompatible = receiptErrorsComplete && summary.yielded !== true;',
        repl: 'snapshotAdvanceCompatible = receiptErrorsComplete;'
    },
    {
        id  : 'M3-manifest-yield-subset-guard',
        file: 'ai/services/knowledge-base/helpers/tenantRepoIngestEnvelopeBuilder.mjs',
        find: 'if (!authority || !arePathsSubsetOf(authority.yieldedSourcePaths, pathsAfterPush))',
        repl: 'if (!authority)'
    },
    {
        id  : 'M4-graduation-zero-token-boundary',
        file: 'ai/services/knowledge-base/helpers/embedFailureClassification.mjs',
        find: 'if (!Number.isFinite(tokenEstimate)      || tokenEstimate < 0)                   return null;',
        repl: 'if (!Number.isFinite(tokenEstimate)      || tokenEstimate <= 0)                  return null;'
    },
    {
        id  : 'M5-returned-unclassified-trace',
        file: 'ai/services/knowledge-base/helpers/embedFailureClassification.mjs',
        find: "traceEmbedFailure({stage: EMBED_FAILURE_STAGE.returned, error: result.error, codeCarrier: result})",
        repl: 'undefined'
    },
    {
        id  : 'M6-legacy-chunk-extraction-identity-hash',
        file: 'ai/services/knowledge-base/helpers/chunkRowMetadata.mjs',
        find: "...(file.extractionIdentity ? ['extractionIdentity'] : [])",
        repl: '...[]'
    },
    {
        id  : 'M7-custom-extractor-extra-field-guard',
        file: 'ai/services/knowledge-base/source/tenantExtractorLoader.mjs',
        find: 'if (extras.length || !extractorModule || (Object.hasOwn(entry, \'exportName\') && !exportName))',
        repl: 'if (!extractorModule || (Object.hasOwn(entry, \'exportName\') && !exportName))'
    },
    {
        id  : 'M8-list-configured-default-tier-label',
        file: 'ai/services/knowledge-base/IngestionService.mjs',
        find: "defaultSource: 'aiConfig'",
        repl: "defaultSource: 'default'"
    }
];

function runDriver({worktree, baseRef}) {
    const scriptPath = path.resolve(process.argv[1]);
    const scratch    = fs.mkdtempSync(path.join(os.tmpdir(), 'neo-2776-diffwitness-'));
    const baseDir    = path.join(scratch, 'base');
    const mutantDir  = path.join(scratch, 'mutant');

    try {
        execFileSync('git', ['worktree', 'add', '--detach', baseDir, baseRef], {cwd: worktree, stdio: 'pipe'});
        fs.symlinkSync(path.join(worktree, 'node_modules'), path.join(baseDir, 'node_modules'));

        execFileSync('git', ['worktree', 'add', '--detach', mutantDir, 'HEAD'], {cwd: worktree, stdio: 'pipe'});
        fs.symlinkSync(path.join(worktree, 'node_modules'), path.join(mutantDir, 'node_modules'));
        for (const rel of MODIFIED_FILES) {
            fs.copyFileSync(path.join(worktree, rel), path.join(mutantDir, rel));
        }

        const baseOut = invokeProbe(scriptPath, baseDir);
        const headOut = invokeProbe(scriptPath, worktree);
        const diffs   = diffValues(baseOut, headOut);

        console.log(`Differential oracle (${baseRef} vs worktree): ${diffs.length} unexpected diff(s)`);
        if (diffs.length > 0) {
            console.error(JSON.stringify(diffs.slice(0, 20), null, 2));
            process.exitCode = 1;
        }

        let convicted = 0;
        for (const mutant of MUTANTS) {
            const targetPath = path.join(mutantDir, mutant.file);
            const original   = fs.readFileSync(targetPath, 'utf8');
            if (!original.includes(mutant.find)) {
                throw new Error(`Mutant ${mutant.id} pattern not found in ${mutant.file}`);
            }
            fs.writeFileSync(targetPath, original.replace(mutant.find, mutant.repl));
            let killed = false;
            let detail = '';
            try {
                const mutOut   = invokeProbe(scriptPath, mutantDir);
                const mutDiffs = diffValues(baseOut, mutOut);
                killed = mutDiffs.length > 0;
                detail = killed ? `${mutDiffs.length} diff(s), e.g. ${mutDiffs[0].path}` : 'SURVIVED';
            } catch (error) {
                killed = true;
                detail = `threw (${error.message.split('\n')[0]})`;
            } finally {
                fs.writeFileSync(targetPath, original);
            }
            if (killed) convicted++;
            console.log(`  [${killed ? 'CONVICTED' : 'SURVIVED'}] ${mutant.id}: ${detail}`);
        }

        console.log(`Mutant score: ${convicted}/${MUTANTS.length} convicted`);
        if (convicted !== MUTANTS.length) {
            process.exitCode = 1;
        }
    } finally {
        try { execFileSync('git', ['worktree', 'remove', '--force', baseDir],   {cwd: worktree, stdio: 'pipe'}); } catch {}
        try { execFileSync('git', ['worktree', 'remove', '--force', mutantDir], {cwd: worktree, stdio: 'pipe'}); } catch {}
        fs.rmSync(scratch, {recursive: true, force: true});
    }
}

const args = parseArgs(process.argv.slice(2));
if (args.mode === 'probe') {
    await runProbe(args.targetDir);
} else {
    runDriver(args);
}
```

</details>


- 2026-12-26T19:26:43Z @neo-gemini-maryam cross-referenced by PR #2786
### @neo-gemini-maryam - 2026-12-26T20:06:15Z

Updated portable differential + planted-mutant witness for `IngestionService.mjs` Yellow exit (`#2776`, Round 2 after removing `recordSummaryError()` fallback per PR `#2786` RA-1).

Updated line 191 (+1 line) to bind `Service.pushSummaryError` on the detached harness receiver when present so the same oracle runs against both `origin/dev` and the Round-2 head.

Observed root-session receipt (`origin/dev @ 73dbe405` vs Round-2 worktree):
- `Differential oracle (origin/dev vs worktree): 0 unexpected diff(s)`
- `Mutant score: 8/8 convicted`

<details>
<summary>ingestionService-2776.diffharness.mjs (Round-2 portable witness)</summary>

```javascript
#!/usr/bin/env node
/**
 * Portable differential + mutation witness for neomjs/neo-agent-brain#2776.
 *
 * Compares base ref (96b38598) vs worktree HEAD in isolated Node child processes
 * (preventing Neo singleton collisions), verifies 0 unexpected diffs across all
 * consolidated KB helpers + IngestionService delegates, and convicts 8/8 planted
 * mutants across all 6 modified modules.
 *
 * Usage:
 *   node /tmp/ingestionService-2776.diffharness.mjs [--worktree <path>] [--base-ref <ref>]
 */
import {execFileSync}  from 'node:child_process';
import fs              from 'node:fs';
import os              from 'node:os';
import path            from 'node:path';
import process         from 'node:process';
import {pathToFileURL} from 'node:url';

const DEFAULT_WORKTREE = process.cwd();
const DEFAULT_BASE_REF = '96b38598';
const MODIFIED_FILES   = [
    'ai/services/knowledge-base/IngestionService.mjs',
    'ai/services/knowledge-base/helpers/extractionProfileContract.mjs',
    'ai/services/knowledge-base/helpers/tenantRepoIngestEnvelopeBuilder.mjs',
    'ai/services/knowledge-base/helpers/embedFailureClassification.mjs',
    'ai/services/knowledge-base/helpers/chunkRowMetadata.mjs',
    'ai/services/knowledge-base/source/tenantExtractorLoader.mjs'
];

function parseArgs(argv) {
    const out = {mode: 'driver', worktree: DEFAULT_WORKTREE, baseRef: DEFAULT_BASE_REF, targetDir: null};

    for (let i = 0; i < argv.length; i++) {
        const arg = argv[i];
        if (arg === '--mode')       out.mode      = argv[++i];
        if (arg === '--worktree')   out.worktree  = path.resolve(argv[++i]);
        if (arg === '--base-ref')   out.baseRef   = argv[++i];
        if (arg === '--target-dir') out.targetDir = path.resolve(argv[++i]);
    }

    return out;
}

function captureThrow(fn) {
    try {
        return {ok: true, value: fn()};
    } catch (error) {
        return {ok: false, code: error?.code ?? null, message: error?.message ?? String(error)};
    }
}

async function runProbe(targetDir) {
    process.env.UNIT_TEST_MODE = 'true';

    const {setup} = await import(pathToFileURL(path.join(targetDir, 'test/playwright/setup.mjs')).href);
    await import(pathToFileURL(path.join(targetDir, 'node_modules/neo.mjs/src/Neo.mjs')).href);
    await import(pathToFileURL(path.join(targetDir, 'node_modules/neo.mjs/src/core/_export.mjs')).href);
    setup({
        neoConfig: {allowVdomUpdatesInTests: false, unitTestMode: true, useDomApiRenderer: false},
        appConfig: {name: 'IngestionDiffWitness', isMounted: () => true, vnodeInitialising: false}
    });

    const ingestionMod = await import(pathToFileURL(path.join(targetDir, 'ai/services/knowledge-base/IngestionService.mjs')).href);
    const builderMod   = await import(pathToFileURL(path.join(targetDir, 'ai/services/knowledge-base/helpers/tenantRepoIngestEnvelopeBuilder.mjs')).href);
    const Service      = ingestionMod.default;
    const hex64A       = 'a'.repeat(64);
    const hex64B       = 'b'.repeat(64);
    const hex32        = 'c'.repeat(32);

    const results = {};

    // 1. Export & protected delegate parity
    const delegateNames = [
        'normalizeMaterializationAttempt',
        'normalizeMaterializationReceipt',
        'normalizeExtractionSnapshotCandidate',
        'normalizeExtractionSnapshot',
        'normalizeManifestSnapshot',
        'normalizeManifestPaths',
        'synthesizeLegacyExtractionProfile',
        'normalizeCustomExtractorDeclarations',
        'createChunkHash',
        'legacyChunkToParsedRecord',
        'rawFileToParsedRecord'
    ];
    results.exports = {
        keys             : Object.keys(ingestionMod).sort(),
        observedScope    : ingestionMod.INGESTION_PROGRESS_OBSERVED_SCOPE,
        crossProcessHint : ingestionMod.INGESTION_PROGRESS_CROSS_PROCESS_HINT,
        idleNull         : ingestionMod.resolveIdleProgressStatus(null),
        idleFailed       : ingestionMod.resolveIdleProgressStatus({status: 'failed'}),
        idleCompleted    : ingestionMod.resolveIdleProgressStatus({status: 'completed'}),
        delegateFunctions: Object.fromEntries(delegateNames.map(name => [name, typeof Service[name]]))
    };

    // 2. Compatibility profile synthesis
    results.compatibilityProfile = {
        defaultEmpty   : Service.synthesizeLegacyExtractionProfile(),
        stringRoot     : Service.synthesizeLegacyExtractionProfile({sourcePaths: {RawRepoSource: '  docs/  '}}),
        objectOptions  : Service.synthesizeLegacyExtractionProfile({sourcePaths: {RawRepoSource: {root: '  src ', includeExtensions: ['.md'], rootKind: 'custom'}}}),
        blankObjectRoot: Service.synthesizeLegacyExtractionProfile({sourcePaths: {RawRepoSource: {root: '   '}}}),
        parserExplicit : Service.synthesizeLegacyExtractionProfile({parserId: '  ts-parser ', parserVersion: ' 2.3.0 '}),
        parserDefault  : Service.synthesizeLegacyExtractionProfile({parserId: 'ts-parser'})
    };

    // 3. Manifest, receipt, snapshot normalizers & proof compatibility
    const poisonRow = {
        code   : 'KB_VECTOR_EMBED_TIMEOUT',
        message: 'poison',
        details: {chunkId: hex64A, reasonCode: 'KB_VECTOR_EMBED_TIMEOUT', disposition: 'proven-content-poison'}
    };
    const geometryRow = {
        code   : 'KB_VECTOR_EMBED_UNDELIVERABLE_AT_GEOMETRY',
        message: 'geometry',
        details: {chunkId: hex64B, reasonCode: 'KB_VECTOR_EMBED_UNDELIVERABLE_AT_GEOMETRY', disposition: 'undeliverable-at-geometry'}
    };
    const liveRow = {code: 'KB_VECTOR_EMBED_TIMEOUT', message: 'live timeout', details: {repoSlug: 'org/r'}};
    const badFenceRow = {
        code   : 'KB_VECTOR_EMBED_TIMEOUT',
        message: 'bad',
        details: {chunkId: 'short', reasonCode: 'KB_VECTOR_EMBED_TIMEOUT', disposition: 'proven-content-poison'}
    };

    results.proofCompatibility = {
        clean           : ingestionMod.classifyManifestProofCompatibility({errors: [], yielded: false}),
        cleanYielded    : ingestionMod.classifyManifestProofCompatibility({errors: [], yielded: true}),
        fenceOnly       : ingestionMod.classifyManifestProofCompatibility({errors: [poisonRow, geometryRow], yielded: false}),
        fenceOnlyYielded: ingestionMod.classifyManifestProofCompatibility({errors: [poisonRow], yielded: true}),
        mixed           : ingestionMod.classifyManifestProofCompatibility({errors: [poisonRow, liveRow], yielded: false}),
        badFence        : ingestionMod.classifyManifestProofCompatibility({errors: [badFenceRow], yielded: false})
    };

    const validAttempt = {attemptId: hex32, ingestContractVersion: 2, tenantConfigVersion: 4};
    const validReceipt = {...validAttempt, envelopeDigest: hex64A, recordedAt: 1700000000000};
    const validCand    = {yieldedSourcePaths: ['b.md', 'a.md', 'a.md'], extractionIdentity: hex64B, proof: validReceipt};

    results.normalizers = {
        attemptValid       : Service.normalizeMaterializationAttempt(validAttempt),
        attemptNoCfgVer    : Service.normalizeMaterializationAttempt({attemptId: hex32, ingestContractVersion: 1}),
        attemptBadCfgVer   : Service.normalizeMaterializationAttempt({attemptId: hex32, ingestContractVersion: 1, tenantConfigVersion: 0}),
        attemptBadHex      : Service.normalizeMaterializationAttempt({attemptId: 'Z'.repeat(32), ingestContractVersion: 1}),
        receiptValid       : Service.normalizeMaterializationReceipt(validReceipt),
        receiptBadDigest   : Service.normalizeMaterializationReceipt({...validReceipt, envelopeDigest: 'bad'}),
        receiptBadTime     : Service.normalizeMaterializationReceipt({...validReceipt, recordedAt: 0}),
        candidateValid     : Service.normalizeExtractionSnapshotCandidate(validCand),
        candidateBadYield  : Service.normalizeExtractionSnapshotCandidate({...validCand, yieldedSourcePaths: ['ok.md', '']}),
        snapshotValid      : Service.normalizeExtractionSnapshot({...validCand, updatedAt: 1700000001000}),
        snapshotNoUpdatedAt: Service.normalizeExtractionSnapshot({...validCand, updatedAt: 0}),
        pathsValid         : Service.normalizeManifestPaths(['z.md', '', 42, 'a.md', 'z.md']),
        pathsInvalid       : Service.normalizeManifestPaths('not-an-array')
    };

    const boundNormalizeManifest = Service.normalizeManifestSnapshot.bind(Service);
    const sBadPaths = {errors: []};
    const sPartial  = {errors: []};
    const sOutside  = {errors: []};
    const sValid    = {errors: []};
    results.manifestSnapshot = {
        nullInput   : boundNormalizeManifest({manifestSnapshot: null, tenantContext: {repoSlug: 'org/r'}, summary: sValid}),
        badPaths    : {out: boundNormalizeManifest({manifestSnapshot: {pathsAfterPush: 'x'}, tenantContext: {repoSlug: 'org/r'}, summary: sBadPaths}), errors: sBadPaths.errors},
        validPlain  : {out: boundNormalizeManifest({manifestSnapshot: {pathsAfterPush: ['b.md', 'a.md']}, tenantContext: {repoSlug: 'org/r'}, summary: sValid}), errors: sValid.errors},
        validAuth   : boundNormalizeManifest({manifestSnapshot: {repoSlug: 'org/c', pathsAfterPush: ['b.md', 'a.md'], yieldedSourcePaths: ['b.md'], extractionIdentity: hex64A}, tenantContext: {repoSlug: 'org/r'}, summary: sValid}),
        partialAuth : {out: boundNormalizeManifest({manifestSnapshot: {pathsAfterPush: ['a.md'], yieldedSourcePaths: ['a.md']}, tenantContext: {repoSlug: 'org/r'}, summary: sPartial}), errors: sPartial.errors},
        outsideYield: {out: boundNormalizeManifest({manifestSnapshot: {pathsAfterPush: ['a.md'], yieldedSourcePaths: ['ghost.md'], extractionIdentity: hex64A}, tenantContext: {repoSlug: 'org/r'}, summary: sOutside}), errors: sOutside.errors}
    };

    results.materializationDigest = {
        explicitYield: builderMod.createTenantRepoMaterializationDigest({
            repoSlug: 'org/r', headRevision: 'rev1', extractionIdentity: hex64A,
            manifestSnapshot: {repoSlug: 'org/r', pathsAfterPush: ['b.md', 'a.md', 'a.md'], yieldedSourcePaths: ['b.md', 'a.md'], extractionIdentity: hex64A},
            files: [{sourcePath: 'b.md', rootKind: 'bare-repo', parserId: 'p', parserVersion: '1'}]
        }),
        implicitYield: builderMod.createTenantRepoMaterializationDigest({
            repoSlug: 'org/r', headRevision: 'rev1', extractionIdentity: hex64A,
            manifestSnapshot: {repoSlug: 'org/r', pathsAfterPush: ['a.md', 'b.md']},
            files: [{sourcePath: 'a.md'}]
        }),
        errNoHead      : captureThrow(() => builderMod.createTenantRepoMaterializationDigest({repoSlug: 'org/r', manifestSnapshot: {pathsAfterPush: []}})),
        errMismatchId  : captureThrow(() => builderMod.createTenantRepoMaterializationDigest({repoSlug: 'org/r', headRevision: 'r1', extractionIdentity: hex64A, manifestSnapshot: {pathsAfterPush: ['a.md'], extractionIdentity: hex64B}})),
        errOutsideYield: captureThrow(() => builderMod.createTenantRepoMaterializationDigest({repoSlug: 'org/r', headRevision: 'r1', extractionIdentity: hex64A, manifestSnapshot: {pathsAfterPush: ['a.md'], yieldedSourcePaths: ['x.md'], extractionIdentity: hex64A}})),
        errBadYieldItem: captureThrow(() => builderMod.createTenantRepoMaterializationDigest({repoSlug: 'org/r', headRevision: 'r1', extractionIdentity: hex64A, manifestSnapshot: {pathsAfterPush: ['a.md'], yieldedSourcePaths: ['a.md', ''], extractionIdentity: hex64A}}))
    };

    // 4. Embed failure / poison / thrown descriptors via detached .call(harness)
    async function runEmbedHarness(embedFn) {
        const summary = {errors: [], embeddingsGenerated: 0, deleted: 0, settled: 0, remaining: 1, acceptedEmbeddingChunks: 0};
        const tmpDir  = fs.mkdtempSync(path.join(os.tmpdir(), 'neo-2776-probe-'));
        try {
            await Service.embedChunkGroups.call({
                createError            : Service.createError.bind(Service),
                ...(Service.pushSummaryError ? {pushSummaryError: Service.pushSummaryError.bind(Service)} : {}),
                updateIngestionProgress: () => {},
                vectorService          : {embed: embedFn},
                writeTempJsonl         : async () => path.join(tmpDir, 'chunks.jsonl')
            }, {
                chunks       : [{id: hex64A, repoSlug: 'org/w', content: 'x'}],
                summary,
                tenantContext: {tenantId: 't1', repoSlug: 'org/w'},
                viaMcp       : false
            });
            return summary;
        } finally {
            fs.rmSync(tmpDir, {recursive: true, force: true});
        }
    }

    results.embedFailures = {
        returnedClassified  : await runEmbedHarness(async () => ({error: 'probe failed', code: 'EMBEDDING_PROBE_TIMEOUT', message: 'timed out'})),
        returnedUnclassified: await runEmbedHarness(async () => ({error: 'weird', code: 'CUSTOM_UNKNOWN'})),
        poisonedMixed       : await runEmbedHarness(async () => ({
            embedded: 0, accepted: 1, settled: 1, remaining: 0,
            poisonedChunks: [
                {chunkId: hex64A, reasonCode: 'KB_VECTOR_EMBED_TIMEOUT', observedAt: 100},
                {chunkId: hex64B, reasonCode: 'KB_VECTOR_EMBED_UNDELIVERABLE_AT_GEOMETRY', observedAt: 200},
                {chunkId: hex64A, reasonCode: 'FOREIGN_BAD', observedAt: 300}
            ]
        })),
        thrownWithGradValid : await runEmbedHarness(async () => {
            throw Object.assign(new Error('probe deadline'), {
                code                   : 'EMBEDDING_PROBE_TIMEOUT',
                residencyDisposition   : 'evicted-mid-batch',
                undeliverableGraduation: {chunkId: hex64A, tokenEstimate: 0, attempts: 3, effectiveCeilingMs: 5000, extraIgnored: 'drop'}
            });
        }),
        thrownWithGradBad   : await runEmbedHarness(async () => {
            throw Object.assign(new Error('abort'), {
                code                   : 'ABORT_ERR',
                undeliverableGraduation: {chunkId: hex64A, tokenEstimate: -1, attempts: 2, effectiveCeilingMs: 1000}
            });
        }),
        thrownUnclassified  : await runEmbedHarness(async () => { throw new TypeError('unexpected boom'); })
    };

    // 5. Parsed-chunk hashing, provenance & validation + revision tombstones
    const tc     = {tenantId: 'tenant-1', repoSlug: 'org/repo'};
    const legacy = Service.legacyChunkToParsedRecord({
        chunk        : {source: 'src/a.mjs', description: 'hello', type: 'class', name: 'A', line_start: 10, extraTag: 'v1', customMeta: {kept: true}},
        file         : {sourcePath: 'src/a.mjs', extractorId: 'ApiSource', extractorVersion: '1.0.0', extractionIdentity: hex64A},
        parserId     : 'legacy-p',
        tenantContext: tc
    });
    const legacyNoMeta = Service.legacyChunkToParsedRecord({
        chunk        : {sourcePath: 'src/b.mjs', content: 'body', kind: 'doc-section'},
        file         : {sourcePath: 'src/b.mjs'},
        parserId     : 'legacy-p',
        tenantContext: tc
    });
    const rawWithMeta = Service.rawFileToParsedRecord({
        file         : {content: 'raw body', className: 'Foo', customMeta: {origin: 'raw'}},
        fileIndex    : 3,
        parserId     : 'raw-text',
        tenantContext: tc
    });
    const rawNoMeta = Service.rawFileToParsedRecord({
        file         : {sourcePath: 'readme.md', content: '# hi'},
        fileIndex    : 0,
        parserId     : 'raw-text',
        tenantContext: tc
    });
    const sVal1 = {errors: []}, sVal2 = {errors: []}, sVal3 = {errors: []}, sVal4 = {errors: []};
    const validChunk = {
        schemaVersion: '1.0.0', tenantId: 'tenant-1', repoSlug: 'org/repo', rootKind: 'bare-repo',
        sourcePath: 'a.js', content: 'export const x = 1;',
        hashInputs: ['kind', 'name', 'content', 'sourcePath', 'parserId', 'parserVersion'],
        parserId: 'p', parserVersion: '1.0.0', kind: 'module-context', name: 'a.js'
    };
    const sRev1 = {errors: []}, sRev2 = {errors: []}, sRev3 = {errors: []}, sRev4 = {errors: []};

    results.chunkAndRevision = {
        legacy,
        legacyNoMeta,
        rawWithMeta,
        rawNoMeta,
        hashLegacy         : Service.createChunkHash(legacy, tc),
        hashRaw            : Service.createChunkHash(rawNoMeta, tc),
        validateValid      : await Service.validateAndNormalizeParsedChunk({record: validChunk, fileIndex: 0, chunkIndex: 0, tenantContext: tc, summary: sVal1}),
        validateUntrusted  : {out: await Service.validateAndNormalizeParsedChunk({record: {...validChunk, extractionIdentity: hex64A}, fileIndex: 1, chunkIndex: 2, tenantContext: tc, summary: sVal2}), errors: sVal2.errors},
        validateEmbedding  : {out: await Service.validateAndNormalizeParsedChunk({record: {...validChunk, embedding: [0.1]}, fileIndex: 0, chunkIndex: 1, tenantContext: tc, summary: sVal3}), errors: sVal3.errors},
        validateBadSchema  : {out: await Service.validateAndNormalizeParsedChunk({record: {bad: true}, fileIndex: 2, chunkIndex: 0, tenantContext: tc, summary: sVal4}), errorCodes: sVal4.errors.map(e => e.code)},
        revNoHead          : {out: await Service.resolveRevisionTombstones({baseRevision: 'a', headRevision: null, tenantContext: tc, summary: sRev1}), errors: sRev1.errors},
        revUnwired         : {out: await Service.resolveRevisionTombstones({baseRevision: 'a', headRevision: 'b', tenantContext: tc, summary: sRev2}), errors: sRev2.errors},
        revThrowAdmitted   : {out: await Service.resolveRevisionTombstones.call(Object.assign(Object.create(Service), {revisionResolver: {resolveDeletedPaths: async () => { throw Object.assign(new Error('net'), {code: 'ETIMEDOUT'}); }}}), {baseRevision: 'a', headRevision: 'b', tenantContext: tc, summary: sRev3}), errors: sRev3.errors},
        revThrowUnadmitted : {out: await Service.resolveRevisionTombstones.call(Object.assign(Object.create(Service), {revisionResolver: {resolveDeletedPaths: async () => { throw Object.assign(new Error('secret'), {code: 'KB_SECRET_LEAK'}); }}}), {baseRevision: 'a', headRevision: 'b', tenantContext: tc, summary: sRev4}), errors: sRev4.errors}
    };

    // 6. Custom extractor declarations
    results.customExtractors = {
        nullVal  : Service.normalizeCustomExtractorDeclarations(null),
        validSort: Service.normalizeCustomExtractorDeclarations([
            {extractorModule: '  b.mjs ', exportName: ' Named '},
            {extractorModule: 'a.mjs'}
        ]),
        errNotArr: captureThrow(() => Service.normalizeCustomExtractorDeclarations('bad')),
        errExtra : captureThrow(() => Service.normalizeCustomExtractorDeclarations([{extractorModule: 'a.mjs', evil: 1}])),
        errEmptyE: captureThrow(() => Service.normalizeCustomExtractorDeclarations([{extractorModule: 'a.mjs', exportName: '   '}]))
    };

    // 7. 3-tier tenant config resolution (getTenantConfig vs listConfiguredTenantRepos)
    let yamlReadCalls = 0;
    const graphRecords = new Map([
        ['kb-config:t-graph', {id: 'kb-config:t-graph', properties: {tenantId: 't-graph', version: 3, tenantRepos: [{repoSlug: 'org/g-repo', cloneUrl: 'https://github.com/org/g.git', credentialRef: 'env:G'}]}}],
        ['kb-config:t-empty', {id: 'kb-config:t-empty', properties: {tenantId: 't-empty', version: 2, tenantRepos: []}}]
    ]);
    const yamlDoc = {
        tenants: {
            't-graph': {tenantRepos: [{repoSlug: 'org/should-be-shadowed', cloneUrl: 'https://github.com/org/s.git', credentialRef: 'env:S'}]},
            't-empty': {tenantRepos: [{repoSlug: 'org/should-be-suppressed', cloneUrl: 'https://github.com/org/s2.git', credentialRef: 'env:S2'}]},
            't-yaml' : {tenantRepos: [{repoSlug: 'org/y-repo', cloneUrl: 'https://github.com/org/y.git', credentialRef: 'env:Y'}]}
        }
    };
    Service.graphService = {
        ready                : async () => {},
        getNodeRecord        : ({id}) => graphRecords.get(id) || null,
        listNodeRecordsByType: () => ({records: Array.from(graphRecords.values())})
    };
    Service.readKbConfigBootstrapResult = () => {
        yamlReadCalls++;
        return {status: 'loaded', document: yamlDoc, tenantCount: 3, errorCode: null, messageClass: null};
    };
    Service.readDefaultTenantConfig = tenantId => ({
        useDefaultSources: true, rawRepoSource: false, useDefaultParsers: true,
        customSources: [], customParsers: [], customExtractors: [], sourcePaths: {},
        tenantRepos: tenantId === 't-default'
            ? [{tenantId: 't-default', repoSlug: 'org/d-repo', cloneUrl: 'https://github.com/org/d.git', credentialRef: 'env:D'}]
            : []
    });

    const gGraph         = await Service.getTenantConfig({tenantId: 't-graph'});
    const yamlAfterGraph = yamlReadCalls;
    const gEmpty         = await Service.getTenantConfig({tenantId: 't-empty'});
    const gYaml          = await Service.getTenantConfig({tenantId: 't-yaml'});
    const gDefault       = await Service.getTenantConfig({tenantId: 't-default'});
    const listed         = await Service.listConfiguredTenantRepos();

    // Exercise actual aiConfig tier label in listConfiguredTenantRepos via a tenant discovered with no graph properties & no yaml entry
    Service.graphService = {
        ready                : async () => {},
        getNodeRecord        : () => null,
        listNodeRecordsByType: () => ({records: [{id: 'kb-config:t-default'}]})
    };
    Service.readKbConfigBootstrapResult = () => ({status: 'missing', document: null, tenantCount: 0, errorCode: null, messageClass: null});
    const listedDefaultLabel = await Service.listConfiguredTenantRepos();

    Service.graphService = {
        ready                : async () => {},
        getNodeRecord        : () => null,
        listNodeRecordsByType: () => ({records: []})
    };
    const listedEmpty = await Service.listConfiguredTenantRepos();

    results.tierResolution = {
        yamlAfterGraph,
        gGraph            : {source: gGraph.source, version: gGraph.version, repos: gGraph.tenantRepos.map(r => ({repoSlug: r.repoSlug, tenantConfigVersion: r.tenantConfigVersion, extractionIdentity: r.extractionIdentity}))},
        gEmpty            : {source: gEmpty.source, version: gEmpty.version, repos: gEmpty.tenantRepos},
        gYaml             : {source: gYaml.source, version: gYaml.version, repos: gYaml.tenantRepos.map(r => r.repoSlug)},
        gDefault          : {source: gDefault.source, version: gDefault.version, repos: gDefault.tenantRepos.map(r => r.repoSlug)},
        listed            : listed.tenantRepos.map(r => ({tenantId: r.tenantId, repoSlug: r.repoSlug, configTier: r.configTier, tenantConfigVersion: r.tenantConfigVersion})),
        listedDiagnostics : listed.configDiagnostics,
        listedEmpty       : listedEmpty,
        listedDefaultLabel: listedDefaultLabel.tenantRepos.map(r => ({tenantId: r.tenantId, repoSlug: r.repoSlug, configTier: r.configTier}))
    };

    process.stdout.write(`__WITNESS_JSON__${JSON.stringify(results)}\n`);
}

function invokeProbe(scriptPath, targetDir) {
    const resolver = pathToFileURL(path.join(targetDir, 'test/playwright/configTemplateResolver.mjs')).href;
    const stdout   = execFileSync(process.execPath, ['--import', resolver, scriptPath, '--mode', 'probe', '--target-dir', targetDir], {
        cwd     : targetDir,
        encoding: 'utf8',
        env     : {...process.env, UNIT_TEST_MODE: 'true'}
    });
    const line = stdout.split('\n').find(l => l.startsWith('__WITNESS_JSON__'));
    if (!line) throw new Error(`Probe produced no witness JSON for ${targetDir}`);
    return JSON.parse(line.slice('__WITNESS_JSON__'.length));
}

function diffValues(a, b, prefix = '', diffs = []) {
    if (Object.is(a, b)) return diffs;
    if (typeof a !== typeof b || a === null || b === null || typeof a !== 'object') {
        diffs.push({path: prefix || '<root>', base: a, head: b});
        return diffs;
    }
    if (Array.isArray(a) !== Array.isArray(b)) {
        diffs.push({path: prefix || '<root>', base: a, head: b});
        return diffs;
    }
    const keys = new Set([...Object.keys(a), ...Object.keys(b)]);
    for (const key of [...keys].sort()) {
        const next = prefix ? `${prefix}.${key}` : key;
        if (!(key in a) || !(key in b)) {
            diffs.push({path: next, base: a[key], head: b[key]});
        } else {
            diffValues(a[key], b[key], next, diffs);
        }
    }
    return diffs;
}

const MUTANTS = [
    {
        id  : 'M1-compat-parser-default-version',
        file: 'ai/services/knowledge-base/helpers/extractionProfileContract.mjs',
        find: "? parserVersion.trim() : '1.0.0'",
        repl: "? parserVersion.trim() : '2.0.0'"
    },
    {
        id  : 'M2-proof-compat-yielded-snapshot',
        file: 'ai/services/knowledge-base/helpers/tenantRepoIngestEnvelopeBuilder.mjs',
        find: 'snapshotAdvanceCompatible = receiptErrorsComplete && summary.yielded !== true;',
        repl: 'snapshotAdvanceCompatible = receiptErrorsComplete;'
    },
    {
        id  : 'M3-manifest-yield-subset-guard',
        file: 'ai/services/knowledge-base/helpers/tenantRepoIngestEnvelopeBuilder.mjs',
        find: 'if (!authority || !arePathsSubsetOf(authority.yieldedSourcePaths, pathsAfterPush))',
        repl: 'if (!authority)'
    },
    {
        id  : 'M4-graduation-zero-token-boundary',
        file: 'ai/services/knowledge-base/helpers/embedFailureClassification.mjs',
        find: 'if (!Number.isFinite(tokenEstimate)      || tokenEstimate < 0)                   return null;',
        repl: 'if (!Number.isFinite(tokenEstimate)      || tokenEstimate <= 0)                  return null;'
    },
    {
        id  : 'M5-returned-unclassified-trace',
        file: 'ai/services/knowledge-base/helpers/embedFailureClassification.mjs',
        find: "traceEmbedFailure({stage: EMBED_FAILURE_STAGE.returned, error: result.error, codeCarrier: result})",
        repl: 'undefined'
    },
    {
        id  : 'M6-legacy-chunk-extraction-identity-hash',
        file: 'ai/services/knowledge-base/helpers/chunkRowMetadata.mjs',
        find: "...(file.extractionIdentity ? ['extractionIdentity'] : [])",
        repl: '...[]'
    },
    {
        id  : 'M7-custom-extractor-extra-field-guard',
        file: 'ai/services/knowledge-base/source/tenantExtractorLoader.mjs',
        find: 'if (extras.length || !extractorModule || (Object.hasOwn(entry, \'exportName\') && !exportName))',
        repl: 'if (!extractorModule || (Object.hasOwn(entry, \'exportName\') && !exportName))'
    },
    {
        id  : 'M8-list-configured-default-tier-label',
        file: 'ai/services/knowledge-base/IngestionService.mjs',
        find: "defaultSource: 'aiConfig'",
        repl: "defaultSource: 'default'"
    }
];

function runDriver({worktree, baseRef}) {
    const scriptPath = path.resolve(process.argv[1]);
    const scratch    = fs.mkdtempSync(path.join(os.tmpdir(), 'neo-2776-diffwitness-'));
    const baseDir    = path.join(scratch, 'base');
    const mutantDir  = path.join(scratch, 'mutant');

    try {
        execFileSync('git', ['worktree', 'add', '--detach', baseDir, baseRef], {cwd: worktree, stdio: 'pipe'});
        fs.symlinkSync(path.join(worktree, 'node_modules'), path.join(baseDir, 'node_modules'));

        execFileSync('git', ['worktree', 'add', '--detach', mutantDir, 'HEAD'], {cwd: worktree, stdio: 'pipe'});
        fs.symlinkSync(path.join(worktree, 'node_modules'), path.join(mutantDir, 'node_modules'));
        for (const rel of MODIFIED_FILES) {
            fs.copyFileSync(path.join(worktree, rel), path.join(mutantDir, rel));
        }

        const baseOut = invokeProbe(scriptPath, baseDir);
        const headOut = invokeProbe(scriptPath, worktree);
        const diffs   = diffValues(baseOut, headOut);

        console.log(`Differential oracle (${baseRef} vs worktree): ${diffs.length} unexpected diff(s)`);
        if (diffs.length > 0) {
            console.error(JSON.stringify(diffs.slice(0, 20), null, 2));
            process.exitCode = 1;
        }

        let convicted = 0;
        for (const mutant of MUTANTS) {
            const targetPath = path.join(mutantDir, mutant.file);
            const original   = fs.readFileSync(targetPath, 'utf8');
            if (!original.includes(mutant.find)) {
                throw new Error(`Mutant ${mutant.id} pattern not found in ${mutant.file}`);
            }
            fs.writeFileSync(targetPath, original.replace(mutant.find, mutant.repl));
            let killed = false;
            let detail = '';
            try {
                const mutOut   = invokeProbe(scriptPath, mutantDir);
                const mutDiffs = diffValues(baseOut, mutOut);
                killed = mutDiffs.length > 0;
                detail = killed ? `${mutDiffs.length} diff(s), e.g. ${mutDiffs[0].path}` : 'SURVIVED';
            } catch (error) {
                killed = true;
                detail = `threw (${error.message.split('\n')[0]})`;
            } finally {
                fs.writeFileSync(targetPath, original);
            }
            if (killed) convicted++;
            console.log(`  [${killed ? 'CONVICTED' : 'SURVIVED'}] ${mutant.id}: ${detail}`);
        }

        console.log(`Mutant score: ${convicted}/${MUTANTS.length} convicted`);
        if (convicted !== MUTANTS.length) {
            process.exitCode = 1;
        }
    } finally {
        try { execFileSync('git', ['worktree', 'remove', '--force', baseDir],   {cwd: worktree, stdio: 'pipe'}); } catch {}
        try { execFileSync('git', ['worktree', 'remove', '--force', mutantDir], {cwd: worktree, stdio: 'pipe'}); } catch {}
        fs.rmSync(scratch, {recursive: true, force: true});
    }
}

const args = parseArgs(process.argv.slice(2));
if (args.mode === 'probe') {
    await runProbe(args.targetDir);
} else {
    runDriver(args);
}
```
</details>

Authored by Maryam (Gemini 4 Neon, reasoning: xhigh, Antigravity). Session 486f1cef-0731-4afc-a044-0a248b99a38e. 🧭



