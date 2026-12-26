---
id: 2775
title: Shrink prepareManagedAgentWorkspace.mjs below RED band via existing fleet siblings
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T19:00:30Z'
updatedAt: '2026-12-26T20:23:23Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2775'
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
closedAt: '2026-12-26T20:23:23Z'
---
# Shrink prepareManagedAgentWorkspace.mjs below RED band via existing fleet siblings

Owned Brain Baseline v1 subtractive consolidation (`@neo-gemini-maryam`; curated contributor labels omitted because immediately owned and executed).

## Context

Under Brain Baseline v1 (`ROADMAP.md`, `#212`), `ai/services/fleet/prepareManagedAgentWorkspace.mjs` sits at `2,200` Acorn code LOC (`ai:check-file-sizes`) — one of the last RED-band (`> 2,000c`) files in `.github/file-size-baseline.json`. Consolidating verbatim cross-file duplicates and relocating pure plan validation, Codex TOML rendering/merging, and generic resident-file/receipt custody helpers into existing one-way siblings under `ai/services/fleet/` brings `prepareManagedAgentWorkspace.mjs` decisively below RED (`~1,710c–1,770c`, `<= 1,950c`) with `0` new `.mjs` files and strictly net-negative repo LOC (`~ -55c` to `-75c`).

## The Problem

Even after `#2646` and `#2709`, `prepareManagedAgentWorkspace.mjs` still carries:
1. Five verbatim cross-file duplicates already living in `ai/services/fleet/managedAgentWorkspacePlan.mjs` (`FORBIDDEN_LOGICAL_FIELDS`, `assertSafeLogicalTree`, `assertExactRecord`, `assertLogicalString`, `isPortableAbsolutePath`, `assertPlan` — `-58c` pure duplication) plus pure plan validation and plan-history transforms (`LOGICAL_PLAN_KEYS`, `LOGICAL_SERVER_KEYS`, `validateManagedAgentWorkspacePlan`, `previousNodeRuntimePlan`, `previousPlacementPlan`, `previousVocabularyPlans`, `localizePlan`).
2. Pure Codex TOML constants, projections, rendering, and table-merging helpers (`CODEX_*` constants, `renderCodexProjectConfig`, `renderCodexMcpTable`, `codexMcpServerName`, `projectCodexOwnedProjection`, `codexHomeOwnedProjection`, `renderCodexRemoteTrustBlock`, `mergeCodexTransport`, `trimTomlTableSuffix`, `findTomlMcpTable`, pure switch-rewrite transform) that belong beside `ai/services/fleet/codexConfigToml.mjs` (`188c`).
3. Cross-file duplicates with `ai/services/fleet/residentFile.mjs` (`146c`: repeated `ENOENT -> null`, `{path, status, ownedKeys}`, `divergentArtifact`/`divergentError`, `parseJsonObject`/`parseOptionalJsonObject`) and generic resident-file/receipt custody helpers (`readTrustedText`, `readSafeOptionalJson`, `artifactRecord`, `writtenStatus`, `ignoreEnoent`, `relativeWithin`, `markUpdatedIfMatched`, `writeManagedFile`, `backupAndPublishJson`, receipt read/write/remove/projection convergence, `hashContent`, `convergeTextArtifact`, `ensureDirectoryArtifact`, `canonicalize`).

## The Architectural Reality

- Structure map verified (`npm run ai:structure-map -- --root ai/services/fleet --files --loc`): `managedAgentWorkspacePlan.mjs` (`350c`), `codexConfigToml.mjs` (`188c`), and `residentFile.mjs` (`146c`) are ALREADY imported one-way by `prepareManagedAgentWorkspace.mjs` with zero reverse dependency, zero `AiConfig` imports, and ample headroom under `1,000c`.
- **Static guard anchors (MUST stay verbatim):**
  - `prepareManagedAgentWorkspace.spec.mjs:321-333`: scans every `.mjs` under `ai/` and `src/` for the literal substring `'prepareManagedAgentWorkspace.mjs'` and asserts ONLY `startAgentProvisioned.mjs` matches — NEVER mention `'prepareManagedAgentWorkspace.mjs'` in any sibling string or JSDoc (error prefix `'prepareManagedAgentWorkspace:'` without `.mjs` is safe).
  - `prepareManagedAgentWorkspace.spec.mjs:335-406`: loads `managedAgentWorkspacePlan.mjs` in a sandboxed child process denying `fs*`/`config*`/`process`/`AiConfig`/`Neo` (`node:util` is permitted and verified).
- Decision Record impact: aligned-with ADR-0019 (`0` new `AiConfig` imports/indirection, `0` shared-config test mutations).

## The Fix

1. Deduplicate the 5 verbatim plan validators + `assertPlan` between `prepareManagedAgentWorkspace.mjs` and `managedAgentWorkspacePlan.mjs` and move pure plan validation / history transforms into `managedAgentWorkspacePlan.mjs`.
2. Move pure Codex TOML constants, rendering, projection, and table-merging helpers into `codexConfigToml.mjs`.
3. Deduplicate `ENOENT`, artifact-record, `divergentError`, and JSON-object guards between `prepareManagedAgentWorkspace.mjs` and `residentFile.mjs` and move generic resident-file/receipt custody helpers into `residentFile.mjs`.
4. Lower `ai/services/fleet/prepareManagedAgentWorkspace.mjs` in `.github/file-size-baseline.json` below `2,000c` (exiting RED band).

## Acceptance Criteria

- [ ] **AC-1:** `ai/services/fleet/prepareManagedAgentWorkspace.mjs` drops from `2,200c` to `<= 1,950c` (exiting RED band `> 2,000c`), all touched siblings stay `< 1,000c`, `0` new `.mjs` files, strictly `net <= 0` repo LOC, zero compression golf, and `npm run ai:check-file-sizes -- --base origin/dev` passes.
- [ ] **AC-2:** All static & ADR-0019 guards pass (`prepareManagedAgentWorkspace.spec.mjs` literal-scan and sandboxed-plan loader guards, `ai:lint-config-template-ssot`, `ai:check-undeclared-names`, `check-aiconfig-antipatterns`, `check-aiconfig-test-mutation`, `agent-preflight --no-fix`).
- [ ] **AC-3:** All owning and consumer Playwright unit suites (`prepareManagedAgentWorkspace.spec.mjs`, `codexConfigToml.spec.mjs`, `launchProfileCustody.spec.mjs`, `startAgentProvisioned.spec.mjs`, `FleetLifecycleService.spec.mjs`, `FleetControlBridge.spec.mjs`, `FleetRegistryService.spec.mjs`, `McpLaunchAdmissionService.spec.mjs`, `mcpLaunchAdmission.spec.mjs`, `moveSeatHomes.spec.mjs`, `relocatedSeatHome.spec.mjs`, `seatRuntimeRecord.spec.mjs`, `ownModeMcpPlane.spec.mjs`, `bootstrapWorktree.spec.mjs`) pass AND a portable source-bound differential + planted-mutant witness (`0` unexpected diffs, `>= 5/5` mutants convicted) proves exact runtime parity.

