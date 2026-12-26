---
id: 2743
title: 'Deduplicate MailboxService.mjs WAL/cohort repair, requestPublish guards, row projection, and shared SQL fragments (Pass 2)'
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T17:08:12Z'
updatedAt: '2026-12-26T18:23:33Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2743'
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
closedAt: '2026-12-26T18:23:33Z'
---
# Deduplicate MailboxService.mjs WAL/cohort repair, requestPublish guards, row projection, and shared SQL fragments (Pass 2)

## Context

Under Brain Baseline v1 (`neomjs/neo-agent-brain/ROADMAP.md`, `#212`), `ai/services/memory-core/MailboxService.mjs` sits at **`4,020` code LOC** on `origin/dev @ 3f2cca96` — the largest remaining Red-band file in Brain by over `1,500` code LOC (only Pass-1 `#2671` has run). Two verified dead zero-caller methods plus four substantial duplication clusters (including shared pure SQL fragment builders with existing `ai/services/memory-core/helpers/mailboxObservation.mjs`) deliver a clean `-260` to `-340` code LOC reduction with zero new `.mjs` files and zero behavior drift.

Design authority: `ROADMAP.md` (Brain Baseline v1: net `<= 0` LOC, zero new `.mjs` files), `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md`, `test/playwright/unit/ai/services/fleet/wireOperatorComposeWriter.spec.mjs:405–417`, `test/playwright/unit/ai/services/memory-core/MailboxService.GraphIdentities.spec.mjs:135–147`, and `test/playwright/unit/ai/services/memory-core/MailboxService.ListMessagesCost.spec.mjs`.

## The Problem

1. **Dead zero-caller methods:** `getHealthcheckPreview` (`L6932–6958`, `21`c — superseded per `L6843`, 0 production callers; only 2 dead-method test blocks in `MailboxService.spec.mjs`) and `revisePublishRequest` (`L6121–6123`, `3`c — 0 callers repo-wide).
2. **WAL/cohort repair & storage identity-variant duplication:** `getMailboxGraphProjectionRepairCandidates` (`L2837–2850`) duplicates `trackInFlightPromise` (`L2215–2235`); `ensureBroadcastCohortStamps`, `classifyMailboxGraphProjectionCandidates`, and `repairMessageGraphIntegrity` duplicate WAL stats, cache hydration, unresolved candidate loading, broadcast-cohort lookup, and `setImmediate` event-loop yields (`4` sites); SQLite identity-variant `IN (?, ...)` placeholders are rebuilt across 3 sites.
3. **`requestPublish` refusal guards & revision assembly duplication:** ~18 repeated `if (...) { throw refuseRequestPublish(code, message); }` checks and duplicate revision/publication/task assembly across `addMessage` and `editPublishRequest`.
4. **Row projection & shared SQL fragment duplication:** `_projectMailboxRow` (`L4888–4958`) re-walks `sourceEdges` instead of reusing existing `getMessageRouteFacts`, `getBroadcastDeliveryEdge`, and `hasBroadcastDeliveryEdges`; `MailboxService.mjs#buildMailboxMatchQuery`/`listMessages` and existing `ai/services/memory-core/helpers/mailboxObservation.mjs#buildObservationQuery` duplicate `legacyBroadcastPredicate`, `since` `strftime`, `taggedConceptGroups` `EXISTS`, `priorityRank` `CASE`, and `expiredSince` SQL fragments.
5. **`transitionTask` & wake-settle helper duplication:** Repeated `SENT_BY`/`SENT_TO` endpoint extraction, `VALID_TASK_STATES` guards, `{success: false, rowsAffected: 0, reason, task}` error builders, and `TASK:` prefix normalization.

## The Architectural Reality

