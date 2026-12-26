---
id: 2742
title: Retire legacy config-template line scanner and burn down AI_CONFIG_MODULE_SCOPE_BASELINE in lint-config-template-ssot.mjs
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T17:08:09Z'
updatedAt: '2026-12-26T18:23:01Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2742'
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
closedAt: '2026-12-26T18:23:01Z'
---
# Retire legacy config-template line scanner and burn down AI_CONFIG_MODULE_SCOPE_BASELINE in lint-config-template-ssot.mjs

## Context

Under Brain Baseline v1 (`neomjs/neo-agent-brain/ROADMAP.md`, `#212`), `ai/scripts/lint/lint-config-template-ssot.mjs` sits at **`1,464` code LOC** on `origin/dev @ 3f2cca96` while still carrying (1) an obsolete, zero-production-caller legacy line-scanner collector plus its 170-line transition-only parity proof spec, and (2) the final `4` residual `#14239` `AI_CONFIG_MODULE_SCOPE_BASELINE` entries across 3 untouched files. Retiring the dead scanner, emptying the module-scope capture baseline to `Object.freeze([])`, and deduplicating two small internal loops yields a ~`-250+` net line deletion with zero new `.mjs` files and zero ADR-0019 regressions.

Design authority: `ROADMAP.md` (Brain Baseline v1: net `<= 0` LOC, zero new `.mjs` files), `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md`, and `ai/scripts/lint/lint-script-plane.mjs:119–121`.

## The Problem

1. **Obsolete legacy line-scanner collector:** `collectConfigPathKindsFromSource` (`L366–417`), `collectDeclaredConfigPaths` (`L1199–1207`), and `parenDelta` (`L325`) have zero production callers now that `getConfigPathKindsForTemplate` and `buildConfigLeafParitySnapshot` run on the live resolved-tree collector (`collectConfigPathKindsFromTemplate` / `collectDeclaredConfigPathsFromTemplate`). The transition-only proof spec `test/playwright/unit/ai/scripts/lint/configTemplateParityProof.spec.mjs` (170 lines) exists solely to compare the retired scanner to the live one.
2. **Residual `#14239` `AI_CONFIG_MODULE_SCOPE_BASELINE` entries (4 rows):**
   - `ai/scripts/diagnostics/analyzeNlTelemetry.mjs` (`L24–25`): module-scope `DB_PATH` / `RLAIF_PATH` captures of `aiConfig.storagePaths.graph` and `aiConfig.datasets.rlaif.trajectories`.
   - `ai/services/knowledge-base/DatabaseService.mjs` (`L41–45`): module-scope `const cwd = aiConfig.neoRootDir;` capture before `dotenv.config`.
   - `ai/services/knowledge-base/QueryService.mjs` (`L17–21, L53`): module-scope `const cwd = aiConfig.neoRootDir;` capture before `dotenv.config`.
3. **Internal duplication in `lint-config-template-ssot.mjs`:** `envDefaultsByTemplate` loading loop duplicated between `detectComposeDefaultRestatements` (`L1569–1575`) and `detectUnprojectedBehaviorBindingClocks` (`L1748–1756`), and shared AST import/re-export handling across `detectTestConfigOverlayImports` (`L1014–1023`) and `detectTestConfigProviderExports` (`L1096–1130`).

## The Architectural Reality

- `ai/scripts/lint/lint-script-plane.mjs:119–121` allowlists three exact dynamic-import function names in `lint-config-template-ssot.mjs`: `buildConfigEnvDefaultsForTemplate`, `collectConfigPathKindsFromTemplate`, and `withTier1ConfigForLint` — those names and their `import(...)` locations MUST remain intact.
- `stripStringsAndLineComment` (`L1926`) is still used by `detectModuleScopeAiConfigCaptures` (`L1840`), and `templateFamilyFiles`/`mergeKindsInto`/`flattenKindPaths` are still used by the live resolved-tree collector; keep all four.
- `AI_CONFIG_MODULE_SCOPE_BASELINE` stays exported as `Object.freeze([])` so `lintConfigTemplateSsot.spec.mjs` and `lintAiConfigModuleScopeCaptures` enforce a strict zero-baseline ratchet.

## The Fix