## Out of Scope

- Changing workspace layout, harness provisioning semantics, or creating new `.mjs` files.

## Related

- Parent: `#212`
- Prior slices: `#2646`, `#2709`

Live latest-open + closed sweep: checked latest open (`151` open, red band — folds under `#212`) + open/closed search (`prepareManagedAgentWorkspace`, read `#2709`), A2A `list_messages({status:'all', limit:30})`, `query_raw_memories`, `ask_knowledge_base`, and own assignments at `2026-12-26T18:57Z`; zero duplicate or open-PR overlap.

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e

Retrieval Hint: "prepareManagedAgentWorkspace.mjs RED exit managedAgentWorkspacePlan codexConfigToml residentFile"


## Timeline

### @neo-gemini-maryam - 2026-12-26T19:24:04Z

### Portable differential + mutation witness (`96b38598` vs worktree)

Root-executed from `brain-2775-prepare-workspace-red-exit`:
- Differential oracle: `base=96b38598 cases=41 diffs=0`
- Planted mutants convicted: **8/8** (`M1` canonical equality skip, `M2` localize keeps HTTP transport, `M3` Codex v1 header skip, `M4` TOML trailing comment trim drop, `M5` receipt divergence skip, `M6` retire hash guard skip, `M7` divergent reason drop, `M8` Antigravity receipt symlink guard skip)
- Local suite: 912/912 Playwright unit tests passing across all fleet workspace/Codex/resident/Antigravity specs

<details>
<summary>Portable witness script (<code>prepareWorkspace-2775.diffharness.mjs</code>, 36,575 bytes — run with <code>node /tmp/prepareWorkspace-2775.diffharness.mjs --worktree . --base-ref 96b38598</code>)</summary>