- Zero open PRs touch `ai/services/memory-core/MailboxService.mjs` or `ai/services/memory-core/helpers/mailboxObservation.mjs`.
- Critical static guards to preserve verbatim:
  - `test/playwright/unit/ai/services/fleet/wireOperatorComposeWriter.spec.mjs:405–417` asserts 5 exact template literal substrings exist verbatim inside `MailboxService.mjs` (`Invalid new task state: ${newState}`, `Task not found: ${taskId}`, `Message ${taskId} is not an A2A Task (missing task.state)`, `Unauthorized: ${me} is neither originator nor assignee for task ${taskId}`, `` Unauthorized: ${me} as ${role} cannot transition \`${currentState} → ${newState}\`${allowedHint} ``) — keep all 5 verbatim in `MailboxService.mjs`.
  - `MailboxService.GraphIdentities.spec.mjs:135–147` bans importing `identityRoots.mjs` or `agentFamilyResolution.mjs` in `MailboxService.mjs` and `helpers/mailboxIdentityEndpoints.mjs`.
  - `MailboxService.ListMessagesCost.spec.mjs` enforces SQLite `INDEXED BY` query plans (`idx_edges_source`, `idx_edges_legacy_broadcast`) — shared SQL fragment builders MUST preserve every `INDEXED BY` clause verbatim.

## The Fix

1. Retire zero-caller `getHealthcheckPreview` (plus its dead-method tests in `MailboxService.spec.mjs`) and `revisePublishRequest`.
2. Deduplicate WAL/cohort repair hydration + `trackInFlightPromise` reuse + `yieldEventLoop()` + SQLite identity-variant placeholder builder.
3. Factor `assertPublish` / `assertPublishDigestMatches` and shared revision/publication/task assembly for `requestPublish`.
4. Reuse existing route/broadcast helpers in `_projectMailboxRow`, extract pure shared SQL fragment builders into existing `ai/services/memory-core/helpers/mailboxObservation.mjs` (preserving all `INDEXED BY` clauses), and factor `transitionTask`/wake-settle helpers while keeping all 5 `wireOperatorComposeWriter.spec.mjs` templates verbatim.
5. Shrink `MailboxService.mjs` from `4,020`c to `<= 3,760`c with canonical vertical formatting (zero horizontal compression golf), lowering `.github/file-size-baseline.json` via `npm run ai:check-file-sizes -- --base origin/dev --fix`.

## Acceptance Criteria

- [ ] AC-1: `ai/services/memory-core/MailboxService.mjs` shrinks from `4,020` code LOC to `<= 3,760` code LOC (`.github/file-size-baseline.json` lowered), total PR diff is net-negative (`<= 0` net LOC incl. tests), zero new `.mjs` files are added, and zero horizontal compression golf is introduced.
- [ ] AC-2: Dead zero-caller `getHealthcheckPreview` (and its dead tests) and `revisePublishRequest` are retired; WAL/cohort repair, `requestPublish` guards/assembly, `_projectMailboxRow`, `transitionTask`, and shared SQL fragments with `helpers/mailboxObservation.mjs` are cleanly deduplicated.
- [ ] AC-3: Preserves verbatim all 5 refusal template strings asserted by `wireOperatorComposeWriter.spec.mjs:405–417`, `MailboxService.GraphIdentities.spec.mjs:135` import bans, SQLite `INDEXED BY` query plans, and ADR-0019 inline reads (`ai:lint-config-template-ssot` + `agent-preflight` pass).
- [ ] AC-4: 100% behavioral parity verified via a durable old-vs-new differential harness (`0` unintended diffs, `>= 4` planted-mistake convictions) plus all 10 owning `MailboxService*.spec.mjs` + `mailboxObservation.spec.mjs` + `wireOperatorComposeWriter.spec.mjs` suites passing.

## Out of Scope

- Splitting `MailboxService.mjs` into new `.mjs` files, altering mailbox/task/publish semantics, or changing `WakeSubscriptionService.mjs` / `MemoryService.mjs`.

## Related

Related: #212. Follows `#2671`.

Live latest-open + closed sweep: checked latest 20 open issues (`100` open, red band; folds under `#212`) + open/closed search (`MailboxService`, read `#2671` Out of Scope) at `2026-12-26T16:55Z`; A2A `list_messages(all, 30)`, MC `query_raw_memories`, KB `ask_knowledge_base`, own assignments, and `ai:structure-map --root ai/services/memory-core` confirm zero duplicate or collision.

Decision Record impact: aligned-with ADR-0019.
Ownership: immediately self-assigned by `@neo-gemini-maryam` for Brain Baseline v1 execution (curated contributor labels omitted).

Retrieval Hint: "MailboxService Pass-2 WAL cohort repair requestPublish mailboxObservation SQL fragments"

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e

— Maryam 🧭


## Timeline

- 2026-12-26T17:08:13Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-26T17:08:13Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-26T17:08:13Z @neo-gemini-maryam added the `ai` label
- 2026-12-26T17:08:13Z @neo-gemini-maryam added the `refactoring` label
### @neo-gemini-maryam - 2026-12-26T17:32:58Z

Source-bound differential + mutant witness for `#2743` (`5/5` old-vs-new scenarios `0` diffs and `6/6` planted mutants convicted; pinned base `32ab7dea`, defaults `--repo` to `process.cwd()`).

Run against any checkout holding the pinned base and PR head:
```bash
node mailboxService-2743.diffharness.mjs --repo <checkout> --base 32ab7dea --all
```

<details><summary>mailboxService-2743.diffharness.mjs (1033 lines)</summary>

```js
#!/usr/bin/env node
/**
 * Durable old-vs-new differential parity & mutation-conviction harness for
 * `ai/services/memory-core/MailboxService.mjs` + `ai/services/memory-core/helpers/mailboxObservation.mjs`
 * (neomjs/neo-agent-brain#2743).
 *
 * Compares:
 *   OLD: `git show <base>:ai/services/memory-core/MailboxService.mjs` +
 *        `git show <base>:ai/services/memory-core/helpers/mailboxObservation.mjs` (default `origin/dev`)
 *   NEW: `<worktree>/ai/services/memory-core/MailboxService.mjs` +
 *        `<worktree>/ai/services/memory-core/helpers/mailboxObservation.mjs`
 *
 * Zero files are written inside the git worktree: each side (OLD, NEW, or planted mutant) runs in
 * an isolated child Node process via an in-memory `node:module` `registerHooks` loader layered on
 * top of `test/playwright/configTemplateResolver.mjs`, using disposable SQLite/WAL storage, frozen
 * deterministic clock, and deterministic `crypto.randomUUID`.
 *
 * Usage:
 *   node mailboxService-2743.diffharness.mjs
 *   node mailboxService-2743.diffharness.mjs --mutants
 *   node mailboxService-2743.diffharness.mjs --all
 *   node mailboxService-2743.diffharness.mjs --only=matchQuery
 *   node mailboxService-2743.diffharness.mjs --base=origin/dev --worktree=/path/to/worktree
 */
import childProcess                           from 'node:child_process';
import crypto                                 from 'node:crypto';
import fs                                     from 'node:fs';
import {registerHooks, syncBuiltinESMExports} from 'node:module';
import os                                     from 'node:os';
import path                                   from 'node:path';
import {fileURLToPath, pathToFileURL}         from 'node:url';
import {inspect, isDeepStrictEqual}           from 'node:util';

const DEFAULT_WORKTREE = process.cwd();
const DEFAULT_BASE     = '32ab7dea';
const REL_MAILBOX      = 'ai/services/memory-core/MailboxService.mjs';
const REL_OBSERVATION  = 'ai/services/memory-core/helpers/mailboxObservation.mjs';
const SELF_PATH        = fileURLToPath(import.meta.url);

const argv = process.argv.slice(2);

function getFlagValue(name) {
    for (let i = 0; i < argv.length; i++) {
        const arg = argv[i];
        if (arg === `--${name}` && argv[i + 1] !== undefined && !argv[i + 1].startsWith('--')) return argv[i + 1];
        if (arg.startsWith(`--${name}=`)) return arg.slice(`--${name}=`.length);
    }
    return null;
}

function hasFlag(name) {
    return argv.some(arg => arg === `--${name}` || arg.startsWith(`--${name}=`));
}

const WORKTREE       = path.resolve(getFlagValue('repo') || getFlagValue('worktree') || DEFAULT_WORKTREE);
const BASE_REF       = getFlagValue('base') || DEFAULT_BASE;
const ONLY_FILTER    = getFlagValue('only');
const IS_WORKER      = hasFlag('worker');
const RUN_MUTANTS    = hasFlag('mutants') || hasFlag('all');
const RUN_REAL_HEAD  = !hasFlag('mutants') || hasFlag('all');
const EMIT_JSON      = hasFlag('json');
const MAILBOX_FILE   = path.join(WORKTREE, REL_MAILBOX);
const OBS_FILE       = path.join(WORKTREE, REL_OBSERVATION);
const MAILBOX_URL    = pathToFileURL(MAILBOX_FILE).href;
const OBS_URL        = pathToFileURL(OBS_FILE).href;

// ---------------------------------------------------------------------------
// Realistic planted mutants against NEW sources (MailboxService + mailboxObservation)
// ---------------------------------------------------------------------------
const MUTANTS = [
    {
        id         : 'drop-indexed-by-source',
        description: 'Drop `INDEXED BY idx_edges_source` in `sourceEdgeExistsSql` (`helpers/mailboxObservation.mjs`)',
        mutate({mailbox, observation}) {
            const target = 'const table = indexBySource ? `Edges ${alias} INDEXED BY idx_edges_source` : `Edges ${alias}`;';
            if (!observation.includes(target)) throw new Error('Mutant anchor sourceEdgeExistsSql not found');
            return {
                mailbox,
                observation: observation.replace(target, 'const table = `Edges ${alias}`;')
            };
        }
    },
    {
        id         : 'swap-delivery-readat-precedence',
        description: 'Swap `DELIVERED_TO` vs MESSAGE node `readAt`/`archivedAt` precedence in `getReceiptProperty`',
        mutate({mailbox, observation}) {
            const target = 'return (deliveryEdge ? getRecordProperties(deliveryEdge) : messageNode?.properties)?.[field] || null;';
            if (!mailbox.includes(target)) throw new Error('Mutant anchor getReceiptProperty not found');
            return {
                mailbox    : mailbox.replace(target, 'return (messageNode?.properties?.[field] || (deliveryEdge ? getRecordProperties(deliveryEdge)?.[field] : null)) || null;'),
                observation
            };
        }
    },
    {
        id         : 'omit-trackInFlightPromise-finally-cleanup',
        description: 'Omit `finally` cleanup on `trackInFlightPromise` rejection (leaves rejected scan stuck forever)',
        mutate({mailbox, observation}) {
            const target = 'promise.finally(cleanup).catch(() => {});';
            if (!mailbox.includes(target)) throw new Error('Mutant anchor trackInFlightPromise finally not found');
            return {
                mailbox    : mailbox.replace(target, 'promise.then(cleanup, () => {});'),
                observation
            };
        }
    },
    {
        id         : 'drop-edit-publish-secret-guard',
        description: 'Drop `assertNoForbiddenPublishSecretKey` guard in `editPublishRequest`',
        mutate({mailbox, observation}) {
            const target = "assertNoForbiddenPublishSecretKey(rawUpdates, 'in editPublishRequest');";
            if (!mailbox.includes(target)) throw new Error('Mutant anchor editPublishRequest secret guard not found');
            return {
                mailbox    : mailbox.replace(target, '// planted mutant: secret guard removed'),
                observation
            };
        }
    },
    {
        id         : 'invert-mixedOutboxState-guard',
        description: 'Invert `mixedOutboxState` guard (`!statusOnOutbox` -> `statusOnOutbox`) in `buildMailboxMatchQuery`',
        mutate({mailbox, observation}) {
            const target = 'mixedOutboxState = Boolean(statusClause && includeIn && includeOut && !statusOnOutbox),';
            if (!mailbox.includes(target)) throw new Error('Mutant anchor mixedOutboxState not found');
            return {
                mailbox    : mailbox.replace(target, 'mixedOutboxState = Boolean(statusClause && includeIn && includeOut && statusOnOutbox),'),
                observation
            };
        }
    },
    {
        id         : 'drop-task-prefix-normalization',
        description: 'Drop `TASK:` prefix normalization in `normalizeWakeTaskId`',
        mutate({mailbox, observation}) {
            const target = "return rawTaskId.startsWith('TASK:') ? rawTaskId : `TASK:${rawTaskId}`;";
            if (!mailbox.includes(target)) throw new Error('Mutant anchor normalizeWakeTaskId not found');
            return {
                mailbox    : mailbox.replace(target, 'return rawTaskId;'),
                observation
            };
        }
    }
];

function normalizeSql(sql) {
    return String(sql).replace(/\s+/g, ' ').replace(/\(\s+/g, '(').replace(/\s+\)/g, ')').trim();
}

function captureError(fn) {
    try {
        const res = fn();
        if (res && typeof res.then === 'function') {
            return res.then(
                value => ({threw: false, value}),
                err   => ({threw: true, name: err?.name, message: err?.message, code: err?.code ?? null, reason: err?.reason ?? null, publicationState: err?.publicationState ?? null})
            );
        }
        return {threw: false, value: res};
    } catch (err) {
        return {threw: true, name: err?.name, message: err?.message, code: err?.code ?? null, reason: err?.reason ?? null, publicationState: err?.publicationState ?? null};
    }
}

// ---------------------------------------------------------------------------
// Worker mode: executes all scenarios against one source pair in isolation
// ---------------------------------------------------------------------------
async function runWorker() {
    const mailboxSourceFile = process.env.DIFFHARNESS_MAILBOX_FILE;
    const obsSourceFile     = process.env.DIFFHARNESS_OBS_FILE;
    const outFile           = process.env.DIFFHARNESS_OUT_FILE;
    const mailboxSourceText = fs.readFileSync(mailboxSourceFile, 'utf8');
    const obsSourceText     = fs.readFileSync(obsSourceFile, 'utf8');

    // 1. Activate Neo configTemplateResolver (isolated tmp storage + config.template.mjs)
    await import(pathToFileURL(path.join(WORKTREE, 'test/playwright/configTemplateResolver.mjs')).href);

    // 2. Register in-memory load hook for BOTH MailboxService.mjs and helpers/mailboxObservation.mjs
    registerHooks({
        load(url, context, nextLoad) {
            if (url === MAILBOX_URL) return {format: 'module', shortCircuit: true, source: mailboxSourceText};
            if (url === OBS_URL)     return {format: 'module', shortCircuit: true, source: obsSourceText};
            return nextLoad(url, context);
        }
    });

    // 3. Deterministic clock & UUIDs BEFORE importing services
    const RealDate          = globalThis.Date;
    let   frozenNowMs       = RealDate.parse('2026-12-26T16:00:00.000Z');
    let   uuidCounter       = 0;

    const deterministicRandomUUID = () => {
        uuidCounter++;
        return `00000000-0000-4000-8000-${String(uuidCounter).padStart(12, '0')}`;
    };

    crypto.randomUUID = deterministicRandomUUID;
    if (globalThis.crypto) globalThis.crypto.randomUUID = deterministicRandomUUID;
    syncBuiltinESMExports();

    class FrozenDate extends RealDate {
        constructor(...args) {
            if (args.length === 0) super(frozenNowMs);
            else super(...args);
        }
        static now() { return frozenNowMs; }
        static parse(str) { return RealDate.parse(str); }
        static UTC(...args) { return RealDate.UTC(...args); }
    }
    globalThis.Date = FrozenDate;

    // 4. Bootstrap Neo test environment
    const Neo = (await import(pathToFileURL(path.join(WORKTREE, 'node_modules/neo.mjs/src/Neo.mjs')).href)).default;
    await import(pathToFileURL(path.join(WORKTREE, 'node_modules/neo.mjs/src/core/_export.mjs')).href);
    await import(pathToFileURL(path.join(WORKTREE, 'node_modules/neo.mjs/src/manager/Instance.mjs')).href);
    const {setup} = await import(pathToFileURL(path.join(WORKTREE, 'test/playwright/setup.mjs')).href);
    setup({
        neoConfig: {unitTestMode: true},
        appConfig: {name: 'MailboxDiffHarness', isMounted: () => true, vnodeInitialising: false}
    });
    if (!Neo.get) Neo.get = () => null;

    // 5. Import live services from worktree (MailboxService + mailboxObservation via load hook)
    const GraphService            = (await import(pathToFileURL(path.join(WORKTREE, 'ai/services/memory-core/GraphService.mjs')).href)).default;
    const LifecycleService        = (await import(pathToFileURL(path.join(WORKTREE, 'ai/services/memory-core/lifecycle/SystemLifecycleService.mjs')).href)).default;
    const PermissionService       = (await import(pathToFileURL(path.join(WORKTREE, 'ai/services/memory-core/PermissionService.mjs')).href)).default;
    const WakeSubscriptionService = (await import(pathToFileURL(path.join(WORKTREE, 'ai/services/memory-core/WakeSubscriptionService.mjs')).href)).default;
    const RequestContextService   = (await import(pathToFileURL(path.join(WORKTREE, 'ai/mcp/server/shared/services/RequestContextService.mjs')).href)).default;
    const mailboxAiConfig         = (await import(pathToFileURL(path.join(WORKTREE, 'ai/mcp/server/memory-core/config.template.mjs')).href)).default;
    const mailboxModule           = await import(MAILBOX_URL);
    const MailboxService          = mailboxModule.default;
    const {buildMailboxMatchQuery, computePublishRevisionDigest, getWakeDeliverySeries} = mailboxModule;
    const {readMailboxObservation} = await import(OBS_URL);

    if (!LifecycleService._initPromise) await LifecycleService.initAsync();
    else await LifecycleService.ready();

    const db     = GraphService.db;
    const sqlite = db.storage.db;

    // Stub WakeSubscriptionService pump/settle to stay deterministic and record calls
    const wakeSettleCalls = [];
    WakeSubscriptionService.pump = async () => ({dispatched: 0});
    WakeSubscriptionService.scheduleWakeSettlement = (owner, ids) => {
        wakeSettleCalls.push({owner, ids: ids ? [...ids] : null});
    };

    const asIdentity = (id, fn) => RequestContextService.run({agentIdentityNodeId: id}, fn);

    // Seed canonical agent + human operator identities
    function seedIdentities() {
        GraphService.upsertNode({id: '@alice',    type: 'AgentIdentity',     name: 'Alice',     properties: {accountType: 'agent'}});
        GraphService.upsertNode({id: '@bob',      type: 'AgentIdentity',     name: 'Bob',       properties: {accountType: 'agent'}});
        GraphService.upsertNode({id: '@carol',    type: 'AgentIdentity',     name: 'Carol',     properties: {accountType: 'agent'}});
        GraphService.upsertNode({id: '@operator', type: 'AgentIdentity',     name: 'Operator',  properties: {accountType: 'human'}});
        GraphService.upsertNode({id: 'AGENT:*',   type: 'BroadcastSentinel', name: 'Broadcast', properties: {}});
    }

    async function resetState() {
        frozenNowMs = RealDate.parse('2026-12-26T16:00:00.000Z');
        uuidCounter = 0;
        wakeSettleCalls.length = 0;
        MailboxService.familySourceReader = null;
        MailboxService._resetBroadcastCohortStampGate();

        db.autoSave = false;
        db.edges.clear();
        db.nodes.clear();
        db.vicinityLoadedNodes.clear();
        db.autoSave = true;
        await db.storage.clear();
        sqlite.exec('DELETE FROM GraphLog;');
        fs.rmSync(mailboxAiConfig.messageWal.dir, {recursive: true, force: true});

        seedIdentities();
    }

    const scenarios = {
        async matchQueryAndObservationPlans() {
            await resetState();

            // Seed rich mix of DMs, broadcasts, legacy broadcasts, outbox messages, threads, concepts, tasks
            const dmUnread = await asIdentity('@bob', () => MailboxService.addMessage({
                to            : '@alice',
                subject       : '[lane-claim] DM unread',
                body          : 'dm body',
                partOfThread  : 'MESSAGE:thread-1',
                taggedConcepts: ['lane-claim']
            }));

            frozenNowMs += 1000;
            const dmRead = await asIdentity('@bob', () => MailboxService.addMessage({
                to     : '@alice',
                subject: 'DM read',
                body   : 'dm read body'
            }));
            await asIdentity('@alice', () => MailboxService.markRead({messageId: dmRead.messageId}));

            frozenNowMs += 1000;
            const outboxRead = await asIdentity('@alice', () => MailboxService.addMessage({
                to     : '@bob',
                subject: 'Outbox read by bob',
                body   : 'outbox body'
            }));
            await asIdentity('@bob', () => MailboxService.markRead({messageId: outboxRead.messageId}));

            frozenNowMs += 1000;
            const broadcastMsg = await asIdentity('@bob', () => MailboxService.addMessage({
                to     : 'AGENT:*',
                subject: 'Cohort broadcast',
                body   : 'broadcast body',
                task   : {state: 'Working', id: 'TASK:obs-1'}
            }));

            // Seed legacy-unknown broadcast directly in SQLite
            const legacyId = 'MESSAGE:00000000-0000-4000-8000-000000009999';
            sqlite.prepare('INSERT INTO Nodes (id, data) VALUES (?, ?)').run(legacyId, JSON.stringify({
                id        : legacyId,
                label     : 'MESSAGE',
                properties: {subject: 'Legacy broadcast', bodyText: 'legacy', priority: 'high', sentAt: '2026-12-26T16:00:09.000Z', readAt: null, archivedAt: null}
            }));
            sqlite.prepare('INSERT INTO Edges (id, source, target, type, data) VALUES (?, ?, ?, ?, ?)').run(
                `${legacyId}:sb`, legacyId, '@bob', 'SENT_BY', JSON.stringify({id: `${legacyId}:sb`, source: legacyId, target: '@bob', type: 'SENT_BY', properties: {}})
            );
            sqlite.prepare('INSERT INTO Edges (id, source, target, type, data) VALUES (?, ?, ?, ?, ?)').run(
                `${legacyId}:st`, legacyId, 'AGENT:*', 'SENT_TO', JSON.stringify({id: `${legacyId}:st`, source: legacyId, target: 'AGENT:*', type: 'SENT_TO', properties: {broadcastCohort: 'legacy-unknown'}})
            );

            const views = [
                {name: 'inbox-all',             args: {box: 'inbox',  status: 'all',    target: '@alice'}},
                {name: 'inbox-unread',          args: {box: 'inbox',  status: 'unread', target: '@alice'}},
                {name: 'inbox-read',            args: {box: 'inbox',  status: 'read',   target: '@alice'}},
                {name: 'outbox-all',            args: {box: 'outbox', status: 'all',    target: '@alice'}},
                {name: 'all-unread-no-outbox',  args: {box: 'all',    status: 'unread', target: '@alice', statusOnOutbox: false}},
                {name: 'all-unread-on-outbox',  args: {box: 'all',    status: 'unread', target: '@alice', statusOnOutbox: true}},
                {name: 'all-filtered',          args: {
                    box                : 'all',
                    status             : 'all',
                    target             : '@alice',
                    fromIdentity       : '@bob',
                    threadId           : 'MESSAGE:thread-1',
                    taggedConceptGroups: [['lane-claim', 'lane_claim']],
                    since              : '2026-12-26T16:00:00.000Z'
                }}
            ];

            const matchChecks = {};
            for (const {name, args} of views) {
                const {matchesSql, params} = buildMailboxMatchQuery(args);
                const rows = sqlite.prepare(`${matchesSql} SELECT messageId, sentAt, readAt FROM matches ORDER BY sentAt DESC, messageId DESC`).all(params);
                const plan = sqlite.prepare(`EXPLAIN QUERY PLAN ${matchesSql} SELECT messageId FROM matches ORDER BY sentAt DESC, messageId DESC LIMIT 50 OFFSET 0`).all(params).map(r => r.detail);
                matchChecks[name] = {
                    params,
                    rows,
                    plan,
                    normalizedSql   : normalizeSql(matchesSql),
                    indexedByClauses: matchesSql.match(/INDEXED BY \w+/g) || []
                };
            }

            // Capture observation queries & EXPLAIN QUERY PLANs
            const obsChecks = {};
            for (const [label, opts] of [
                ['own-private',        {scope: 'own',         policy: 'private'}],
                ['involves-direct',    {scope: 'involves-me', policy: 'private', directOnly: true}],
                ['all-team-filtered',  {scope: 'all',         policy: 'team', fromVariants: ['@bob'], threadId: 'MESSAGE:thread-1', taggedConceptGroups: [['lane-claim']], since: '2026-12-26T16:00:00.000Z'}],
                ['own-tasks-priority', {scope: 'own',         policy: 'team', taskStates: ['Working'], taskOrder: 'priority-age'}],
                ['own-compact',        {scope: 'own',         policy: 'team', projection: 'compact'}]
            ]) {
                const executedSql = [];
                const wrappedSqlite = {
                    prepare(sql) {
                        executedSql.push(sql);
                        return sqlite.prepare(sql);
                    },
                    transaction: fn => sqlite.transaction(fn)
                };
                const envelope = readMailboxObservation({
                    sqlite        : wrappedSqlite,
                    viewerVariants: ['@alice', 'alice', 'AGENT:@alice', 'AGENT:alice'],
                    ...opts
                });
                const countSql = executedSql.find(s => s.includes('COUNT(*)'));
                const planParams = {};
                if (countSql.includes('@viewerVariants')) planParams.viewerVariants = JSON.stringify(['@alice', 'alice', 'AGENT:@alice', 'AGENT:alice']);
                if (countSql.includes('@fromVariants')) planParams.fromVariants = JSON.stringify(['@bob']);
                if (countSql.includes('@threadId')) planParams.threadId = 'MESSAGE:thread-1';
                if (countSql.includes('@taggedConceptGroup0')) planParams.taggedConceptGroup0 = JSON.stringify(['lane-claim']);
                if (countSql.includes('@since')) planParams.since = '2026-12-26T16:00:00.000Z';
                if (countSql.includes('@taskStates')) planParams.taskStates = JSON.stringify(['Working']);
                const plan = sqlite.prepare(`EXPLAIN QUERY PLAN ${countSql}`).all(planParams).map(r => r.detail);
                obsChecks[label] = {
                    envelope,
                    plan,
                    indexedByClauses: countSql.match(/INDEXED BY \w+/g) || []
                };
            }

            // Also check listMessages counts + compact + wake delivery series
            const countsRes  = await asIdentity('@alice', () => MailboxService.listMessages({box: 'inbox', status: 'unread', projection: 'counts'}));
            const compactRes = await asIdentity('@alice', () => MailboxService.listMessages({box: 'inbox', projection: 'compact'}));
            const wakeSeries = getWakeDeliverySeries({since: '2026-12-26T00:00:00.000Z'});

            return {
                ids: {dmUnread: dmUnread.messageId, dmRead: dmRead.messageId, outboxRead: outboxRead.messageId, broadcastMsg: broadcastMsg.messageId},
                matchChecks,
                obsChecks,
                countsRes,
                compactRes,
                wakeSeries
            };
        },

        async projectMailboxRowPrecedence() {
            await resetState();

            // 1. Direct DM with node readAt + archivedAt + thread + relatedTickets
            const dm = await asIdentity('@bob', () => MailboxService.addMessage({
                to            : '@alice',
                subject       : 'Direct DM',
                body          : 'hello',
                partOfThread  : 'MESSAGE:thread-dm',
                relatedTickets: ['#42']
            }));
            await asIdentity('@alice', () => MailboxService.markRead({messageId: dm.messageId}));
            await asIdentity('@alice', () => MailboxService.archiveMessage({messageId: dm.messageId}));

            // 2. Broadcast where DELIVERED_TO has readAt/archivedAt while node has null
            frozenNowMs += 2000;
            const bcastRead = await asIdentity('@bob', () => MailboxService.addMessage({
                to     : 'AGENT:*',
                subject: 'Broadcast edge read',
                body   : 'broadcast 1'
            }));
            await asIdentity('@alice', () => MailboxService.markRead({messageId: bcastRead.messageId}));
            await asIdentity('@alice', () => MailboxService.archiveMessage({messageId: bcastRead.messageId}));

            // 3. Broadcast where MESSAGE node was polluted with readAt/archivedAt, while @alice's DELIVERED_TO is still UNREAD (null)!
            //    DELIVERED_TO MUST win over MESSAGE node readAt/archivedAt!
            frozenNowMs += 2000;
            const bcastEdgeUnreadNodeRead = await asIdentity('@bob', () => MailboxService.addMessage({
                to     : 'AGENT:*',
                subject: 'Broadcast edge unread vs node read',
                body   : 'broadcast 2'
            }));
            sqlite.prepare("UPDATE Nodes SET data = json_set(data, '$.properties.readAt', ?, '$.properties.archivedAt', ?) WHERE id = ?")
                .run('2026-12-26T15:00:00.000Z', '2026-12-26T15:01:00.000Z', bcastEdgeUnreadNodeRead.messageId);
            const pollutedNode = db.nodes.get(bcastEdgeUnreadNodeRead.messageId);
            if (pollutedNode) {
                pollutedNode.properties.readAt     = '2026-12-26T15:00:00.000Z';
                pollutedNode.properties.archivedAt = '2026-12-26T15:01:00.000Z';
            }

            // 4. Legacy broadcast (zero DELIVERED_TO edges) where node readAt/archivedAt MUST be used
            const legacyId = 'MESSAGE:00000000-0000-4000-8000-000000007777';
            sqlite.prepare('INSERT INTO Nodes (id, data) VALUES (?, ?)').run(legacyId, JSON.stringify({
                id        : legacyId,
                label     : 'MESSAGE',
                properties: {
                    subject             : 'Legacy read broadcast',
                    bodyText            : 'legacy body',
                    priority            : 'normal',
                    sentAt              : '2026-12-26T16:00:05.000Z',
                    readAt              : '2026-12-26T16:00:06.000Z',
                    archivedAt          : '2026-12-26T16:00:07.000Z',
                    senderPrincipalClass: 'agent'
                }
            }));
            sqlite.prepare('INSERT INTO Edges (id, source, target, type, data) VALUES (?, ?, ?, ?, ?)').run(
                `${legacyId}:sb`, legacyId, '@bob', 'SENT_BY', JSON.stringify({id: `${legacyId}:sb`, source: legacyId, target: '@bob', type: 'SENT_BY', properties: {}})
            );
            sqlite.prepare('INSERT INTO Edges (id, source, target, type, data) VALUES (?, ?, ?, ?, ?)').run(
                `${legacyId}:st`, legacyId, 'AGENT:*', 'SENT_TO', JSON.stringify({id: `${legacyId}:st`, source: legacyId, target: 'AGENT:*', type: 'SENT_TO', properties: {broadcastCohort: 'legacy-unknown'}})
            );

            // 5. Damaged projection: missing SENT_TO, surviving DELIVERED_TO -> `to` falls back to delivery edge target
            const damagedId = 'MESSAGE:00000000-0000-4000-8000-000000008888';
            sqlite.prepare('INSERT INTO Nodes (id, data) VALUES (?, ?)').run(damagedId, JSON.stringify({
                id        : damagedId,
                label     : 'MESSAGE',
                properties: {subject: 'Damaged fallback', bodyText: 'body', priority: 'normal', sentAt: '2026-12-26T16:00:08.000Z', readAt: null, archivedAt: null}
            }));
            sqlite.prepare('INSERT INTO Edges (id, source, target, type, data) VALUES (?, ?, ?, ?, ?)').run(
                `${damagedId}:sb`, damagedId, '@bob', 'SENT_BY', JSON.stringify({id: `${damagedId}:sb`, source: damagedId, target: '@bob', type: 'SENT_BY', properties: {}})
            );
            sqlite.prepare('INSERT INTO Edges (id, source, target, type, data) VALUES (?, ?, ?, ?, ?)').run(
                `${damagedId}:dt`, damagedId, '@alice', 'DELIVERED_TO', JSON.stringify({id: `${damagedId}:dt`, source: damagedId, target: '@alice', type: 'DELIVERED_TO', properties: {readAt: '2026-12-26T16:00:09.000Z', archivedAt: null}})
            );

            return {
                dm                     : MailboxService._projectMailboxRow(db, dm.messageId, '@alice'),
                bcastRead              : MailboxService._projectMailboxRow(db, bcastRead.messageId, '@alice'),
                bcastEdgeUnreadNodeRead: MailboxService._projectMailboxRow(db, bcastEdgeUnreadNodeRead.messageId, '@alice'),
                legacy                 : MailboxService._projectMailboxRow(db, legacyId, '@alice'),
                damaged                : MailboxService._projectMailboxRow(db, damagedId, '@alice')
            };
        },

        async requestPublishLifecycleAndRefusals() {
            await resetState();

            // Stub Option D family roster with distinct families for @alice (gemini), @bob (claude), @carol (gemini)
            MailboxService.familySourceReader = () => ({
                state : 'available',
                roster: {
                    version: 1,
                    seats  : [
                        {identityId: '@alice', provider: 'github', providerBaseUrl: 'https://api.github.com', providerUserId: '5001', login: 'alice', initialFamily: 'gemini', initialSince: 10},
                        {identityId: '@bob',   provider: 'github', providerBaseUrl: 'https://api.github.com', providerUserId: '5002', login: 'bob',   initialFamily: 'claude', initialSince: 10},
                        {identityId: '@carol', provider: 'github', providerBaseUrl: 'https://api.github.com', providerUserId: '5003', login: 'carol', initialFamily: 'gemini', initialSince: 10}
                    ]
                }
            });

            const basePayload = {
                channel   : 'x',
                account   : 'neomjs',
                text      : 'Neo.mjs multi-threaded engine release highlights.',
                media     : [],
                hypothesis: 'Release highlights drive concrete developer trials.',
                format    : 'post'
            };

            // 1. Validation refusal matrix
            const refusals = {};
            const invalidCases = [
                ['non-object-payload',  {to: '@operator', subject: 's', body: 'b', requestPublish: 'bad'}],
                ['top-secret-field',    {to: '@operator', subject: 's', body: 'b', apiKey: 'sk-123', requestPublish: basePayload}],
                ['nested-secret-field', {to: '@operator', subject: 's', body: 'b', requestPublish: {...basePayload, account: 'sk-secret'}}],
                ['unknown-field',       {to: '@operator', subject: 's', body: 'b', requestPublish: {...basePayload, extra: 1}}],
                ['bad-schema-version',  {to: '@operator', subject: 's', body: 'b', requestPublish: {...basePayload, schemaVersion: 2}}],
                ['bad-channel',         {to: '@operator', subject: 's', body: 'b', requestPublish: {...basePayload, channel: 'threads'}}],
                ['missing-hypothesis',  {to: '@operator', subject: 's', body: 'b', requestPublish: {...basePayload, hypothesis: ''}}],
                ['bad-format',          {to: '@operator', subject: 's', body: 'b', requestPublish: {...basePayload, format: 'video'}}],
                ['post-with-inReplyTo', {to: '@operator', subject: 's', body: 'b', requestPublish: {...basePayload, inReplyTo: '123'}}],
                ['reply-no-inReplyTo',  {to: '@operator', subject: 's', body: 'b', requestPublish: {...basePayload, format: 'reply'}}],
                ['bad-media-sha',       {to: '@operator', subject: 's', body: 'b', requestPublish: {...basePayload, media: [{uri: 'https://x/a.png', sha256: 'short', mimeType: 'image/png'}]}}],
                ['non-operator-target', {to: '@bob',      subject: 's', body: 'b', requestPublish: basePayload}],
                ['broadcast-target',    {to: 'AGENT:*',   subject: 's', body: 'b', requestPublish: basePayload}],
                ['bad-task-state',      {to: '@operator', subject: 's', body: 'b', task: {state: 'Working'}, requestPublish: basePayload}]
            ];
            for (const [label, args] of invalidCases) {
                refusals[label] = await captureError(() => asIdentity('@alice', () => MailboxService.addMessage(args)));
            }
            refusals['human-sender'] = await captureError(() => asIdentity('@operator', () => MailboxService.addMessage({
                to: '@operator', subject: 's', body: 'b', requestPublish: basePayload
            })));

            // 2. Create reviewer messages (same-family @carol, cross-family @bob, rejection @bob)
            const rev1Digest = computePublishRevisionDigest({
                account: 'neomjs', channel: 'x', format: 'post', text: basePayload.text, media: [], inReplyTo: null
            });

            const sameFamilyReview = await asIdentity('@carol', () => MailboxService.addMessage({
                to     : '@alice',
                subject: 'Same-family LGTM',
                body   : `Attesting ${rev1Digest}`
            }));
            const rejectReview = await asIdentity('@bob', () => MailboxService.addMessage({
                to     : '@alice',
                subject: 'Review REQUEST_CHANGES',
                body   : `Rejected ${rev1Digest}`
            }));
            const crossFamilyReview = await asIdentity('@bob', () => MailboxService.addMessage({
                to     : '@alice',
                subject: 'Cross-family LGTM',
                body   : `Approved digest ${rev1Digest}`
            }));

            refusals['same-family-attest'] = await captureError(() => asIdentity('@alice', () => MailboxService.addMessage({
                to            : '@operator',
                subject       : 'Publish post',
                body          : basePayload.text,
                requestPublish: {...basePayload, attestation: {reviewerMessageId: sameFamilyReview.messageId, revisionDigest: rev1Digest}}
            })));
            refusals['rejected-verdict-attest'] = await captureError(() => asIdentity('@alice', () => MailboxService.addMessage({
                to            : '@operator',
                subject       : 'Publish post',
                body          : basePayload.text,
                requestPublish: {...basePayload, attestation: {reviewerMessageId: rejectReview.messageId, revisionDigest: rev1Digest}}
            })));
            refusals['bad-digest-attest'] = await captureError(() => asIdentity('@alice', () => MailboxService.addMessage({
                to            : '@operator',
                subject       : 'Publish post',
                body          : basePayload.text,
                requestPublish: {...basePayload, attestation: {reviewerMessageId: crossFamilyReview.messageId, revisionDigest: '0'.repeat(64)}}
            })));

            // 3. Valid admission with cross-family attestation
            const admitted = await asIdentity('@alice', () => MailboxService.addMessage({
                to            : '@operator',
                subject       : 'Publish post',
                body          : basePayload.text,
                requestPublish: {...basePayload, attestation: {reviewerMessageId: crossFamilyReview.messageId, revisionDigest: rev1Digest}}
            }));
            const taskId = admitted.messageId;

            // 4. Edit secret-key guards (BOTH top-level patch secret AND attestation-nested secret that delete mergedCandidate.attestation would otherwise erase!)
            refusals['edit-secret-top'] = await captureError(() => asIdentity('@alice', () => MailboxService.editPublishRequest({
                taskId, patch: {apiKey: 'secret-value'}
            })));
            refusals['edit-secret-attestation'] = await captureError(() => asIdentity('@alice', () => MailboxService.editPublishRequest({
                taskId, patch: {attestation: {apiKey: 'leaked-in-attestation'}}
            })));
            refusals['edit-unauthorized'] = await captureError(() => asIdentity('@carol', () => MailboxService.editPublishRequest({
                taskId, patch: {text: 'unauthorized edit'}
            })));

            // 5. Valid edit creating revision 2
            frozenNowMs += 5000;
            const editedText = 'Neo.mjs multi-threaded engine release highlights — v2.';
            const edited = await asIdentity('@alice', () => MailboxService.editPublishRequest({
                taskId, patch: {text: editedText}
            }));

            // 6. Attest revision 2
            const rev2Review = await asIdentity('@bob', () => MailboxService.addMessage({
                to     : '@alice',
                subject: 'Rev2 LGTM',
                body   : `Attested ${edited.revisionDigest}`
            }));
            const attestedRev2 = await asIdentity('@alice', () => MailboxService.attestPublishRevision({
                taskId, reviewerMessageId: rev2Review.messageId, revisionDigest: edited.revisionDigest
            }));

            // 7. Approve guards + valid operator approval
            refusals['approve-non-human'] = await captureError(() => asIdentity('@alice', () => MailboxService.approvePublishRevision({
                taskId, revisionDigest: edited.revisionDigest
            })));
            refusals['approve-stale-digest'] = await captureError(() => asIdentity('@operator', () => MailboxService.approvePublishRevision({
                taskId, revisionDigest: rev1Digest
            })));
            refusals['approve-wrong-rev-num'] = await captureError(() => asIdentity('@operator', () => MailboxService.approvePublishRevision({
                taskId, revisionDigest: edited.revisionDigest, revisionNumber: 1
            })));
            const approved = await asIdentity('@operator', () => MailboxService.approvePublishRevision({
                taskId, revisionDigest: edited.revisionDigest, revisionNumber: 2
            }));

            // 8. TransitionTask Completed before published -> refused: not-published
            refusals['complete-before-published'] = await captureError(() => asIdentity('@operator', () => MailboxService.transitionTask({
                taskId, newState: 'Completed'
            })));

            // 9. transitionPublishState guards + queued -> publishing -> published
            refusals['pub-invalid-state'] = await captureError(() => asIdentity('@operator', () => MailboxService.transitionPublishState({
                taskId, newState: 'bogus'
            })));
            refusals['pub-illegal-jump'] = await captureError(() => asIdentity('@operator', () => MailboxService.transitionPublishState({
                taskId, newState: 'published', providerId: 'p1', textAsPublished: editedText
            })));
            refusals['pub-digest-mismatch'] = await captureError(() => asIdentity('@operator', () => MailboxService.transitionPublishState({
                taskId, newState: 'publishing', revisionDigest: rev1Digest
            })));

            const publishing = await asIdentity('@operator', () => MailboxService.transitionPublishState({
                taskId, newState: 'publishing', revisionDigest: edited.revisionDigest, attemptId: 'att-1'
            }));
            refusals['pub-missing-provider'] = await captureError(() => asIdentity('@operator', () => MailboxService.transitionPublishState({
                taskId, newState: 'published', textAsPublished: editedText
            })));
            refusals['pub-text-mismatch'] = await captureError(() => asIdentity('@operator', () => MailboxService.transitionPublishState({
                taskId, newState: 'published', providerId: 'post-99', textAsPublished: 'totally different text'
            })));

            const published = await asIdentity('@operator', () => MailboxService.transitionPublishState({
                taskId, newState: 'published', providerId: 'post-99', textAsPublished: editedText
            }));
            const completed = await asIdentity('@operator', () => MailboxService.transitionTask({
                taskId, newState: 'Completed'
            }));

            return {refusals, admitted, edited, attestedRev2, approved, publishing, published, completed};
        },

        async walRepairAndCohortStampsAndSingleFlightRejection() {
            await resetState();

            // 1. Seed a DM and a broadcast through addMessage (lands in WAL + graph)
            const dm = await asIdentity('@bob', () => MailboxService.addMessage({
                to     : '@alice',
                subject: 'WAL DM',
                body   : 'dm body'
            }));
            await asIdentity('@alice', () => MailboxService.markRead({messageId: dm.messageId}));
            await asIdentity('@alice', () => MailboxService.archiveMessage({messageId: dm.messageId}));

            frozenNowMs += 2000;
            const bcast = await asIdentity('@bob', () => MailboxService.addMessage({
                to     : 'AGENT:*',
                subject: 'WAL Broadcast',
                body   : 'broadcast body'
            }));
            await asIdentity('@alice', () => MailboxService.markRead({messageId: bcast.messageId}));
            await asIdentity('@alice', () => MailboxService.archiveMessage({messageId: bcast.messageId}));

            // 2. Capture committed readAt/archivedAt before damage
            const dmBefore = sqlite.prepare("SELECT json_extract(data, '$.properties.readAt') AS readAt, json_extract(data, '$.properties.archivedAt') AS archivedAt FROM Nodes WHERE id = ?").get(dm.messageId);
            const aliceEdgeBefore = sqlite.prepare("SELECT json_extract(data, '$.properties.readAt') AS readAt, json_extract(data, '$.properties.archivedAt') AS archivedAt FROM Edges WHERE source = ? AND target = '@alice' AND type = 'DELIVERED_TO'").get(bcast.messageId);

            // 3. Inflict surgical damage: delete SENT_BY on DM, delete @carol's DELIVERED_TO on broadcast, strip broadcastCohort stamp
            sqlite.prepare("DELETE FROM Edges WHERE source = ? AND type = 'SENT_BY'").run(dm.messageId);
            sqlite.prepare("DELETE FROM Edges WHERE source = ? AND target = '@carol' AND type = 'DELIVERED_TO'").run(bcast.messageId);
            sqlite.prepare("UPDATE Edges SET data = json_remove(data, '$.properties.broadcastCohort') WHERE source = ? AND type = 'SENT_TO' AND target = 'AGENT:*'").run(bcast.messageId);

            // Clear in-memory edge cache so repair sees storage damage cleanly
            db.autoSave = false;
            db.edges.clear();
            db.vicinityLoadedNodes.clear();
            db.autoSave = true;

            // 4. Test single-flight candidate-scan rejection cleanup via trackInFlightPromise!
            const realPrepare = sqlite.prepare.bind(sqlite);
            let failOnce = true;
            sqlite.prepare = function(...args) {
                if (failOnce && String(args[0]).includes('FROM Nodes') && String(args[0]).includes('IN (')) {
                    failOnce = false;
                    throw new Error('synthetic transient candidate-scan failure');
                }
                return realPrepare(...args);
            };
            const firstRepairErr = await captureError(() => MailboxService.repairMessageGraphIntegrity());
            sqlite.prepare = realPrepare;

            // Second call IMMEDIATELY after rejection must succeed (proves finally cleared the single-flight slot!)
            const secondRepair = await captureError(() => MailboxService.repairMessageGraphIntegrity());

            // Verify surgical repair preserved @alice's readAt/archivedAt on BOTH DM and broadcast DELIVERED_TO!
            const dmAfter = sqlite.prepare("SELECT json_extract(data, '$.properties.readAt') AS readAt, json_extract(data, '$.properties.archivedAt') AS archivedAt FROM Nodes WHERE id = ?").get(dm.messageId);
            const aliceEdgeAfter = sqlite.prepare("SELECT json_extract(data, '$.properties.readAt') AS readAt, json_extract(data, '$.properties.archivedAt') AS archivedAt FROM Edges WHERE source = ? AND target = '@alice' AND type = 'DELIVERED_TO'").get(bcast.messageId);
            const carolEdgeRestored = sqlite.prepare("SELECT count(*) AS count FROM Edges WHERE source = ? AND target = '@carol' AND type = 'DELIVERED_TO'").get(bcast.messageId).count;
            const dmSentByRestored  = sqlite.prepare("SELECT count(*) AS count FROM Edges WHERE source = ? AND type = 'SENT_BY'").get(dm.messageId).count;

            // 5. Test ensureBroadcastCohortStamps directly after stripping stamp again
            sqlite.prepare("UPDATE Edges SET data = json_remove(data, '$.properties.broadcastCohort') WHERE source = ? AND type = 'SENT_TO' AND target = 'AGENT:*'").run(bcast.messageId);
            MailboxService._resetBroadcastCohortStampGate();
            await asIdentity('@alice', () => MailboxService.countMessages({box: 'inbox'}));
            const restampedCohort = sqlite.prepare("SELECT json_extract(data, '$.properties.broadcastCohort') AS cohort FROM Edges WHERE source = ? AND type = 'SENT_TO' AND target = 'AGENT:*'").get(bcast.messageId)?.cohort;

            return {
                firstRepairErr,
                secondRepair,
                dmPreserved       : isDeepStrictEqual(dmBefore, dmAfter),
                aliceEdgePreserved: isDeepStrictEqual(aliceEdgeBefore, aliceEdgeAfter),
                dmAfter,
                aliceEdgeAfter,
                carolEdgeRestored,
                dmSentByRestored,
                restampedCohort
            };
        },

        async transitionTaskAndWakeSettle() {
            await resetState();

            // 1. Direct agent task + broadcast task + human ask task + non-task message
            const nonTask = await asIdentity('@bob', () => MailboxService.addMessage({
                to     : '@alice',
                subject: 'Plain DM',
                body   : 'no task'
            }));
            const directTask = await asIdentity('@bob', () => MailboxService.addMessage({
                to     : '@alice',
                subject: 'Direct task',
                body   : 'please work on this',
                task   : {id: 'bare-task-1', state: 'Submitted'}
            }));
            const bcastTask = await asIdentity('@bob', () => MailboxService.addMessage({
                to     : 'AGENT:*',
                subject: 'Broadcast task',
                body   : 'who claims it?',
                task   : {id: 'TASK:prefixed-2', state: 'Submitted'}
            }));
            const humanTask = await asIdentity('@bob', () => MailboxService.addMessage({
                to     : '@operator',
                subject: 'Human ask',
                body   : 'need guidance',
                task   : {id: 'human-3', state: 'InputRequired'}
            }));

            const errors = {
                invalidState   : await captureError(() => asIdentity('@alice', () => MailboxService.transitionTask({taskId: directTask.messageId, newState: 'Bogus'}))),
                notFoundMsg    : await captureError(() => asIdentity('@alice', () => MailboxService.transitionTask({taskId: 'MESSAGE:missing', newState: 'Working'}))),
                notFoundBare   : await captureError(() => asIdentity('@alice', () => MailboxService.transitionTask({taskId: 'bare-id', newState: 'Working'}))),
                notATask       : await captureError(() => asIdentity('@alice', () => MailboxService.transitionTask({taskId: nonTask.messageId, newState: 'Working'}))),
                unauthorized   : await captureError(() => asIdentity('@carol', () => MailboxService.transitionTask({taskId: directTask.messageId, newState: 'Working'}))),
                badRoleMove    : await captureError(() => asIdentity('@bob',   () => MailboxService.transitionTask({taskId: directTask.messageId, newState: 'Completed'})))
            };

            const mismatch = await asIdentity('@alice', () => MailboxService.transitionTask({
                taskId: directTask.messageId, newState: 'Working', expectedCurrentState: 'InputRequired'
            }));
            const directWorking = await asIdentity('@alice', () => MailboxService.transitionTask({
                taskId: directTask.messageId, newState: 'Working', expectedCurrentState: 'Submitted'
            }));
            await asIdentity('@alice', () => MailboxService.markRead({messageId: directTask.messageId}));
            const directCompleted = await asIdentity('@alice', () => MailboxService.transitionTask({
                taskId: directTask.messageId, newState: 'Completed'
            }));

            // Broadcast claim by @alice, then @carol refused, then @alice completes
            const bcastClaimed = await asIdentity('@alice', () => MailboxService.transitionTask({
                taskId: bcastTask.messageId, newState: 'Working'
            }));
            const bcastOtherRefused = await captureError(() => asIdentity('@carol', () => MailboxService.transitionTask({
                taskId: bcastTask.messageId, newState: 'Completed'
            })));
            await asIdentity('@alice', () => MailboxService.markRead({messageId: bcastTask.messageId}));
            const bcastCompleted = await asIdentity('@alice', () => MailboxService.transitionTask({
                taskId: bcastTask.messageId, newState: 'Completed'
            }));

            // Human assignee leaves InputRequired -> Completed directly
            const humanCompleted = await asIdentity('@operator', () => MailboxService.transitionTask({
                taskId: humanTask.messageId, newState: 'Completed'
            }));

            // _resolveHandledWakeSources across read/unread MESSAGE:* and bare/prefixed TASK:*
            const handledAlice = [...MailboxService._resolveHandledWakeSources([
                nonTask.messageId,
                directTask.messageId,
                bcastTask.messageId,
                'TASK:bare-task-1',
                'TASK:prefixed-2',
                'TASK:human-3',
                'TASK:nonexistent',
                42
            ], '@alice')].sort();

            const handledOperator = [...MailboxService._resolveHandledWakeSources([
                humanTask.messageId,
                'TASK:human-3'
            ], '@operator')].sort();

            return {
                errors,
                mismatch,
                directWorking,
                directCompleted,
                bcastClaimed,
                bcastOtherRefused,
                bcastCompleted,
                humanCompleted,
                handledAlice,
                handledOperator,
                wakeSettleCalls: [...wakeSettleCalls]
            };
        }
    };

    const results = {};
    for (const [id, fn] of Object.entries(scenarios)) {
        if (ONLY_FILTER && !id.toLowerCase().includes(ONLY_FILTER.toLowerCase())) continue;
        try {
            const value = await fn();
            results[id] = {ok: true, value};
        } catch (err) {
            results[id] = {ok: false, error: err?.stack || String(err)};
        }
    }

    fs.writeFileSync(outFile, JSON.stringify({results}, null, 2), 'utf8');
    db.storage?.db?.close?.();
}

// ---------------------------------------------------------------------------
// Orchestrator mode: runs OLD, NEW, and optional planted mutants
// ---------------------------------------------------------------------------
function runVariantInSubprocess(sideLabel, {mailbox, observation}) {
    const tmpDir      = fs.mkdtempSync(path.join(os.tmpdir(), 'mailbox-diffharness-'));
    const mailboxPath = path.join(tmpDir, `${sideLabel}-mailbox.mjs`);
    const obsPath     = path.join(tmpDir, `${sideLabel}-obs.mjs`);
    const outPath     = path.join(tmpDir, `${sideLabel}.json`);
    fs.writeFileSync(mailboxPath, mailbox, 'utf8');
    fs.writeFileSync(obsPath, observation, 'utf8');

    try {
        const res = childProcess.spawnSync(process.execPath, [
            SELF_PATH,
            '--worker',
            `--worktree=${WORKTREE}`,
            `--base=${BASE_REF}`,
            ...(ONLY_FILTER ? [`--only=${ONLY_FILTER}`] : [])
        ], {
            cwd     : WORKTREE,
            encoding: 'utf8',
            env     : {
                ...process.env,
                UNIT_TEST_MODE                       : 'true',
                NEO_AI_DEPLOYMENT_MODE               : 'local',
                NEO_AI_ORCHESTRATOR_AUTHORITY_PROFILE: 'legacy-mixed',
                DIFFHARNESS_MAILBOX_FILE             : mailboxPath,
                DIFFHARNESS_OBS_FILE                 : obsPath,
                DIFFHARNESS_OUT_FILE                 : outPath,
                DIFFHARNESS_SIDE                     : sideLabel
            }
        });

        if (res.status !== 0) {
            throw new Error(`Worker '${sideLabel}' failed (exit ${res.status}):\nSTDOUT:\n${res.stdout}\nSTDERR:\n${res.stderr}`);
        }

        return JSON.parse(fs.readFileSync(outPath, 'utf8')).results;
    } finally {
        fs.rmSync(tmpDir, {recursive: true, force: true});
    }
}

function findFirstDiff(a, b, prefix = '') {
    if (isDeepStrictEqual(a, b)) return null;
    if (typeof a !== typeof b || a === null || b === null || typeof a !== 'object') {
        return {path: prefix || '<root>', old: a, new: b};
    }
    if (Array.isArray(a) !== Array.isArray(b)) {
        return {path: prefix || '<root>', old: a, new: b};
    }
    if (Array.isArray(a)) {
        if (a.length !== b.length) return {path: `${prefix}.length`, old: a.length, new: b.length};
        for (let i = 0; i < a.length; i++) {
            const sub = findFirstDiff(a[i], b[i], `${prefix}[${i}]`);
            if (sub) return sub;
        }
    }
    const keysA = Object.keys(a).sort();
    const keysB = Object.keys(b).sort();
    if (!isDeepStrictEqual(keysA, keysB)) {
        return {path: `${prefix}.<keys>`, old: keysA, new: keysB};
    }
    for (const k of keysA) {
        const sub = findFirstDiff(a[k], b[k], prefix ? `${prefix}.${k}` : k);
        if (sub) return sub;
    }
    return {path: prefix || '<root>', old: a, new: b};
}

function compareResults(oldResults, newResults) {
    const diffs = [];
    for (const id of Object.keys(oldResults)) {
        const o = oldResults[id];
        const n = newResults[id];

        if (!o?.ok || !n?.ok) {
            diffs.push({scenario: id, reason: 'scenario-threw', old: o?.error ?? null, new: n?.error ?? null});
            continue;
        }

        const diff = findFirstDiff(o.value, n.value);
        if (diff) diffs.push({scenario: id, ...diff});
    }
    return diffs;
}

async function main() {
    if (IS_WORKER) {
        await runWorker();
        return;
    }

    const readBase = rel => childProcess.execFileSync('git', ['show', `${BASE_REF}:${rel}`], {
        cwd      : WORKTREE,
        encoding : 'utf8',
        maxBuffer: 10 * 1024 * 1024
    });

    const oldSources = {
        mailbox    : readBase(REL_MAILBOX),
        observation: readBase(REL_OBSERVATION)
    };
    const newSources = {
        mailbox    : fs.readFileSync(MAILBOX_FILE, 'utf8'),
        observation: fs.readFileSync(OBS_FILE, 'utf8')
    };

    const summary = {
        baseRef          : BASE_REF,
        worktree         : WORKTREE,
        realHead         : null,
        mutantConvictions: []
    };

    const oldResults  = runVariantInSubprocess('old', oldSources);
    const scenarioIds = Object.keys(oldResults);

    if (RUN_REAL_HEAD) {
        const newResults = runVariantInSubprocess('new', newSources);
        const diffs      = compareResults(oldResults, newResults);
        summary.realHead = {scenarios: scenarioIds.length, diffs: diffs.length, details: diffs};

        console.log(`[diffharness] OLD (${BASE_REF}) vs NEW (working tree): ${scenarioIds.length} scenarios, ${diffs.length} diff(s)`);
        for (const d of diffs) {
            console.error(`  DIFF in ${d.scenario} at ${d.path || d.reason}:`);
            console.error(`    OLD: ${inspect(d.old, {depth: 4, colors: false})}`);
            console.error(`    NEW: ${inspect(d.new, {depth: 4, colors: false})}`);
        }
    }

    if (RUN_MUTANTS) {
        console.log(`[diffharness] Running ${MUTANTS.length} planted mutant conviction checks...`);
        for (const mutant of MUTANTS) {
            const mutated = mutant.mutate(newSources);
            if (mutated.mailbox === newSources.mailbox && mutated.observation === newSources.observation) {
                throw new Error(`Mutant '${mutant.id}' produced identical source strings!`);
            }
            const mutResults = runVariantInSubprocess(`mutant-${mutant.id}`, mutated);
            const diffs      = compareResults(oldResults, mutResults);
            const convicted  = diffs.length > 0;
            summary.mutantConvictions.push({
                id         : mutant.id,
                description: mutant.description,
                convicted,
                diffCount  : diffs.length,
                caughtBy   : diffs.map(d => `${d.scenario}@${d.path || d.reason}`)
            });
            const mark = convicted ? 'CONVICTED' : 'ESCAPED';
            console.log(`  [${mark}] ${mutant.id}: ${diffs.length} diff(s) (${diffs.map(d => `${d.scenario}@${d.path || d.reason}`).join(', ')})`);
        }
    }

    if (EMIT_JSON) {
        console.log(JSON.stringify(summary, null, 2));
    }

    const realFailed   = summary.realHead && summary.realHead.diffs > 0;
    const mutantFailed = summary.mutantConvictions.some(m => !m.convicted);
    if (realFailed || mutantFailed) {
        process.exitCode = 1;
    }
}

main().catch(err => {
    console.error(err);
    process.exit(1);
});
```

</details>

- 2026-12-26T17:33:59Z @neo-gemini-maryam cross-referenced by PR #2756
- 2026-12-26T18:13:47Z @neo-gemini-maryam referenced in commit `ec63dea` - "chore(memory-core): retire dead MailboxService methods and deduplicate WAL repair, requestPublish, and SQL helpers (#2743)"
- 2026-12-26T18:13:47Z @neo-gemini-maryam referenced in commit `15020aa` - "refactor(memory-core): retire orphaned countMessages and pin requestPublish default composition (#2743)"
- 2026-12-26T18:23:33Z @neo-gemini-maryam referenced in commit `1f2acfb` - "chore(memory-core): retire dead MailboxService methods and deduplicate WAL repair, requestPublish, and SQL helpers (#2743) (#2756)

* chore(memory-core): retire dead MailboxService methods and deduplicate WAL repair, requestPublish, and SQL helpers (#2743)

* refactor(memory-core): retire orphaned countMessages and pin requestPublish default composition (#2743)"
- 2026-12-26T18:23:34Z @neo-gemini-maryam closed this issue