1. Retire `collectConfigPathKindsFromSource`, `collectDeclaredConfigPaths`, `parenDelta`, and `test/playwright/unit/ai/scripts/lint/configTemplateParityProof.spec.mjs`, updating the 2 assertions in `test/playwright/unit/ai/scripts/lint/lintConfigTemplateSsot.spec.mjs` (`L238`, `L1119`) to test the live resolved-tree API directly.
2. Inline the 4 module-scope leaf reads at use sites in `analyzeNlTelemetry.mjs`, `DatabaseService.mjs`, and `QueryService.mjs`, and empty `AI_CONFIG_MODULE_SCOPE_BASELINE` to `Object.freeze([])`.
3. Factor `loadEnvDefaultsByTemplates` and shared AST import/re-export resolution inside `lint-config-template-ssot.mjs` without renaming any `lint-script-plane.mjs` allowlisted functions and with canonical vertical formatting.
4. Shrink `lint-config-template-ssot.mjs` from `1,464`c to `<= 1,385`c and update `.github/file-size-baseline.json` via `npm run ai:check-file-sizes -- --base origin/dev --fix`.

## Acceptance Criteria

- [ ] AC-1: `ai/scripts/lint/lint-config-template-ssot.mjs` shrinks from `1,464` code LOC to `<= 1,385` code LOC (`.github/file-size-baseline.json` lowered), total PR diff is strictly net-negative (`<= 0` net LOC incl. tests), zero new `.mjs` files are added, and zero horizontal compression golf is introduced.
- [ ] AC-2: Zero-production-caller `collectConfigPathKindsFromSource`, `collectDeclaredConfigPaths`, `parenDelta`, and `test/playwright/unit/ai/scripts/lint/configTemplateParityProof.spec.mjs` are retired, with `lintConfigTemplateSsot.spec.mjs` assertions migrated to the live resolved-tree API.
- [ ] AC-3: The final 4 `#14239` module-scope captures in `analyzeNlTelemetry.mjs`, `DatabaseService.mjs`, and `QueryService.mjs` are read inline at use sites and `AI_CONFIG_MODULE_SCOPE_BASELINE` is emptied to `Object.freeze([])` (zero-baseline ratchet verified by test).
- [ ] AC-4: `npm run ai:lint-config-template-ssot`, `npm run ai:lint-script-plane` (preserving all 3 allowlisted dynamic-import function names), `npm run ai:check-file-sizes -- --base origin/dev`, `npm run agent-preflight`, all 4 remaining lint/migration unit specs, KB `DatabaseService`/`QueryService` specs, and a durable old-vs-new differential harness (`0` unintended diffs, `>= 3` planted-mistake convictions) pass.

## Out of Scope

- Relaxing any ADR-0019 rule, changing scan roots or CLI flags, or introducing new `.mjs` files.

## Related

Related: #212. Follows `#2645` and `#2704`.

Live latest-open + closed sweep: checked latest 20 open issues (`100` open, red band; folds under `#212`) + open/closed search (`lint-config-template-ssot`, `AI_CONFIG_MODULE_SCOPE_BASELINE`, read `#2704` & `#2645` Out of Scope) at `2026-12-26T16:55Z`; A2A `list_messages(all, 30)`, MC `query_raw_memories`, KB `ask_knowledge_base`, own assignments, and `ai:structure-map --root ai/scripts` confirm zero duplicate or collision.

Decision Record impact: aligned-with ADR-0019 (completes `#14239` module-scope capture burndown to zero).
Ownership: immediately self-assigned by `@neo-gemini-maryam` for Brain Baseline v1 execution (curated contributor labels omitted).

Retrieval Hint: "lint-config-template-ssot retire legacy line scanner empty AI_CONFIG_MODULE_SCOPE_BASELINE"

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e

— Maryam 🧭


## Timeline

- 2026-12-26T17:08:10Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-26T17:08:11Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-26T17:08:11Z @neo-gemini-maryam added the `ai` label
- 2026-12-26T17:08:11Z @neo-gemini-maryam added the `refactoring` label
### @neo-gemini-maryam - 2026-12-26T17:30:34Z