```mjs
#!/usr/bin/env node
/**
 * Portable differential + mutation witness for neomjs/neo-agent-brain#2775:
 * compares base commit (96b38598) vs candidate worktree across plan validation,
 * Codex TOML rendering/merging/switch-rewriting, resident-file receipt custody,
 * and end-to-end prepareManagedAgentWorkspace temp-dir runs, then convicts 8
 * planted mutants across all 4 refactored modules.
 *
 * Usage:
 *   node /tmp/prepareWorkspace-2775.diffharness.mjs [--worktree <dir>] [--base-ref <ref>]
 */
import {execFileSync}  from 'node:child_process';
import fs              from 'node:fs/promises';
import os              from 'node:os';
import path            from 'node:path';
import process         from 'node:process';
import {pathToFileURL} from 'node:url';
import {isDeepStrictEqual} from 'node:util';

const
    DEFAULT_WORKTREE = process.cwd(),
    DEFAULT_BASE_REF = '96b38598';

function parseCli(argv) {
    let worktree = DEFAULT_WORKTREE, baseRef = DEFAULT_BASE_REF;

    for (let i = 0; i < argv.length; i++) {
        if (argv[i] === '--worktree' && argv[i + 1]) worktree = path.resolve(argv[++i]);
        else if (argv[i] === '--base-ref' && argv[i + 1]) baseRef = argv[++i]
    }
    return {worktree, baseRef}
}

async function materializeBase(worktree, baseRef, destDir) {
    await fs.mkdir(destDir, {recursive: true});
    const archive = execFileSync('git', ['archive', '--format=tar', baseRef, 'ai', 'src', 'package.json'], {
        cwd      : worktree,
        maxBuffer: 256 * 1024 * 1024
    });
    execFileSync('tar', ['-xf', '-', '-C', destDir], {input: archive});
    await fs.symlink(path.join(worktree, 'node_modules'), path.join(destDir, 'node_modules'))
}

async function materializeCandidateFleetOverlay(worktree, destDir) {
    const fleetDest = path.join(destDir, 'ai', 'services', 'fleet');
    await fs.mkdir(path.join(destDir, 'ai', 'services'), {recursive: true});
    await fs.cp(path.join(worktree, 'ai', 'services', 'fleet'), fleetDest, {recursive: true});
    await fs.symlink(path.join(worktree, 'ai', 'services', 'shared'), path.join(destDir, 'ai', 'services', 'shared'));
    await fs.symlink(path.join(worktree, 'ai', 'scripts'), path.join(destDir, 'ai', 'scripts'));
    await fs.symlink(path.join(worktree, 'src'), path.join(destDir, 'src'));
    await fs.symlink(path.join(worktree, 'package.json'), path.join(destDir, 'package.json'));
    await fs.symlink(path.join(worktree, 'node_modules'), path.join(destDir, 'node_modules'))
}

async function loadBundle(rootDir) {
    const fleet = file => pathToFileURL(path.join(rootDir, 'ai', 'services', 'fleet', file)).href;
    const [workspace, plan, codex, resident, agFiles] = await Promise.all([
        import(fleet('prepareManagedAgentWorkspace.mjs')),
        import(fleet('managedAgentWorkspacePlan.mjs')),
        import(fleet('codexConfigToml.mjs')),
        import(fleet('residentFile.mjs')),
        import(fleet('generateAntigravityMcpFiles.mjs'))
    ]);
    return {workspace, plan, codex, resident, agFiles}
}

function normalizePaths(value, tokens) {
    if (typeof value === 'string') {
        let out = value;
        for (const [needle, label] of tokens) {
            if (needle) out = out.split(needle).join(label)
        }
        return out
    }
    if (Array.isArray(value)) return value.map(item => normalizePaths(item, tokens));
    if (value && typeof value === 'object') {
        const out = {};
        for (const key of Object.keys(value).sort()) {
            out[normalizePaths(key, tokens)] = normalizePaths(value[key], tokens)
        }
        return out
    }
    return value
}

function captureOutcome(fn) {
    return Promise.resolve().then(fn).then(
        value => ({ok: true, value}),
        error => ({
            ok      : false,
            name    : error?.name || 'Error',
            code    : error?.code ?? null,
            message : error?.message || String(error),
            artifact: error?.artifact ?? null
        })
    )
}

async function snapshotDir(rootDir, tokens) {
    const files = {};

    async function walk(dir) {
        const entries = await fs.readdir(dir, {withFileTypes: true}).catch(() => []);
        entries.sort((a, b) => a.name.localeCompare(b.name));
        for (const entry of entries) {
            const full = path.join(dir, entry.name);
            const rel  = path.relative(rootDir, full);
            if (entry.isSymbolicLink()) {
                files[rel] = {type: 'symlink', target: normalizePaths(await fs.readlink(full), tokens)}
            } else if (entry.isDirectory()) {
                files[rel] = {type: 'dir'};
                await walk(full)
            } else {
                const raw = await fs.readFile(full, 'utf8');
                files[rel] = {type: 'file', content: normalizePaths(raw, tokens)}
            }
        }
    }

    await walk(rootDir);
    return files
}

async function createFakeRuntime(rootDir) {
    const runtimeRoot = path.join(rootDir, 'agentos-runtime');
    const nodePath    = path.join(rootDir, 'fake-node');
    const entrypoints = [
        'ai/mcp/server/memory-core/mcp-server.mjs',
        'ai/mcp/server/knowledge-base/mcp-server.mjs',
        'ai/mcp/server/neural-link/mcp-server.mjs',
        'ai/mcp/server/github-workflow/mcp-server.mjs',
        'ai/mcp/server/gitlab-workflow/mcp-server.mjs',
        'ai/mcp/client/fleetMcpLauncher.mjs',
        'ai/mcp/client/stdioToStreamableHttp.mjs'
    ];
    for (const rel of entrypoints) {
        const full = path.join(runtimeRoot, rel);
        await fs.mkdir(path.dirname(full), {recursive: true});
        await fs.writeFile(full, '// stub\n', 'utf8')
    }
    await fs.writeFile(nodePath, '#!/bin/sh\nexit 0\n', {mode: 0o755});
    await fs.chmod(nodePath, 0o755);
    return {runtimeRoot, nodePath}
}

function tenantTarget(base = 'https://tenant.example.com/agentos') {
    return {
        kind            : 'tenant',
        credentialEnvVar: 'NEO_MCP_REMOTE_TOKEN',
        resources       : {
            'memory-core'   : {url: `${base}/mc/mcp`},
            'knowledge-base': {url: `${base}/kb/mcp`}
        }
    }
}

function fullMatrix(overrides = {}) {
    return {
        'memory-core'    : true,
        'knowledge-base' : true,
        'neural-link'    : true,
        'github-workflow': true,
        'gitlab-workflow': false,
        ...overrides
    }
}

function makeLaunchAdmission(keys, identity = 'neo-gemini-maryam') {
    const grants = {};
    for (const key of keys) {
        const id = `grant-${key}`.padEnd(24, '0');
        grants[key] = `${id}.${'a'.repeat(43)}`
    }
    return {issuer: 'http://127.0.0.1:41999', identity, grants}
}

async function runSuite(bundle, sandboxRoot) {
    const {workspace, plan: planMod, codex, resident, agFiles} = bundle;
    const realSandbox = await fs.realpath(sandboxRoot);
    const {runtimeRoot, nodePath} = await createFakeRuntime(realSandbox);
    const planeRoot   = path.join(realSandbox, 'plane-data');
    const tokens      = [
        [realSandbox, '<SANDBOX>'],
        [sandboxRoot, '<SANDBOX>']
    ];
    const norm        = value => normalizePaths(value, tokens);
    const results     = {};

    const residentEnv = {
        'neural-link'    : {NEO_PLANE_DATA_ROOT: planeRoot, NEO_NL_PORT: '8081'},
        'github-workflow': {NEO_PLANE_DATA_ROOT: planeRoot},
        'gitlab-workflow': {NEO_PLANE_DATA_ROOT: planeRoot}
    };
    const noopHydrate = async () => ({hydrated: []});

    // === Suite A: Plan creation, validation & rejection ===
    const validCodexPlan = planMod.createManagedAgentWorkspacePlan({
        agent    : {id: 'seat-alpha', harnessType: 'codex', model: 'gpt-6-sol', reasoningEffort: 'high'},
        mcpMatrix: fullMatrix(),
        mcpTarget: tenantTarget()
    });
    results.planValidCodex    = validCodexPlan;
    results.planValidGitlab   = planMod.createManagedAgentWorkspacePlan({
        agent    : {id: 'seat-gl', harnessType: 'claude-code', forge: 'gitlab'},
        mcpMatrix: fullMatrix({'memory-core': false, 'knowledge-base': false, 'github-workflow': false, 'gitlab-workflow': true}),
        mcpTarget: null
    });
    results.planValidKimi     = planMod.createManagedAgentWorkspacePlan({
        agent    : {id: 'seat-kimi', harnessType: 'kimi-code'},
        mcpMatrix: fullMatrix(),
        mcpTarget: tenantTarget()
    });
    results.planRefusalGitlab = planMod.mcpDeclarationRefusal({
        harnessType: 'kimi-code', mcpMatrix: fullMatrix({'gitlab-workflow': true}), forge: 'gitlab'
    });
    results.planRemoteMap     = planMod.createRemoteServerMap(validCodexPlan.mcpServers);
    results.planLaunchEnv     = planMod.launchRowEnvNames({
        ...validCodexPlan.mcpServers.find(s => s.key === 'neural-link'),
        runtimeEnv: [...validCodexPlan.mcpServers.find(s => s.key === 'neural-link').runtimeEnv, 'NEO_PLANE_DATA_ROOT']
    });

    const invalidPlanInputs = [
        ['nullInput', null],
        ['unknownField', {agent: {id: 'a', harnessType: 'codex'}, mcpMatrix: fullMatrix(), extra: 1}],
        ['missingMatrix', {agent: {id: 'a', harnessType: 'codex'}}],
        ['forbiddenField', {agent: {id: 'a', harnessType: 'codex'}, mcpMatrix: fullMatrix(), token: 'x'}],
        ['absPathPosix', {agent: {id: '/etc/passwd', harnessType: 'codex'}, mcpMatrix: fullMatrix()}],
        ['absPathWin', {agent: {id: 'C:\\secret', harnessType: 'codex'}, mcpMatrix: fullMatrix()}],
        ['absPathUnc', {agent: {id: '\\\\srv\\share', harnessType: 'codex'}, mcpMatrix: fullMatrix()}],
        ['badForge', {agent: {id: 'a', harnessType: 'codex', forge: 'bitbucket'}, mcpMatrix: fullMatrix()}],
        ['nonBoolMatrix', {agent: {id: 'a', harnessType: 'codex'}, mcpMatrix: fullMatrix({'neural-link': 'yes'})}],
        ['badTargetKind', {agent: {id: 'a', harnessType: 'codex'}, mcpMatrix: fullMatrix(), mcpTarget: {...tenantTarget(), kind: 'other'}}],
        ['badCredEnv', {agent: {id: 'a', harnessType: 'codex'}, mcpMatrix: fullMatrix(), mcpTarget: {...tenantTarget(), credentialEnvVar: 'WRONG'}}],
        ['malformedUrl', {agent: {id: 'a', harnessType: 'codex'}, mcpMatrix: fullMatrix(), mcpTarget: {kind: 'tenant', credentialEnvVar: 'NEO_MCP_REMOTE_TOKEN', resources: {'memory-core': {url: 'not-a-url'}, 'knowledge-base': {url: 'https://a.test/kb/mcp'}}}}],
        ['urlWithQuery', {agent: {id: 'a', harnessType: 'codex'}, mcpMatrix: fullMatrix(), mcpTarget: {kind: 'tenant', credentialEnvVar: 'NEO_MCP_REMOTE_TOKEN', resources: {'memory-core': {url: 'https://a.test/mc/mcp?x=1'}, 'knowledge-base': {url: 'https://a.test/kb/mcp'}}}}],
        ['splitBases', {agent: {id: 'a', harnessType: 'codex'}, mcpMatrix: fullMatrix(), mcpTarget: {kind: 'tenant', credentialEnvVar: 'NEO_MCP_REMOTE_TOKEN', resources: {'memory-core': {url: 'https://a.test/mc/mcp'}, 'knowledge-base': {url: 'https://b.test/kb/mcp'}}}}],
        ['noTargetRange', {agent: {id: 'a', harnessType: 'codex'}, mcpMatrix: fullMatrix(), mcpTarget: null}],
        ['unknownHarness', {agent: {id: 'a', harnessType: 'unknown-cli'}, mcpMatrix: fullMatrix(), mcpTarget: tenantTarget()}],
        ['nonPlainDate', {agent: new Date(), mcpMatrix: fullMatrix()}]
    ];
    results.invalidPlanCreation = {};
    for (const [label, input] of invalidPlanInputs) {
        results.invalidPlanCreation[label] = await captureOutcome(() => planMod.createManagedAgentWorkspacePlan(input))
    }

    // Accessor, symbol, cycle checks
    const withGetter = {agent: {id: 'a', harnessType: 'codex'}, mcpMatrix: fullMatrix()};
    Object.defineProperty(withGetter, 'mcpTarget', {enumerable: true, get() { return null }});
    const withSym    = {agent: {id: 'a', harnessType: 'codex'}, mcpMatrix: fullMatrix(), [Symbol('s')]: 1};
    const cyclic     = {agent: {id: 'a', harnessType: 'codex'}, mcpMatrix: fullMatrix()};
    cyclic.mcpTarget = cyclic;
    results.invalidPlanCreation.accessor = await captureOutcome(() => planMod.createManagedAgentWorkspacePlan(withGetter));
    results.invalidPlanCreation.symbol   = await captureOutcome(() => planMod.createManagedAgentWorkspacePlan(withSym));
    results.invalidPlanCreation.cycle    = await captureOutcome(() => planMod.createManagedAgentWorkspacePlan(cyclic));

    // Plan coherence validation through applyManagedAgentWorkspacePlan
    const baseApplyArgs = {
        targetRepoRoot    : path.join(realSandbox, 'unused-repo'),
        instanceRoot      : path.join(realSandbox, 'unused-instances'),
        agentosRuntimeRoot: runtimeRoot,
        nodePath,
        hydrateWorkspace  : noopHydrate,
        residentMcpEnv    : residentEnv
    };
    const tamperedPlans = [
        ['driftMatrix', (() => { const p = structuredClone(validCodexPlan); p.mcpServers[2].enabled = false; return p })()],
        ['badProfile', (() => { const p = structuredClone(validCodexPlan); p.artifactProfile = 'claude-code'; return p })()],
        ['sparseArray', (() => { const p = structuredClone(validCodexPlan); delete p.mcpServers[0]; return p })()],
        ['badTargetField', (() => { const p = structuredClone(validCodexPlan); p.mcpServers[2].target = 'bogus'; return p })()],
        ['splitTenantCred', (() => { const p = structuredClone(validCodexPlan); p.mcpServers[0].credentialEnvVar = 'OTHER_VAR'; return p })()],
        ['emptyRuntimeEnv', (() => { const p = structuredClone(validCodexPlan); p.mcpServers[2].runtimeEnv.push(''); return p })()]
    ];
    results.planApplyValidation = {};
    for (const [label, badPlan] of tamperedPlans) {
        results.planApplyValidation[label] = norm(await captureOutcome(() =>
            workspace.applyManagedAgentWorkspacePlan({...baseApplyArgs, plan: badPlan})
        ))
    }

    // === Suite B: Codex TOML + end-to-end Codex workspace preparation ===
    const sampleToml = [
        'cli_auth_credentials_store = "file"',
        'mcp_oauth_credentials_store = "file"',
        'model = "gpt-5-old"',
        '',
        '[features]',
        'memories = true',
        ''
    ].join('\n');
    results.codexTomlPure = {
        header1    : codex.parseTomlTableHeader('[mcp_servers."neo-mjs-neural-link"] # comment'),
        header2    : codex.parseTomlTableHeader('[[permission.rules]]'),
        readSeat   : codex.readCodexSeatSettings(sampleToml),
        appliedSeat: codex.applyCodexSeatSettings(sampleToml, {model: 'gpt-6-new', reasoningEffort: 'max'})
    };

    const codexRoot = path.join(realSandbox, 'codex-case');
    const codexRepo = path.join(codexRoot, 'instances', 'codex-seat', 'neomjs', 'neo');
    const codexInst = path.join(codexRoot, 'instances');
    await fs.mkdir(codexRepo, {recursive: true});

    const codexAgent = {
        id             : 'codex-seat',
        harnessType    : 'codex',
        model          : 'gpt-6-sol',
        reasoningEffort: 'high',
        mcpServers     : fullMatrix({'github-workflow': false})
    };
    const codexPrepareOpts = (overrides = {}) => ({
        agent             : codexAgent,
        targetRepoRoot    : codexRepo,
        instanceRoot      : codexInst,
        agentosRuntimeRoot: runtimeRoot,
        nodePath,
        mcpTarget         : tenantTarget(),
        residentMcpEnv    : residentEnv,
        hydrateWorkspace  : noopHydrate,
        ...overrides
    });

    results.codexCreate = norm(await workspace.prepareManagedAgentWorkspace(codexPrepareOpts()));
    results.codexMatch  = norm(await workspace.prepareManagedAgentWorkspace(codexPrepareOpts()));

    // Inject resident comment after a table + revert header to v1 + flip switches -> tests rewriteCodexProjectSwitches + trimTomlTableSuffix + mergeCodexTransport
    const codexProjFile = path.join(codexRepo, '.codex', 'config.toml');
    const existingCodex = await fs.readFile(codexProjFile, 'utf8');
    const v1Header      = '# Fleet-managed Neo MCP tables: executable paths come from the installed canonical checkout; cwd/project paths stay bound to this prepared resident checkout; enabled values are the current Brain projection.';
    const withCommentAndV1 = existingCodex
        .replace(/^# Fleet-managed Neo MCP tables:[^\n]+/, v1Header)
        .replace('[mcp_servers."neo-mjs-neural-link"]', '# resident note above neural-link\n[mcp_servers."neo-mjs-neural-link"]')
        .replace('startup_timeout_sec = 30\ntool_timeout_sec = 120\n\n[mcp_servers."neo-mjs-knowledge-base"]', 'startup_timeout_sec = 30\ntool_timeout_sec = 120\nenabled = true\n# resident trailing comment\n\n[mcp_servers."neo-mjs-knowledge-base"]');
    await fs.writeFile(codexProjFile, withCommentAndV1, 'utf8');

    results.codexSwitchFlip = norm(await workspace.prepareManagedAgentWorkspace(codexPrepareOpts({
        agent: {...codexAgent, mcpServers: fullMatrix({'neural-link': false, 'github-workflow': true})}
    })));
    results.codexAfterSwitchFile = norm(await fs.readFile(codexProjFile, 'utf8'));

    // Codex home launch tables with launchAdmission + receipt + retirement + tampered divergence
    const codexAdmission   = makeLaunchAdmission(['neural-link']);
    const codexLaunchedRes = await workspace.prepareManagedAgentWorkspace(codexPrepareOpts({
        agent          : {...codexAgent, mcpServers: fullMatrix({'github-workflow': false})},
        launchAdmission: codexAdmission
    }));
    results.codexLaunched = norm(codexLaunchedRes);

    // Tamper home launch table -> must fail closed via convergeReceiptedProjection
    const codexHomeFile = path.join(codexLaunchedRes.instanceHome, 'config.toml');
    const origCodexHome = await fs.readFile(codexHomeFile, 'utf8');
    const badCodexHome  = origCodexHome.replace('"--server","neural-link"', '"--server","tampered"');
    if (badCodexHome === origCodexHome) throw new Error('codex home tamper did not match');
    await fs.writeFile(codexHomeFile, badCodexHome, 'utf8');
    results.codexHomeTampered = norm(await captureOutcome(() => workspace.prepareManagedAgentWorkspace(codexPrepareOpts({
        agent          : {...codexAgent, mcpServers: fullMatrix({'github-workflow': false})},
        launchAdmission: codexAdmission
    }))));
    // Restore and opt out of remote MCP -> removes remote trust block & retires home launch table
    await fs.writeFile(codexHomeFile, origCodexHome, 'utf8');
    results.codexOptOutRemote = norm(await workspace.prepareManagedAgentWorkspace(codexPrepareOpts({
        agent          : {...codexAgent, mcpServers: fullMatrix({'memory-core': false, 'knowledge-base': false, 'github-workflow': false})},
        mcpTarget      : null,
        launchAdmission: null
    })));

    // Pre-receipt legacy stdio Codex config upgraded to tenant HTTP (tests localizePlan + mergeCodexTransport)
    const codexLegacyRoot = path.join(realSandbox, 'codex-legacy');
    const codexLegacyRepo = path.join(codexLegacyRoot, 'repo');
    const codexLegacyInst = path.join(codexLegacyRoot, 'instances');
    await fs.mkdir(path.join(codexLegacyRepo, '.codex'), {recursive: true});
    const stdioSeed = [
        v1Header,
        `[mcp_servers."neo-mjs-memory-core"]\ncommand = ${JSON.stringify(nodePath)}\nargs = ${JSON.stringify([path.join(runtimeRoot, 'ai/mcp/server/memory-core/mcp-server.mjs')])}\nenv_vars = ${JSON.stringify(planMod.MANAGED_WORKSPACE_MCP_SERVER_DESCRIPTORS['memory-core'].runtimeEnv)}\nstartup_timeout_sec = 30\ntool_timeout_sec = 120`,
        `[mcp_servers."neo-mjs-knowledge-base"]\ncommand = ${JSON.stringify(nodePath)}\nargs = ${JSON.stringify([path.join(runtimeRoot, 'ai/mcp/server/knowledge-base/mcp-server.mjs')])}\nenv_vars = ${JSON.stringify(planMod.MANAGED_WORKSPACE_MCP_SERVER_DESCRIPTORS['knowledge-base'].runtimeEnv)}\nstartup_timeout_sec = 30\ntool_timeout_sec = 120`,
        `[mcp_servers."neo-mjs-neural-link"]\ncommand = ${JSON.stringify(nodePath)}\nargs = ${JSON.stringify([path.join(runtimeRoot, 'ai/mcp/server/neural-link/mcp-server.mjs'), '--cwd', runtimeRoot])}\nenv_vars = ${JSON.stringify([...planMod.MANAGED_WORKSPACE_MCP_SERVER_DESCRIPTORS['neural-link'].runtimeEnv, 'NEO_PLANE_DATA_ROOT'])}\nstartup_timeout_sec = 30\ntool_timeout_sec = 120`,
        `[mcp_servers."neo-mjs-github-workflow"]\ncommand = ${JSON.stringify(nodePath)}\nargs = ${JSON.stringify([path.join(runtimeRoot, 'ai/mcp/server/github-workflow/mcp-server.mjs')])}\nenv_vars = ${JSON.stringify([...planMod.MANAGED_WORKSPACE_MCP_SERVER_DESCRIPTORS['github-workflow'].runtimeEnv, 'NEO_PLANE_DATA_ROOT'])}\nstartup_timeout_sec = 30\ntool_timeout_sec = 120\nenabled = false`,
        `[mcp_servers."neo-mjs-gitlab-workflow"]\ncommand = ${JSON.stringify(nodePath)}\nargs = ${JSON.stringify([path.join(runtimeRoot, 'ai/mcp/server/gitlab-workflow/mcp-server.mjs')])}\nenv_vars = ${JSON.stringify([...planMod.MANAGED_WORKSPACE_MCP_SERVER_DESCRIPTORS['gitlab-workflow'].runtimeEnv, 'NEO_PLANE_DATA_ROOT'])}\nstartup_timeout_sec = 30\ntool_timeout_sec = 120\nenabled = false`,
        '# operator footer comment',
        ''
    ].join('\n\n');
    await fs.writeFile(path.join(codexLegacyRepo, '.codex', 'config.toml'), stdioSeed, 'utf8');
    results.codexLegacyUpgrade = norm(await workspace.prepareManagedAgentWorkspace({
        agent             : {id: 'legacy-codex', harnessType: 'codex', mcpServers: fullMatrix({'github-workflow': false})},
        targetRepoRoot    : codexLegacyRepo,
        instanceRoot      : codexLegacyInst,
        agentosRuntimeRoot: runtimeRoot,
        nodePath,
        mcpTarget         : tenantTarget(),
        residentMcpEnv    : residentEnv,
        hydrateWorkspace  : noopHydrate
    }));
    results.codexSnapshot = await snapshotDir(codexRoot, tokens);

    // === Suite C: Resident-file custody, divergence, Antigravity storage & workspace MCP ===
    const resRoot = path.join(realSandbox, 'resident-case');
    await fs.mkdir(resRoot, {recursive: true});
    const settingsFile = path.join(resRoot, 'settings.json');
    results.residentSettingCreate   = norm(await resident.convergeJsonSetting({filePath: settingsFile, key: 'autoMemoryDirectory', value: '/mem/a', trustedRoot: resRoot, fileSystem: fs}));
    results.residentSettingMatch    = norm(await resident.convergeJsonSetting({filePath: settingsFile, key: 'autoMemoryDirectory', value: '/mem/a', trustedRoot: resRoot, fileSystem: fs}));
    results.residentSettingDiv      = norm(await captureOutcome(() => resident.convergeJsonSetting({filePath: settingsFile, key: 'autoMemoryDirectory', value: '/mem/b', trustedRoot: resRoot, fileSystem: fs})));
    results.residentSettingRelocate = norm(await resident.convergeJsonSetting({filePath: settingsFile, key: 'autoMemoryDirectory', value: '/mem/b', previousValue: '/mem/a', trustedRoot: resRoot, fileSystem: fs}));
    results.residentSettingInsert   = norm(await resident.convergeJsonSetting({filePath: settingsFile, key: 'otherKey', value: 42, trustedRoot: resRoot, fileSystem: fs}));
    results.residentSettingWithdraw = await resident.withdrawJsonSetting({filePath: settingsFile, key: 'autoMemoryDirectory', value: '/mem/b', trustedRoot: resRoot, fileSystem: fs});
    results.residentSettingAfter    = await fs.readFile(settingsFile, 'utf8');
    results.residentEscapeSymlink   = norm(await captureOutcome(() => resident.assertNoSymlinkSegments({rootPath: resRoot, targetPath: path.join(resRoot, '..', 'outside'), fileSystem: fs, label: 'escape'})));
    results.residentDivergentShape  = norm((() => { const e = resident.divergentArtifact(settingsFile, 'k', 'why'); return {name: e.name, code: e.code, message: e.message, artifact: e.artifact} })());

    // Antigravity app_storage & workspace MCP (including symlinked receipt refusal!)
    const agHome = path.join(realSandbox, 'ag-case', 'home');
    const agRepo = path.join(realSandbox, 'ag-case', 'repo');
    await fs.mkdir(agHome, {recursive: true});
    await fs.mkdir(agRepo, {recursive: true});
    results.agStorageCreate = norm(await workspace.convergeAntigravityAppStorage({instanceHome: agHome, fileSystem: fs}));
    results.agStorageMatch  = norm(await workspace.convergeAntigravityAppStorage({instanceHome: agHome, fileSystem: fs}));
    await fs.writeFile(path.join(agHome, 'app_storage.json'), JSON.stringify({autoCheckForUpdates: 'true', theme: 'dark'}, null, 2) + '\n', 'utf8');
    results.agStorageUpdate = norm(await workspace.convergeAntigravityAppStorage({instanceHome: agHome, fileSystem: fs}));
    await fs.writeFile(path.join(agHome, 'app_storage.json'), JSON.stringify({autoCheckForUpdates: 'bogus'}, null, 2) + '\n', 'utf8');
    results.agStorageDiv    = norm(await captureOutcome(() => workspace.convergeAntigravityAppStorage({instanceHome: agHome, fileSystem: fs})));

    const agServers = Object.fromEntries(
        ['memory-core', 'knowledge-base', 'neural-link', 'github-workflow', 'gitlab-workflow']
            .map(k => [`neo-mjs-${k}`, {command: '/bin/sh', args: [`${k}.sh`], disabled: k === 'gitlab-workflow'}])
    );
    const agExclusion = {verified: true, repoRoot: agRepo, paths: [agFiles.ANTIGRAVITY_MCP_WORKSPACE_FILE, agFiles.ANTIGRAVITY_MEMORY_FILE]};
    results.agWsCreate = norm(await workspace.convergeAntigravityWorkspaceMcp({targetRepoRoot: agRepo, instanceHome: agHome, mcpServers: agServers, exclusion: agExclusion, fileSystem: fs}));
    results.agWsMatch  = norm(await workspace.convergeAntigravityWorkspaceMcp({targetRepoRoot: agRepo, instanceHome: agHome, mcpServers: agServers, exclusion: agExclusion, fileSystem: fs}));
    // Symlinked receipt must be refused!
    const agSymHome = path.join(realSandbox, 'ag-case', 'sym-home');
    await fs.mkdir(agSymHome, {recursive: true});
    await fs.symlink(path.join(agHome, 'app_storage.json'), path.join(agSymHome, '.neo-fleet-antigravity-workspace.json'));
    results.agWsSymReceipt = norm(await captureOutcome(() => workspace.convergeAntigravityWorkspaceMcp({
        targetRepoRoot: agRepo, instanceHome: agSymHome, mcpServers: agServers, exclusion: agExclusion, fileSystem: fs
    })));

    // === Suite D: End-to-end Claude Desktop, Claude Code (seat instructions retirement), OpenCode ===
    const cdRoot   = path.join(realSandbox, 'claude-desktop-case');
    const cdRepo   = path.join(cdRoot, 'repo');
    const cdInst   = path.join(cdRoot, 'instances');
    const cdCfg    = path.join(cdRoot, 'host-home');
    await fs.mkdir(cdRepo, {recursive: true});
    await fs.mkdir(cdCfg, {recursive: true});
    const cdAdmission = makeLaunchAdmission(['memory-core', 'knowledge-base', 'neural-link', 'github-workflow']);
    const cdCreateRes = await workspace.prepareManagedAgentWorkspace({
        agent             : {id: 'cd-seat', harnessType: 'claude-desktop', mcpServers: fullMatrix()},
        targetRepoRoot    : cdRepo,
        instanceRoot      : cdInst,
        claudeConfigRoot  : cdCfg,
        agentosRuntimeRoot: runtimeRoot,
        nodePath,
        mcpTarget         : tenantTarget(),
        residentMcpEnv    : residentEnv,
        launchAdmission   : cdAdmission,
        hydrateWorkspace  : noopHydrate
    });
    results.cdCreate = norm(cdCreateRes);
    // Tamper Claude Desktop profile -> must refuse
    const cdProfile = path.join(cdCreateRes.instanceHome, 'claude_desktop_config.json');
    await fs.writeFile(cdProfile, (await fs.readFile(cdProfile, 'utf8')).replace('neo-gemini-maryam', 'evil-user'), 'utf8');
    results.cdProfileTampered = norm(await captureOutcome(() => workspace.prepareManagedAgentWorkspace({
        agent             : {id: 'cd-seat', harnessType: 'claude-desktop', mcpServers: fullMatrix()},
        targetRepoRoot    : cdRepo,
        instanceRoot      : cdInst,
        claudeConfigRoot  : cdCfg,
        agentosRuntimeRoot: runtimeRoot,
        nodePath,
        mcpTarget         : tenantTarget(),
        residentMcpEnv    : residentEnv,
        launchAdmission   : cdAdmission,
        hydrateWorkspace  : noopHydrate
    })));

    // Claude Code: seat instructions projection + retirement + hand-edited retirement refusal (tests retireReceiptBoundFile)
    const ccRoot = path.join(realSandbox, 'claude-code-case');
    const ccRepo = path.join(ccRoot, 'repo');
    const ccInst = path.join(ccRoot, 'instances');
    await fs.mkdir(ccRepo, {recursive: true});
    const ccOpts = (repoSlug = 'neomjs/neo') => ({
        agent             : {id: 'cc-seat', harnessType: 'claude-code', mcpServers: fullMatrix(), metadata: {repo: {repoSlug, cloneUrl: 'https://github.com/neomjs/neo.git'}}},
        targetRepoRoot    : ccRepo,
        instanceRoot      : ccInst,
        agentosRuntimeRoot: runtimeRoot,
        nodePath,
        mcpTarget         : tenantTarget(),
        residentMcpEnv    : residentEnv,
        hydrateWorkspace  : noopHydrate
    });
    // First run with no CLAUDE.md in repo -> projects seat instructions with receipt
    const ccCreateRes = await workspace.prepareManagedAgentWorkspace(ccOpts());
    results.ccCreateProjected = norm(ccCreateRes);
    // Now add CLAUDE.md to repo (so seat stops taking projected home file) AND hand-edit the projected home file -> must refuse retirement!
    await fs.writeFile(path.join(ccRepo, 'CLAUDE.md'), '# Repo instructions\n', 'utf8');
    const ccInstrFile = path.join(ccCreateRes.instanceHome, 'CLAUDE.md');
    const origCcInstr = await fs.readFile(ccInstrFile, 'utf8');
    await fs.writeFile(ccInstrFile, origCcInstr + '\n# person edit\n', 'utf8');
    results.ccRetireEditedRefused = norm(await captureOutcome(() => workspace.prepareManagedAgentWorkspace(ccOpts())));
    // Restore pristine Fleet bytes -> retirement succeeds!
    await fs.writeFile(ccInstrFile, origCcInstr, 'utf8');
    results.ccRetirePristine = norm(await workspace.prepareManagedAgentWorkspace(ccOpts()));

    // OpenCode end-to-end with launchAdmission + wake plant
    const ocRoot = path.join(realSandbox, 'opencode-case');
    const ocRepo = path.join(ocRoot, 'repo');
    const ocInst = path.join(ocRoot, 'instances');
    await fs.mkdir(ocRepo, {recursive: true});
    const ocAdmission = makeLaunchAdmission(['neural-link']);
    results.ocCreate = norm(await workspace.prepareManagedAgentWorkspace({
        agent             : {id: 'oc-seat', harnessType: 'opencode', mcpServers: fullMatrix()},
        targetRepoRoot    : ocRepo,
        instanceRoot      : ocInst,
        agentosRuntimeRoot: runtimeRoot,
        nodePath,
        mcpTarget         : tenantTarget(),
        residentMcpEnv    : residentEnv,
        launchAdmission   : ocAdmission,
        hydrateWorkspace  : noopHydrate
    }));
    results.ocSnapshot = await snapshotDir(ocRoot, tokens);

    return results
}

function diffObjects(base, cand, trail = '') {
    if (isDeepStrictEqual(base, cand)) return [];
    if (!base || !cand || typeof base !== 'object' || typeof cand !== 'object' || Array.isArray(base) !== Array.isArray(cand)) {
        return [{path: trail || '<root>', base, cand}]
    }
    const keys = new Set([...Object.keys(base), ...Object.keys(cand)]);
    const diffs = [];
    for (const key of [...keys].sort()) {
        const next = trail ? `${trail}.${key}` : key;
        if (!Object.hasOwn(base, key)) diffs.push({path: next, base: '<missing>', cand: cand[key]});
        else if (!Object.hasOwn(cand, key)) diffs.push({path: next, base: base[key], cand: '<missing>'});
        else diffs.push(...diffObjects(base[key], cand[key], next))
    }
    return diffs
}

const MUTANTS = [
    {
        id     : 'M1-plan-skip-canonical-equality',
        file   : 'managedAgentWorkspacePlan.mjs',
        target : "assertApply(isDeepStrictEqual(plan, expected), 'plan does not match the canonical logical projection.');",
        replace: "// MUTANT: skipped canonical equality check"
    },
    {
        id     : 'M2-plan-localize-keeps-http-transport',
        file   : 'managedAgentWorkspacePlan.mjs',
        target : "? {...server, target: 'resident', transport: 'stdio', url: null, credentialEnvVar: null}",
        replace: "? {...server, target: 'resident', transport: server.transport, url: null, credentialEnvVar: null}"
    },
    {
        id     : 'M3-codex-skip-v1-header-upgrade',
        file   : 'codexConfigToml.mjs',
        target : "for (const line of source.replace(CODEX_PROJECT_HEADER_V1, CODEX_PROJECT_HEADER).split('\\n')) {",
        replace: "for (const line of source.split('\\n')) {"
    },
    {
        id     : 'M4-codex-drop-comment-trim',
        file   : 'codexConfigToml.mjs',
        target : "return source.replace(/(?:\\r?\\n[ \\t]*(?:#[^\\r\\n]*)?)*[ \\t]*$/, '')",
        replace: "return source"
    },
    {
        id     : 'M5-resident-skip-receipt-divergence',
        file   : 'residentFile.mjs',
        target : "if (hasActual && !recorded.includes(actualHash) && !isFormerProjection?.(actual)) {",
        replace: "if (false && hasActual && !recorded.includes(actualHash) && !isFormerProjection?.(actual)) {"
    },
    {
        id     : 'M6-resident-skip-retire-hash-guard',
        file   : 'residentFile.mjs',
        target : "if (recorded !== hashContent(existing)) throw divergentArtifact(filePath, ownedLabel, editedReason);",
        replace: "// MUTANT: skipped retire content hash guard"
    },
    {
        id     : 'M7-resident-drop-divergent-reason',
        file   : 'residentFile.mjs',
        target : "artifact: {path: filePath, status: WORKSPACE_ARTIFACT_STATES.DIVERGENT, ownedKeys, ...(reason ? {reason} : {})}",
        replace: "artifact: {path: filePath, status: WORKSPACE_ARTIFACT_STATES.DIVERGENT, ownedKeys}"
    },
    {
        id     : 'M8-workspace-skip-ag-receipt-symlink-check',
        file   : 'prepareManagedAgentWorkspace.mjs',
        target : "await assertNoSymlinkSegments({rootPath: instanceHome, targetPath: receiptPath, fileSystem, label: 'Antigravity workspace receipt'});",
        replace: "// MUTANT: skipped Antigravity workspace receipt symlink check"
    }
];

async function main() {
    const {worktree, baseRef} = parseCli(process.argv.slice(2));
    const tmpRoot = await fs.mkdtemp(path.join(os.tmpdir(), 'pw2775-witness-'));

    const runDir = path.join(tmpRoot, 'run');
    const runAtFixedSandbox = async bundle => {
        await fs.rm(runDir, {recursive: true, force: true});
        await fs.mkdir(runDir, {recursive: true});
        return runSuite(bundle, runDir)
    };

    try {
        const baseDir = path.join(tmpRoot, 'base');
        const candDir = path.join(tmpRoot, 'candidate');
        await materializeBase(worktree, baseRef, baseDir);
        await materializeCandidateFleetOverlay(worktree, candDir);

        const [baseBundle, candBundle] = await Promise.all([loadBundle(baseDir), loadBundle(candDir)]);
        const baseOut = await runAtFixedSandbox(baseBundle);
        const candOut = await runAtFixedSandbox(candBundle);
        const diffs   = diffObjects(baseOut, candOut);

        console.log(`differential: base=${baseRef} cases=${Object.keys(baseOut).length} diffs=${diffs.length}`);
        if (diffs.length) {
            console.error(JSON.stringify(diffs.slice(0, 5), null, 2));
            process.exitCode = 1;
            return
        }

        let convicted = 0;
        for (const mutant of MUTANTS) {
            const mutDir = path.join(tmpRoot, `mut-${mutant.id}`);
            await materializeCandidateFleetOverlay(worktree, mutDir);

            const targetPath = path.join(mutDir, 'ai', 'services', 'fleet', mutant.file);
            const before     = await fs.readFile(targetPath, 'utf8');
            if (!before.includes(mutant.target)) {
                throw new Error(`Mutant ${mutant.id} anchor not found in ${mutant.file}`)
            }
            await fs.writeFile(targetPath, before.replace(mutant.target, mutant.replace), 'utf8');

            const mutBundle = await loadBundle(mutDir);
            let   mutDiffs;
            try {
                const mutOut = await runAtFixedSandbox(mutBundle);
                mutDiffs     = diffObjects(baseOut, mutOut)
            } catch (error) {
                mutDiffs = [{path: '<thrown>', base: 'no-throw', cand: error.message}]
            }

            if (mutDiffs.length > 0) {
                convicted++;
                console.log(`mutant CONVICTED ${mutant.id}: ${mutDiffs.length} diff(s) [first: ${mutDiffs[0].path}]`)
            } else {
                console.error(`mutant SURVIVED  ${mutant.id}`)
            }
        }

        console.log(`mutants: ${convicted}/${MUTANTS.length} convicted`);
        if (convicted !== MUTANTS.length) process.exitCode = 1
    } finally {
        await fs.rm(tmpRoot, {recursive: true, force: true})
    }
}

main().catch(error => {
    console.error(error);
    process.exit(1)
});
```

</details>


- 2026-12-26T19:26:32Z @neo-gemini-maryam cross-referenced by PR #2785