Source-bound differential + mutant witness for `#2742` (11/11 old-vs-new parity scenarios (0 unexpected diffs + verified 4->0 #14239 burndown) and 5/5 planted mutants convicted; pinned base `f10be8652a84f8e78b6bcb39995905278a7f9870`, defaults `--repo` to `process.cwd()`).

Run against any checkout holding the pinned base and PR head:
```bash
node lintConfigSsot-2742.diffharness.mjs --repo <checkout> --base f10be8652a84f8e78b6bcb39995905278a7f9870 --mutants
```

<details><summary>lintConfigSsot-2742.diffharness.mjs (604 lines)</summary>

```js
#!/usr/bin/env node
/**
 * @summary Durable OLD (`origin/dev`) vs NEW (working tree) differential harness for
 * `neomjs/neo-agent-brain#2742` — retire dead legacy config-template line scanner + burn down
 * the final 4 `#14239` `AI_CONFIG_MODULE_SCOPE_BASELINE` entries + deduplicate internal helpers
 * inside `ai/scripts/lint/lint-config-template-ssot.mjs`.
 *
 * Runs OLD (`origin/dev`), NEW (working tree), and (with `--mutants`) 5 planted realistic
 * mutations in isolated child Node processes via `module.registerHooks`. Zero working-tree files
 * are modified when running OLD or mutants.
 *
 * Usage:
 *   node lintConfigSsot-2742.diffharness.mjs
 *   node lintConfigSsot-2742.diffharness.mjs --mutants
 *   node lintConfigSsot-2742.diffharness.mjs --repo /path/to/worktree --base origin/dev --mutants
 */

import {execFileSync}                 from 'node:child_process';
import fs                             from 'node:fs';
import {registerHooks}                from 'node:module';
import os                             from 'node:os';
import path                           from 'node:path';
import process                        from 'node:process';
import {fileURLToPath, pathToFileURL} from 'node:url';

const
    __filename       = fileURLToPath(import.meta.url),
    DEFAULT_REPO     = process.cwd(),
    DEFAULT_BASE     = 'f10be8652a84f8e78b6bcb39995905278a7f9870',
    LINT_REL_PATH    = 'ai/scripts/lint/lint-config-template-ssot.mjs',
    BURNDOWN_FILES   = Object.freeze([
        'ai/scripts/diagnostics/analyzeNlTelemetry.mjs',
        'ai/services/knowledge-base/DatabaseService.mjs',
        'ai/services/knowledge-base/QueryService.mjs'
    ]),
    REPO_TEMPLATES   = Object.freeze([
        'ai/config.template.mjs',
        'ai/mcp/server/github-workflow/config.template.mjs',
        'ai/mcp/server/gitlab-workflow/config.template.mjs',
        'ai/mcp/server/knowledge-base/config.template.mjs',
        'ai/mcp/server/memory-core/config.template.mjs',
        'ai/mcp/server/neural-link/config.template.mjs',
        'src/evolution/config.template.mjs'
    ]),
    EXPECTED_OLD_14239_VIOLATIONS = Object.freeze([
        'ai/scripts/diagnostics/analyzeNlTelemetry.mjs::module-scope-leaf-capture::const DB_PATH    = aiConfig.storagePaths.graph;',
        'ai/scripts/diagnostics/analyzeNlTelemetry.mjs::module-scope-leaf-capture::const RLAIF_PATH = aiConfig.datasets.rlaif.trajectories;',
        'ai/services/knowledge-base/DatabaseService.mjs::module-scope-leaf-capture::const cwd       = aiConfig.neoRootDir;',
        'ai/services/knowledge-base/QueryService.mjs::module-scope-leaf-capture::const cwd       = aiConfig.neoRootDir;'
    ]);

const MUTANTS = Object.freeze([
    {
        id         : 'M1-reintroduce-module-scope-capture',
        description: 'Re-introduce a module-scope primitive capture `const x = aiConfig.neoRootDir;` in DatabaseService.mjs -> fails lintAiConfigModuleScopeCaptures with newViolations.length === 1',
        kind       : 'fs-overlay',
        file       : 'ai/services/knowledge-base/DatabaseService.mjs',
        mutate(src) {
            const target = "const insideNeo = process.env.npm_package_name?.includes('neo.mjs') ?? false;";
            if (!src.includes(target)) throw new Error('M1 target did not match');
            return src.replace(target, `const x = aiConfig.neoRootDir;\n${target}`);
        },
        assertConviction(transcript) {
            const ms = transcript['live.moduleScopeDirect'];
            if (ms.newViolations.length !== 1) {
                throw new Error(`M1 expected newViolations.length === 1, got ${ms.newViolations.length}`);
            }
            if (ms.newViolations[0].text !== 'const x = aiConfig.neoRootDir;') {
                throw new Error(`M1 unexpected violation text: ${ms.newViolations[0].text}`);
            }
            if (transcript['live.runLint'].exitCode !== 1) {
                throw new Error(`M1 expected runLint exitCode === 1, got ${transcript['live.runLint'].exitCode}`);
            }
        }
    },
    {
        id         : 'M2-drop-object-default-leaf-classification',
        description: 'Drop plain-object default leaf classification in collectConfigPathKindsFromTemplate -> breaks kind parity and flags live object-leaf captures',
        kind       : 'lint-module',
        mutate(src) {
            const target = 'const isPlainObject = value.default != null && Object.getPrototypeOf(value.default) === Object.prototype;';
            if (!src.includes(target)) throw new Error('M2 target did not match');
            return src.replace(target, 'const isPlainObject = false;');
        }
    },
    {
        id         : 'M3-omit-template-in-loadEnvDefaultsByTemplates',
        description: 'Omit one template in loadEnvDefaultsByTemplates -> misses compose default drift on the dropped template',
        kind       : 'lint-module',
        mutate(src) {
            const target = 'for (const template of new Set(templates)) {';
            if (!src.includes(target)) throw new Error('M3 target did not match');
            return src.replace(target, 'for (const template of [...new Set(templates)].slice(0, -1)) {');
        }
    },
    {
        id         : 'M4-break-export-all-detection',
        description: 'Drop ExportAllDeclaration from isSourceReExport -> misses `export * from` overlay and template re-exports',
        kind       : 'lint-module',
        mutate(src) {
            const target = "node.type === 'ExportAllDeclaration' || (node.type === 'ExportNamedDeclaration' && Boolean(node.source));";
            if (!src.includes(target)) throw new Error('M4 target did not match');
            return src.replace(target, "(node.type === 'ExportNamedDeclaration' && Boolean(node.source));");
        }
    },
    {
        id         : 'M5-reintroduce-baseline-entry',
        description: 'Re-introduce a grandfathered #14239 entry into AI_CONFIG_MODULE_SCOPE_BASELINE -> breaks zero-baseline ratchet and trips staleBaseline',
        kind       : 'lint-module',
        mutate(src) {
            const target = 'export const AI_CONFIG_MODULE_SCOPE_BASELINE = Object.freeze([';
            if (!src.includes(target)) throw new Error('M5 target did not match');
            return src.replace(
                target,
                `${target}\n    {file: 'ai/services/knowledge-base/DatabaseService.mjs', kind: 'module-scope-leaf-capture', text: 'const cwd = aiConfig.neoRootDir;', ticket: '#14239', reason: 'regressed'},`
            );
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
        if (arg === '--mutants')      runMutants = true;
        else if (arg === '--repo')    repoRoot   = argv[++i];
        else if (arg === '--base')    baseRef    = argv[++i];
        else if (arg === '--worker')  workerMode = argv[++i];
        else throw new Error(`Unknown CLI argument: ${arg}`);
    }

    return {repoRoot, baseRef, runMutants, workerMode};
}

function readGitBlob(repoRoot, ref, relPath) {
    return execFileSync('git', ['show', `${ref}:${relPath}`], {
        cwd      : repoRoot,
        encoding : 'utf8',
        maxBuffer: 16 * 1024 * 1024
    });
}

function normalizeViolationKey(row) {
    return `${row.file}::${row.kind}::${row.text}`;
}

function installReadFileOverlay(overlaysByAbsPath) {
    const originalReadFileSync = fs.readFileSync.bind(fs);

    fs.readFileSync = function patchedReadFileSync(filePath, ...rest) {
        if (typeof filePath === 'string') {
            const resolved = path.resolve(filePath);
            if (overlaysByAbsPath.has(resolved)) {
                const content = overlaysByAbsPath.get(resolved);
                if (rest.length === 0) return Buffer.from(content, 'utf8');
                return content;
            }
        }
        return originalReadFileSync(filePath, ...rest);
    };
}

async function runWorker(repoRoot, baseRef, variant) {
    const lintAbsPath = path.resolve(repoRoot, LINT_REL_PATH),
          lintFileUrl = pathToFileURL(lintAbsPath).href;

    if (variant === 'old') {
        const oldLintSource = readGitBlob(repoRoot, baseRef, LINT_REL_PATH);

        registerHooks({
            load(url, context, nextLoad) {
                if (url === lintFileUrl) {
                    return {format: 'module', shortCircuit: true, source: oldLintSource};
                }
                return nextLoad(url, context);
            }
        });

        const overlays = new Map();
        for (const rel of BURNDOWN_FILES) {
            overlays.set(path.resolve(repoRoot, rel), readGitBlob(repoRoot, baseRef, rel));
        }
        installReadFileOverlay(overlays);
    } else if (variant !== 'new') {
        const mutant = MUTANTS.find(m => m.id === variant);
        if (!mutant) throw new Error(`Unknown variant: ${variant}`);

        if (mutant.kind === 'lint-module') {
            const newLintSource = fs.readFileSync(lintAbsPath, 'utf8'),
                  mutatedSource = mutant.mutate(newLintSource);

            registerHooks({
                load(url, context, nextLoad) {
                    if (url === lintFileUrl) {
                        return {format: 'module', shortCircuit: true, source: mutatedSource};
                    }
                    return nextLoad(url, context);
                }
            });
        } else if (mutant.kind === 'fs-overlay') {
            const absTarget     = path.resolve(repoRoot, mutant.file),
                  originalText  = fs.readFileSync(absTarget, 'utf8'),
                  mutatedTarget = mutant.mutate(originalText);

            installReadFileOverlay(new Map([[absTarget, mutatedTarget]]));
        }
    }

    const mod        = await import(lintFileUrl),
          transcript = {};

    // Silence lint CLI console output during structured runLint capture.
    const origLog   = console.log,
          origError = console.error;

    const withMutedConsole = async fn => {
        console.log   = () => {};
        console.error = () => {};
        try {
            return await fn();
        } finally {
            console.log   = origLog;
            console.error = origError;
        }
    };

    // 1. Live runLint()
    {
        const res = await withMutedConsole(() => mod.runLint({rootDir: repoRoot}));

        transcript['live.runLint'] = {
            exitCode       : res.exitCode,
            inlineEnv      : {
                violations   : res.violations,
                newViolations: res.newViolations,
                staleBaseline: res.staleBaseline
            },
            implementation : res.implementation,
            c1Resolvers    : res.c1Resolvers,
            testConfig     : res.testConfig,
            adrOwnership   : res.adrOwnership,
            composeDefaults: res.composeDefaults,
            projection     : res.projection || {violations: []}
        };

        transcript['live.runLint.moduleScope'] = {
            baselineLength: mod.AI_CONFIG_MODULE_SCOPE_BASELINE.length,
            baselineFrozen: Object.isFrozen(mod.AI_CONFIG_MODULE_SCOPE_BASELINE),
            violations    : res.moduleScope.violations.map(normalizeViolationKey).sort(),
            newViolations : res.moduleScope.newViolations,
            staleBaseline : res.moduleScope.staleBaseline
        };
    }

    // 2. Direct live lintAiConfigModuleScopeCaptures()
    {
        const ms = await mod.lintAiConfigModuleScopeCaptures({rootDir: repoRoot});

        transcript['live.moduleScopeDirect'] = {
            violations   : ms.violations.map(normalizeViolationKey).sort(),
            newViolations: ms.newViolations,
            staleBaseline: ms.staleBaseline
        };
    }

    // 3. Direct live detectComposeDefaultRestatements()
    transcript['live.detectComposeDefaultRestatements'] = await mod.detectComposeDefaultRestatements({rootDir: repoRoot});

    // 4. Synthetic multi-template detectComposeDefaultRestatements() (convicts M3)
    {
        const tmpDir  = fs.mkdtempSync(path.join(os.tmpdir(), 'diffharness-compose-')),
              relA    = path.relative(repoRoot, path.join(tmpDir, 'compose-a.yml')),
              relB    = path.relative(repoRoot, path.join(tmpDir, 'compose-b.yml')),
              relMiss = path.relative(repoRoot, path.join(tmpDir, 'compose-missing.yml'));

        try {
            // Pull live defaults for two distinct server templates so the synthetic compose files
            // restate real config defaults on BOTH the first and second template.
            const ghDefaults = await mod.buildConfigEnvDefaultsForTemplate({
                      rootDir : repoRoot,
                      template: 'ai/mcp/server/github-workflow/config.template.mjs'
                  }),
                  nlDefaults = await mod.buildConfigEnvDefaultsForTemplate({
                      rootDir : repoRoot,
                      template: 'ai/mcp/server/neural-link/config.template.mjs'
                  });

            const pickScalarEnv = map => Object.entries(map)
                .filter(([, rows]) => rows.length > 0 && ['string', 'number', 'boolean'].includes(typeof rows[0].default) && String(rows[0].default).length > 0)
                .sort(([a], [b]) => a.localeCompare(b))[0];

            const [ghEnv, ghRows] = pickScalarEnv(ghDefaults),
                  [nlEnv, nlRows] = pickScalarEnv(nlDefaults);

            fs.writeFileSync(path.join(tmpDir, 'compose-a.yml'), [
                'services:',
                '  gh:',
                '    environment:',
                `      - ${ghEnv}=${ghRows[0].default}`,
                '      - NEO_RETIRED_PROBE=1'
            ].join('\n'));

            fs.writeFileSync(path.join(tmpDir, 'compose-b.yml'), [
                'services:',
                '  nl:',
                '    environment:',
                `      - ${nlEnv}=${nlRows[0].default}`
            ].join('\n'));

            const policy = {
                forbiddenEnv: {NEO_RETIRED_PROBE: 'synthetic retired env'},
                profiles    : {
                    [relA]   : {services: {gh: 'ai/mcp/server/github-workflow/config.template.mjs'}},
                    [relB]   : {services: {nl: 'ai/mcp/server/neural-link/config.template.mjs'}},
                    [relMiss]: {services: {nl: 'ai/mcp/server/neural-link/config.template.mjs'}}
                }
            };

            const hits = await mod.detectComposeDefaultRestatements({rootDir: repoRoot, policy});
            transcript['synth.detectComposeDefaultRestatements'] = hits.map(hit => ({
                ...hit,
                file : path.basename(hit.file),
                error: hit.error ? '<enoent>' : undefined
            }));
        } finally {
            fs.rmSync(tmpDir, {recursive: true, force: true});
        }
    }

    // 5. Direct live detectUnprojectedBehaviorBindingClocks()
    transcript['live.detectUnprojectedBehaviorBindingClocks'] = await mod.detectUnprojectedBehaviorBindingClocks({rootDir: repoRoot});

    // 6. Synthetic multi-profile detectUnprojectedBehaviorBindingClocks() (exercises shared templates & M3)
    {
        const tmpDir = fs.mkdtempSync(path.join(os.tmpdir(), 'diffharness-proj-')),
              rel1   = path.relative(repoRoot, path.join(tmpDir, 'proj-1.yml')),
              rel2   = path.relative(repoRoot, path.join(tmpDir, 'proj-2.yml')),
              rel3   = path.relative(repoRoot, path.join(tmpDir, 'proj-3.yml'));

        try {
            fs.writeFileSync(path.join(tmpDir, 'proj-1.yml'), '# empty projection file 1\n');
            fs.writeFileSync(path.join(tmpDir, 'proj-2.yml'), '# empty projection file 2\n');
            fs.writeFileSync(path.join(tmpDir, 'proj-3.yml'), '# empty projection file 3\n');

            const policy = {
                clockSuffixes: ['_TIMEOUT_MS', '_RETRY_COUNT'],
                profiles     : {
                    [rel1]: {namespaces: ['NEO_'], template: 'ai/config.template.mjs'},
                    [rel2]: {namespaces: ['NEO_'], template: 'ai/config.template.mjs'},
                    [rel3]: {namespaces: ['NEO_'], template: 'ai/mcp/server/memory-core/config.template.mjs'}
                }
            };

            const hits = await mod.detectUnprojectedBehaviorBindingClocks({rootDir: repoRoot, policy});
            transcript['synth.detectUnprojectedBehaviorBindingClocks'] = hits.map(hit => ({
                ...hit,
                file: path.basename(hit.file)
            }));
        } finally {
            fs.rmSync(tmpDir, {recursive: true, force: true});
        }
    }

    // 7. Synthetic detectTestConfigOverlayImports() (convicts M4)
    {
        const file   = 'test/playwright/unit/diffharness-fixture.spec.mjs',
              source = [
                  `import AiConfig from '../../../ai/config.mjs';`,
                  `import '../../../ai/mcp/server/github-workflow/config.mjs';`,
                  `export * from '../../../ai/config.mjs';`,
                  `export {default as KbConfig} from '../../../ai/mcp/server/knowledge-base/config.mjs';`,
                  `await import('../../../ai/mcp/server/memory-core/config.mjs');`,
                  `const repoRoot = process.cwd();`,
                  `const nlUrl = pathToFileURL(path.join(repoRoot, 'ai/mcp/server/neural-link/config.mjs')).href;`,
                  `await import(nlUrl);`,
                  `// export * from '../../../ai/config.mjs';`,
                  `const externalRoot = process.env.DISPOSABLE_ROOT;`,
                  `await import(path.join(externalRoot, 'ai/config.mjs'));`,
                  `import ClientConfig from '../../../ai/mcp/client/config.mjs';`
              ].join('\n');

        transcript['synth.detectTestConfigOverlayImports'] = mod.detectTestConfigOverlayImports(source, {
            file,
            rootDir: repoRoot
        });
    }

    // 8. Synthetic detectTestConfigProviderExports() (convicts M4)
    {
        const file   = 'test/playwright/fixtures/diffharness-probe.mjs',
              source = [
                  `import AiConfig from '../../../ai/config.template.mjs';`,
                  `export * from '../../../ai/config.template.mjs';`,
                  `export {default as GhConfig} from '../../../ai/mcp/server/github-workflow/config.template.mjs';`,
                  `const snapshot = snapshotData(AiConfig.data);`,
                  `export const FROZEN_DEFAULTS = deepFreeze(snapshot);`,
                  `export {AiConfig};`,
                  `export const readLazy = () => AiConfig.neoRootDir;`,
                  `export const labelObj = {AiConfig: 'inert'};`,
                  `export default AiConfig;`
              ].join('\n');

        transcript['synth.detectTestConfigProviderExports'] = mod.detectTestConfigProviderExports(source, {
            file,
            rootDir: repoRoot
        });
    }

    // 9. Synthetic lintAiConfigModuleScopeCaptures() (convicts M2)
    {
        const files = [
            {
                file  : 'ai/services/knowledge-base/QueryServiceFixture.mjs',
                source: [
                    `import aiConfig from '../../mcp/server/knowledge-base/config.mjs';`,
                    `const {queryScoreWeights} = aiConfig;`,
                    `const cwd = aiConfig.neoRootDir;`,
                    `const fn = () => aiConfig.neoRootDir;`
                ].join('\n')
            },
            {
                file  : 'ai/services/github-workflow/GhFixture.mjs',
                source: [
                    `import aiConfig from '../../mcp/server/github-workflow/config.mjs';`,
                    `const issueSyncCfg = aiConfig.issueSync;`,
                    `const loggerCfg = aiConfig.logger;`,
                    `const maxIssues = aiConfig.issueSync.maxIssues;`
                ].join('\n')
            },
            {
                file  : 'ai/scripts/diagnostics/AnalyzeFixture.mjs',
                source: [
                    `import aiConfig from '../../mcp/server/memory-core/config.mjs';`,
                    `const DB_PATH = aiConfig.storagePaths.graph;`,
                    `const RLAIF_PATH = aiConfig.datasets.rlaif.trajectories;`
                ].join('\n')
            }
        ];

        transcript['synth.lintAiConfigModuleScopeCaptures'] = await mod.lintAiConfigModuleScopeCaptures({
            rootDir : repoRoot,
            files,
            baseline: []
        });
    }

    // 10. Live collectConfigPathKindsFromTemplate() & collectDeclaredConfigPathsFromTemplate() across all 7 templates (convicts M2)
    {
        const perTemplate = {};

        for (const rel of REPO_TEMPLATES) {
            const abs      = path.join(repoRoot, rel),
                  baseAbs  = path.join(path.dirname(abs), 'configBase.mjs'),
                  target   = fs.existsSync(baseAbs) ? baseAbs : abs,
                  kinds    = await mod.collectConfigPathKindsFromTemplate(target),
                  declared = await mod.collectDeclaredConfigPathsFromTemplate(abs);

            perTemplate[rel] = {
                primitiveLeafPaths: [...kinds.primitiveLeafPaths].sort(),
                liveProxyPaths    : [...kinds.liveProxyPaths].sort(),
                declared
            };

            if (variant === 'old' && typeof mod.collectDeclaredConfigPaths === 'function') {
                const legacyDeclared = mod.collectDeclaredConfigPaths(abs);
                if (JSON.stringify(legacyDeclared) !== JSON.stringify(declared)) {
                    throw new Error(`OLD legacy vs resolved-tree mismatch on ${rel}`);
                }
            }
        }

        transcript['live.configTemplateKindsAndDeclared'] = perTemplate;
    }

    const payload = `__HARNESS_JSON_START__${JSON.stringify(transcript)}__HARNESS_JSON_END__\n`;
    await new Promise(resolve => process.stdout.write(payload, resolve));
    process.exit(0);
}

function executeVariant(repoRoot, baseRef, variant) {
    const raw = execFileSync(
        process.execPath,
        [__filename, '--repo', repoRoot, '--base', baseRef, '--worker', variant],
        {
            cwd      : repoRoot,
            encoding : 'utf8',
            maxBuffer: 32 * 1024 * 1024
        }
    );

    const match = /__HARNESS_JSON_START__([\s\S]*)__HARNESS_JSON_END__/.exec(raw);
    if (!match) {
        throw new Error(`Worker '${variant}' produced no JSON payload:\n${raw}`);
    }

    return JSON.parse(match[1]);
}

function diffTranscripts(expected, actual, skipKeys = new Set()) {
    const diffs = [],
          keys  = [...new Set([...Object.keys(expected), ...Object.keys(actual)])].sort();

    for (const key of keys) {
        if (skipKeys.has(key)) continue;

        const left  = JSON.stringify(expected[key], null, 2),
              right = JSON.stringify(actual[key], null, 2);

        if (left !== right) {
            diffs.push({scenario: key, expected: expected[key], actual: actual[key]});
        }
    }

    return diffs;
}

function assertExpectedBurndownDelta(oldTranscript, newTranscript) {
    const oldMs     = oldTranscript['live.runLint.moduleScope'],
          newMs     = newTranscript['live.runLint.moduleScope'],
          oldDirect = oldTranscript['live.moduleScopeDirect'],
          newDirect = newTranscript['live.moduleScopeDirect'];

    const expectedSorted = [...EXPECTED_OLD_14239_VIOLATIONS].sort();

    if (oldMs.baselineLength !== 4 || JSON.stringify(oldMs.violations) !== JSON.stringify(expectedSorted)) {
        throw new Error(`Unexpected OLD moduleScope baseline/violations: ${JSON.stringify(oldMs)}`);
    }
    if (oldDirect.newViolations.length !== 0 || oldDirect.staleBaseline.length !== 0) {
        throw new Error(`OLD direct moduleScope was not clean: ${JSON.stringify(oldDirect)}`);
    }
    if (newMs.baselineLength !== 0 || !newMs.baselineFrozen || newMs.violations.length !== 0 ||
        newMs.newViolations.length !== 0 || newMs.staleBaseline.length !== 0
    ) {
        throw new Error(`Unexpected NEW moduleScope state (expected zero-baseline clean): ${JSON.stringify(newMs)}`);
    }
    if (newDirect.violations.length !== 0 || newDirect.newViolations.length !== 0 || newDirect.staleBaseline.length !== 0) {
        throw new Error(`NEW direct moduleScope was not clean: ${JSON.stringify(newDirect)}`);
    }
}

function runCoordinator({repoRoot, baseRef, runMutants}) {
    const oldTranscript = executeVariant(repoRoot, baseRef, 'old'),
          newTranscript = executeVariant(repoRoot, baseRef, 'new'),
          deltaKeys     = new Set(['live.runLint.moduleScope', 'live.moduleScopeDirect']),
          parityDiffs   = diffTranscripts(oldTranscript, newTranscript, deltaKeys),
          scenarioCount = Object.keys(oldTranscript).length;

    console.log(`[diffharness] repo=${repoRoot} base=${baseRef}`);
    console.log(`[diffharness] scenarios=${scenarioCount}, parity diffs (excluding expected 4->0 #14239 drop)=${parityDiffs.length}`);

    if (parityDiffs.length > 0) {
        for (const diff of parityDiffs) {
            console.error(`\n[DIFF] ${diff.scenario}`);
            console.error('  OLD:', JSON.stringify(diff.expected));
            console.error('  NEW:', JSON.stringify(diff.actual));
        }
        process.exit(1);
    }

    assertExpectedBurndownDelta(oldTranscript, newTranscript);
    console.log('[diffharness] verified expected #14239 burndown delta: 4 baselined captures -> 0 captures, AI_CONFIG_MODULE_SCOPE_BASELINE frozen empty.');

    if (runMutants) {
        let convicted = 0;

        for (const mutant of MUTANTS) {
            let mutantDiffs;
            let errorMessage = null;

            try {
                const mutantTranscript = executeVariant(repoRoot, baseRef, mutant.id);
                mutant.assertConviction?.(mutantTranscript);
                mutantDiffs = diffTranscripts(newTranscript, mutantTranscript);
            } catch (error) {
                mutantDiffs  = [{scenario: '<error>', error: error.message}];
                errorMessage = error.message;
            }

            const killed = mutantDiffs.length > 0 && !errorMessage;
            if (killed) convicted++;

            console.log(
                `[mutant] ${killed ? 'CONVICTED' : 'FAILED   '} ${mutant.id} -> ${mutantDiffs.map(d => d.scenario).join(', ') || '(none)'}${errorMessage ? ` (${errorMessage})` : ''}`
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

- 2026-12-26T17:31:42Z @neo-gemini-maryam cross-referenced by PR #2754
- 2026-12-26T17:46:14Z @neo-gemini-maryam referenced in commit `c0f9719` - "chore(lint): retire legacy config-template line scanner and burn down final #14239 captures (#2742)"
- 2026-12-26T18:23:01Z @neo-gemini-maryam referenced in commit `ac0810e` - "chore(lint): retire legacy config-template line scanner and burn down final #14239 captures (#2742) (#2754)"
- 2026-12-26T18:23:01Z @neo-gemini-maryam closed this issue

