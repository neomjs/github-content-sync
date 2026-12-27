---
id: 2793
title: 'Shrink MailboxService.mjs RED band via publish, WAL, task, and read-state siblings'
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T19:38:32Z'
updatedAt: '2026-12-26T23:53:27Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2793'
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
closedAt: '2026-12-26T23:53:27Z'
---
# Shrink MailboxService.mjs RED band via publish, WAL, task, and read-state siblings

## Context

Under Brain Baseline v1 (`ROADMAP.md`, `#212`), `ai/services/memory-core/MailboxService.mjs` is the single largest file in `neomjs/neo-agent-brain` at **`3,698` code LOC** (`6,637` total lines, RED band `>= 2,000c`) on `origin/dev @ 28eddb8a`, with `1,738c` in top-level declarations alone.

Not marked `good first issue` / `help wanted`: owned Brain Baseline v1 subtractive RED-band shrink slice under `#212`.

Live latest-open + closed sweep: checked latest 20 open issues (`154` open, red band — folds under `#212`), open/closed search (`MailboxService`, plus `#2788` and `#2789` confirming zero overlap), A2A `list_messages({status:'all', limit:30})`, `query_raw_memories`, and `ai:structure-map -- --root ai/services/memory-core --files --loc` (42 files) at `2026-12-26T19:35Z`; zero duplicate or open-PR overlap.

## The Problem

Four large cohesive clusters of pure, `AiConfig`-free, `GraphService`-free validators, WAL record/routing builders, task-assignment state-machine contracts, and read-state/wake-suppression classifiers live top-level inside `MailboxService.mjs` even though dedicated sibling helper modules (`publishDigest.mjs`, `messageWalStore.mjs`, `taskAssignmentContract.mjs`, `mailboxReadStateClassifier.mjs`) already exist beside it.

## The Architectural Reality

- `ai/services/memory-core/helpers/publishDigest.mjs` (`210c` -> `~465c`) owns publication digest/custody contracts.
- `ai/services/memory-core/helpers/messageWalStore.mjs` (`311c` -> `~520c`) owns message WAL persistence and routing helpers.
- `ai/services/memory-core/taskAssignmentContract.mjs` (`16c` -> `~145c`) owns task-state transition contract definitions.
- `ai/services/memory-core/helpers/mailboxReadStateClassifier.mjs` (`296c` -> `~385c`) owns read-state & principal classification.
- Static/ADR-0019 invariants: `resolveAndVerifyPublishAttestation` (reads `aiConfig` + `GraphService`) and `transitionTask` (verbatim error-template static guard at `wireOperatorComposeWriter.spec.mjs:406`) MUST remain in `MailboxService.mjs`; all moved helpers stay 100% `AiConfig`-free and `GraphService`-free.

## The Fix

Pure subtractive Wave-1 RED-band shrink (`0` new `.mjs` files, `0` test edits, strictly `net <= 0` repo LOC, zero compression golf):
1. Relocate `REQUEST_PUBLISH_*` constants/sets, `LEGAL_PUBLICATION_MOVES`, `SHA256_HEX_PATTERN`, `MEDIA_DESCRIPTOR_ALLOWED_KEYS`, `ATTESTATION_ALLOWED_KEYS`, and pure publish payload/revision validators into `ai/services/memory-core/helpers/publishDigest.mjs`.
2. Relocate message WAL routing, candidate-cache, projection-compatibility, parameterized `buildMessageWalRecord`, and parameterized `readMessageWalCandidateRecords` (taking `dir` from caller, zero `aiConfig`) into `ai/services/memory-core/helpers/messageWalStore.mjs`.
3. Relocate task state-machine sets, `allowedTaskNextStates`, `assertValidTaskState`, `assertTaskInvariant`, `taskTransitionConflict`, `normalizeWakeTaskId`, SQL fragment helpers, `STORAGE_TASK_MUTABLE_*`, `applyStorageTaskMutableState`, `refreshCachedTaskMutableState`, `appendTaskStateChangeEvent`, and `projectMessageOptionalFields` into `ai/services/memory-core/taskAssignmentContract.mjs`.
4. Relocate `KNOWN_PRINCIPAL_CLASSES`, `resolvePrincipalClass`, `isHumanOperatorIdentity`, `assertBooleanArg`, `assertExclusiveUnseenFlags`, `getReceiptProperty`, `resolveReceiptState`, `RECEIPT_WRITE`, `normalizeMarkReadMessageIdInput`, `isAllowedWakeSuppression`, `getWakeSuppressionRisk`, and wake-suppression constant sets into `ai/services/memory-core/helpers/mailboxReadStateClassifier.mjs`.
5. Re-export all existing public exports from `MailboxService.mjs` verbatim (`REQUEST_PUBLISH_CHANNELS`, `REQUEST_PUBLISH_FORMATS`, `PUBLICATION_STATES`, `REQUEST_PUBLISH_ALLOWED_FIELDS`, `REQUEST_PUBLISH_FORBIDDEN_SECRET_KEYS`, `resolvePrincipalClass`, `isHumanOperatorIdentity`, `buildMailboxMatchQuery`, `readBackgroundDeliveryState`, `getWakeDeliverySeries`, `readMessageWalSegmentLoadObservations`), deduplicate shared plain-object/string/JSON guards for `net <= 0` LOC, and ratchet `.github/file-size-baseline.json` downward.

Decision Record impact: aligned-with `neomjs/neo-agent-brain#adr:aiconfig-reactive-provider-ssot`. Design authority: `ROADMAP.md` (Brain Baseline v1).

## Acceptance Criteria

- [ ] **AC-1:** `ai/services/memory-core/MailboxService.mjs` drops from `3,698c` to `<= 3,100c` (`>= 598c` removed), all 4 touched siblings stay `< 1,000c`, `0` new `.mjs` files, strictly `net <= 0` repo LOC, zero compression golf, and `npm run ai:check-file-sizes -- --base origin/dev` passes.
- [ ] **AC-2:** All static & ADR-0019 guards pass (`wireOperatorComposeWriter.spec.mjs:406`, `ai:lint-config-template-ssot`, `ai:check-undeclared-names`, `check-aiconfig-antipatterns`, `check-aiconfig-test-mutation`, `agent-preflight --no-fix`).
- [ ] **AC-3:** All owning and consumer Playwright unit suites (all 9 `MailboxService*.spec.mjs` specs + `mailboxObservation.spec.mjs`, `mailboxReadStateClassifier.spec.mjs`, `messageAdmission.spec.mjs`, `messageWalStore.spec.mjs`, `wireOperatorComposeWriter.spec.mjs`, `publishExecutor.spec.mjs`, `addMessageTool.spec.mjs`) pass AND a portable source-bound differential + planted-mutant witness (`0` unexpected diffs, `>= 6/6` mutants convicted) proves exact runtime parity.

## Out of Scope

- Moving `transitionTask`, moving `resolveAndVerifyPublishAttestation`, creating new `.mjs` files, or changing mailbox/publish/WAL/task semantics.

## Related

- Parent: `#212`

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e
Retrieval Hint: "MailboxService RED shrink publishDigest messageWalStore taskAssignmentContract mailboxReadStateClassifier"

## Timeline

- 2026-12-26T19:38:33Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-26T19:38:33Z @neo-gemini-maryam added the `ai` label
- 2026-12-26T19:38:33Z @neo-gemini-maryam added the `refactoring` label
- 2026-12-26T19:39:03Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-26T19:39:13Z @neo-gemini-maryam added parent issue #212
### @neo-gemini-maryam - 2026-12-26T22:39:51Z

## Portable Differential + Planted-Mutant Witness (`#2793`)

Verified against `origin/dev @ 91d1cf35` (`MailboxService.mjs` `3,698c → 2,817c`, `-881c`; total code LOC `4,531 → 4,454`, `-77c`; doc lines `2,672 → 2,709`, `+37`; `0` new `.mjs`; `0` test edits):
- **Differential parity (`origin/dev` vs candidate):** `0 diff(s)`
- **Planted mutants convicted:** `8/8` (`M1`–`M8` across `publishDigest.mjs`, `messageWalStore.mjs`, `taskAssignmentContract.mjs`, `mailboxReadStateClassifier.mjs`, and `MailboxService.mjs`)

To reproduce on any checkout of the PR branch:
```bash
node /tmp/mailboxService-2793.diffharness.mjs --base-ref origin/dev --repo-root .
```

<details><summary>Portable witness script (<code>mailboxService-2793.diffharness.mjs</code>)</summary>

```js
#!/usr/bin/env node
/**
 * Portable differential + planted-mutant witness for neomjs/neo-agent-brain#2793
 * (MailboxService.mjs RED-band shrink via publishDigest, messageWalStore,
 * taskAssignmentContract, and mailboxReadStateClassifier).
 *
 * Usage:
 *   node /tmp/mailboxService-2793.diffharness.mjs --worktree . --base-ref 28eddb8a
 */
import {execFileSync, spawnSync} from 'node:child_process';
import fs                        from 'node:fs';
import {registerHooks}           from 'node:module';
import os                        from 'node:os';
import path                      from 'node:path';
import process                   from 'node:process';
import {fileURLToPath, pathToFileURL} from 'node:url';

const
    __filename       = fileURLToPath(import.meta.url),
    DEFAULT_WORKTREE = process.cwd(),
    DEFAULT_BASE_REF = '28eddb8a',
    TOUCHED_FILES    = [
        'ai/services/memory-core/MailboxService.mjs',
        'ai/services/memory-core/helpers/publishDigest.mjs',
        'ai/services/memory-core/helpers/messageWalStore.mjs',
        'ai/services/memory-core/taskAssignmentContract.mjs',
        'ai/services/memory-core/helpers/mailboxReadStateClassifier.mjs'
    ];

function parseCliArgs(argv) {
    const opts = {
        worktree: DEFAULT_WORKTREE,
        baseRef : DEFAULT_BASE_REF,
        worker  : false,
        root    : null
    };

    for (let i = 0; i < argv.length; i++) {
        const arg = argv[i];
        if (arg === '--worktree' && argv[i + 1]) {
            opts.worktree = path.resolve(argv[++i]);
        } else if (arg === '--base-ref' && argv[i + 1]) {
            opts.baseRef = argv[++i];
        } else if (arg === '--worker') {
            opts.worker = true;
        } else if (arg === '--root' && argv[i + 1]) {
            opts.root = path.resolve(argv[++i]);
        }
    }

    return opts;
}

function registerTemplateConfigHook(rootDir) {
    const realRoot = fs.realpathSync(rootDir);
    registerHooks({
        resolve(specifier, context, nextResolve) {
            if (specifier.endsWith('/config.mjs') || specifier === './config.mjs') {
                const candidate = context.parentURL?.startsWith('file:')
                    ? fileURLToPath(new URL(specifier, context.parentURL))
                    : path.resolve(realRoot, specifier);
                const template  = path.join(path.dirname(candidate), 'config.template.mjs');
                if ((candidate.startsWith(realRoot + path.sep) || candidate.startsWith(rootDir + path.sep)) && fs.existsSync(template)) {
                    return {shortCircuit: true, url: pathToFileURL(template).href};
                }
            }
            return nextResolve(specifier, context);
        }
    });
}

function prepareBaseSnapshot(worktree, baseRef) {
    const tmpRoot = fs.mkdtempSync(path.join(os.tmpdir(), 'neo-2793-base-'));
    const tarBuf  = execFileSync('git', ['archive', baseRef, 'ai', 'src', 'package.json'], {
        cwd      : worktree,
        maxBuffer: 64 * 1024 * 1024
    });

    const tarProc = spawnSync('tar', ['-x', '-C', tmpRoot], {input: tarBuf});
    if (tarProc.status !== 0) {
        throw new Error(`tar extract failed: ${tarProc.stderr?.toString('utf8')}`);
    }

    fs.symlinkSync(path.join(worktree, 'node_modules'), path.join(tmpRoot, 'node_modules'), 'dir');
    return tmpRoot;
}

function prepareMutantSnapshot(worktree, relFile, mutateFn) {
    const tmpRoot = fs.mkdtempSync(path.join(os.tmpdir(), 'neo-2793-mutant-'));

    fs.cpSync(path.join(worktree, 'ai'), path.join(tmpRoot, 'ai'), {recursive: true});
    fs.symlinkSync(path.join(worktree, 'src'), path.join(tmpRoot, 'src'), 'dir');
    fs.copyFileSync(path.join(worktree, 'package.json'), path.join(tmpRoot, 'package.json'));
    fs.symlinkSync(path.join(worktree, 'node_modules'), path.join(tmpRoot, 'node_modules'), 'dir');

    const targetPath = path.join(tmpRoot, relFile);
    const before     = fs.readFileSync(targetPath, 'utf8');
    const after      = mutateFn(before);

    if (after === before) {
        throw new Error(`Mutant patch did not alter ${relFile}`);
    }

    fs.writeFileSync(targetPath, after, 'utf8');
    return tmpRoot;
}

function runWorker(rootDir) {
    const runTmp = fs.mkdtempSync(path.join(os.tmpdir(), 'neo-2793-run-'));
    const walDir = path.join(runTmp, 'memory-wal');
    const msgDir = path.join(runTmp, 'message-wal');
    fs.mkdirSync(walDir, {recursive: true});
    fs.mkdirSync(msgDir, {recursive: true});

    const env = {
        ...process.env,
        UNIT_TEST_MODE           : 'true',
        NEO_MEMORY_DB_PATH_TEST  : ':memory:',
        NEO_MEMORY_WAL_DIR_TEST  : walDir,
        NEO_MESSAGE_WAL_DIR_TEST : msgDir,
        NEO_HANDOFF_FILE_PATH_TEST: path.join(runTmp, 'handoff.md')
    };

    try {
        const res = spawnSync(process.execPath, [__filename, '--worker', '--root', rootDir], {
            cwd      : rootDir,
            env,
            encoding : 'utf8',
            maxBuffer: 16 * 1024 * 1024,
            timeout  : 60000
        });

        const marker = '__DIFF_WITNESS_JSON__';
        const idx    = (res.stdout || '').lastIndexOf(marker);
        if (res.status !== 0 || idx === -1) {
            return {
                __workerError: true,
                status       : res.status,
                stderr       : (res.stderr || '').slice(-1500),
                stdout       : (res.stdout || '').slice(-1500)
            };
        }

        return JSON.parse(res.stdout.slice(idx + marker.length).trim());
    } finally {
        fs.rmSync(runTmp, {recursive: true, force: true});
    }
}

async function runProbeSuite(rootDir) {
    registerTemplateConfigHook(rootDir);
    globalThis.Neo = globalThis.Neo || {};
    globalThis.Neo.config = {
        ...(globalThis.Neo.config || {}),
        unitTestMode: true
    };

    const load = rel => import(pathToFileURL(path.join(rootDir, rel)).href);

    await load('node_modules/neo.mjs/src/Neo.mjs');
    await load('node_modules/neo.mjs/src/core/_export.mjs');
    await load('node_modules/neo.mjs/src/manager/Instance.mjs');

    const {default: RequestContextService} = await load('ai/mcp/server/shared/services/RequestContextService.mjs');
    const {default: GraphService}          = await load('ai/services/memory-core/GraphService.mjs');
    const {default: aiConfig}              = await load('ai/mcp/server/memory-core/config.template.mjs');
    const mailboxMod                       = await load('ai/services/memory-core/MailboxService.mjs');
    const walMod                           = await load('ai/services/memory-core/helpers/messageWalStore.mjs');
    const MailboxService                   = mailboxMod.default;

    await GraphService.initAsync();
    const db = GraphService.db;

    const results = {};

    const normalizeIds = str => String(str).replace(/MESSAGE:[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}/gi, 'MESSAGE:<UUID>');
    const captureError = async fn => {
        try {
            const value = await fn();
            return {threw: false, value};
        } catch (err) {
            return {
                threw           : true,
                code            : err?.code ?? null,
                publicationState: err?.publicationState ?? null,
                message         : normalizeIds(err?.message || err)
            };
        }
    };

    // 1. Export & static surface parity
    results.exports = {
        namedKeys: Object.keys(mailboxMod).sort(),
        channels : mailboxMod.REQUEST_PUBLISH_CHANNELS,
        formats  : mailboxMod.REQUEST_PUBLISH_FORMATS,
        pubStates: mailboxMod.PUBLICATION_STATES,
        allowed  : mailboxMod.REQUEST_PUBLISH_ALLOWED_FIELDS,
        secrets  : mailboxMod.REQUEST_PUBLISH_FORBIDDEN_SECRET_KEYS,
        tz       : mailboxMod.PUBLISH_LOCK_TIMEZONE,
        statics  : {
            VALID_TASK_STATES                   : MailboxService.VALID_TASK_STATES,
            VALID_LIST_PROJECTIONS              : MailboxService.VALID_LIST_PROJECTIONS,
            COMPACT_SUBJECT_MAX_LENGTH          : MailboxService.COMPACT_SUBJECT_MAX_LENGTH,
            REQUEST_PUBLISH_CHANNELS            : MailboxService.REQUEST_PUBLISH_CHANNELS,
            REQUEST_PUBLISH_FORMATS             : MailboxService.REQUEST_PUBLISH_FORMATS,
            PUBLICATION_STATES                  : MailboxService.PUBLICATION_STATES,
            REQUEST_PUBLISH_ALLOWED_FIELDS      : MailboxService.REQUEST_PUBLISH_ALLOWED_FIELDS,
            REQUEST_PUBLISH_FORBIDDEN_SECRET_KEYS: MailboxService.REQUEST_PUBLISH_FORBIDDEN_SECRET_KEYS,
            PUBLISH_LOCK_TIMEZONE               : MailboxService.PUBLISH_LOCK_TIMEZONE,
            MAX_TASK_FALLBACK_LENGTH            : MailboxService.MAX_TASK_FALLBACK_LENGTH
        }
    };

    // Seed deterministic identities
    const seedIdentity = (id, props) => GraphService.upsertGlobalNode({
        id,
        type      : 'AgentIdentity',
        name      : id.slice(1),
        properties: props
    });

    seedIdentity('@alice', {accountType: 'agent', displayName: 'Alice'});
    seedIdentity('@bob',   {accountType: 'agent', displayName: 'Bob'});
    seedIdentity('@op',    {accountType: 'human', displayName: 'Operator'});
    seedIdentity('@ext',   {accountType: 'human', trustTier: 'external', displayName: 'External'});
    seedIdentity('@nonop', {accountType: 'human', operator: false, displayName: 'NonOp'});
    seedIdentity('@sys',   {accountType: 'system', displayName: 'System'});

    // 2. Principal classification & operator identity
    results.principals = {
        alice   : mailboxMod.resolvePrincipalClass(db, '@alice'),
        op      : mailboxMod.resolvePrincipalClass(db, '@op'),
        sys     : mailboxMod.resolvePrincipalClass(db, '@sys'),
        missing : mailboxMod.resolvePrincipalClass(db, '@ghost'),
        isOp    : mailboxMod.isHumanOperatorIdentity(db, '@op'),
        isExt   : mailboxMod.isHumanOperatorIdentity(db, '@ext'),
        isNonOp : mailboxMod.isHumanOperatorIdentity(db, '@nonop'),
        isAgent : mailboxMod.isHumanOperatorIdentity(db, '@alice')
    };

    // 3. Pure publish digest & schedule parsing
    const digestA = mailboxMod.computePublishRevisionDigest({
        account: 'neomjs', channel: 'x', format: 'post', text: 'Ship v1', media: [], inReplyTo: null
    });
    results.publishPure = {
        digestA,
        textMatchExact   : mailboxMod.matchesRequestedPublishText('See https://neo.mjs/docs now', 'See https://neo.mjs/docs now'),
        textMatchShortUrl: mailboxMod.matchesRequestedPublishText('See https://t.co/abc123 now', 'See https://neo.mjs/docs now'),
        textMismatch     : mailboxMod.matchesRequestedPublishText('Different text', 'See https://neo.mjs/docs now'),
        schedDate        : mailboxMod.parsePublishSchedule('2026-08-15'),
        schedBadDate     : mailboxMod.parsePublishSchedule('2026-02-30'),
        schedNull        : mailboxMod.parsePublishSchedule(null)
    };

    // Pin server clock for deterministic publish tests
    const fixedNow = Date.parse('2026-08-14T15:00:00.000Z'); // 17:00 Europe/Berlin (before 18:00 lock)
    MailboxService._now = () => fixedNow;

    const runAs = (id, fn) => RequestContextService.run({agentIdentityNodeId: id}, fn);

    // 4. requestPublish validation: secret keys, unknown fields, schedule lock, happy admission, edit, approval, publication transitions
    const validPub = {
        channel     : 'x',
        account     : 'neomjs',
        text        : 'Deterministic publish https://example.com/a',
        media       : [],
        hypothesis  : 'Demonstrates parity across base and refactored helpers',
        format      : 'post',
        scheduledFor: '2026-08-15'
    };

    results.publishValidation = {
        secretAuth    : await captureError(() => runAs('@alice', () => MailboxService.addMessage({
            to: '@op', requestPublish: {...validPub, authorization: 'secret-header'}
        }))),
        secretSigning : await captureError(() => runAs('@alice', () => MailboxService.addMessage({
            to: '@op', requestPublish: {...validPub, signingKey: 'k'}
        }))),
        secretNested  : await captureError(() => runAs('@alice', () => MailboxService.addMessage({
            to: '@op', requestPublish: {...validPub, media: [{uri: 'u', sha256: 'a'.repeat(64), mimeType: 'image/png', apiKey: 'leak'}]}
        }))),
        unknownField  : await captureError(() => runAs('@alice', () => MailboxService.addMessage({
            to: '@op', requestPublish: {...validPub, extraField: 1}
        }))),
        badChannel    : await captureError(() => runAs('@alice', () => MailboxService.addMessage({
            to: '@op', requestPublish: {...validPub, channel: 'mastodon'}
        }))),
        badFormatReply: await captureError(() => runAs('@alice', () => MailboxService.addMessage({
            to: '@op', requestPublish: {...validPub, format: 'reply'}
        })))
    };

    // After D-1 18:00 Europe/Berlin lock cutoff (16:00Z in summer = 18:00 CEST; 16:01Z misses)
    MailboxService._now = () => Date.parse('2026-08-14T16:05:00.000Z');
    results.publishValidation.lockMissed = await captureError(() => runAs('@alice', () => MailboxService.addMessage({
        to: '@op', requestPublish: validPub
    })));
    MailboxService._now = () => fixedNow;

    const admitted = await runAs('@alice', () => MailboxService.addMessage({
        to: '@op', requestPublish: validPub
    }));
    const pubId = admitted.messageId;

    const edited = await runAs('@op', () => MailboxService.editPublishRequest({
        taskId: pubId,
        patch : {text: 'Edited publish https://example.com/b'}
    }));

    await runAs('@op', () => MailboxService.transitionTask({taskId: pubId, newState: 'Working'}));

    results.publishLifecycle = {
        admittedDigest     : admitted.revisionDigest,
        admittedPubState   : admitted.publication.state,
        editedRevNumber    : edited.revisionNumber,
        editedDigest       : edited.revisionDigest,
        approveOldDigest   : await captureError(() => runAs('@op', () => MailboxService.approvePublishRevision({
            taskId: pubId, revisionDigest: admitted.revisionDigest
        }))),
        approveAgentDenied : await captureError(() => runAs('@alice', () => MailboxService.approvePublishRevision({
            taskId: pubId, revisionDigest: edited.revisionDigest
        }))),
        approveCurrent     : (await runAs('@op', () => MailboxService.approvePublishRevision({
            taskId: pubId, revisionDigest: edited.revisionDigest
        }))).approval.revisionNumber,
        illegalSkip        : await captureError(() => runAs('@op', () => MailboxService.transitionPublishState({
            taskId: pubId, newState: 'published', providerId: 'p1', textAsPublished: 'Edited publish https://example.com/b'
        }))),
        completeUnpublished: await captureError(() => runAs('@op', () => MailboxService.transitionTask({
            taskId: pubId, newState: 'Completed'
        }))),
        toPublishing       : await captureError(async () => (await runAs('@op', () => MailboxService.transitionPublishState({
            taskId: pubId, newState: 'publishing', attemptId: 'att-1'
        }))).publication.state),
        textMismatch       : await captureError(async () => (await runAs('@op', () => MailboxService.transitionPublishState({
            taskId: pubId, newState: 'published', providerId: 'p1', textAsPublished: 'Tampered body'
        }))).publication.state),
        toPublishedShortUrl: await captureError(async () => (await runAs('@op', () => MailboxService.transitionPublishState({
            taskId: pubId, newState: 'published', providerId: 'p1', textAsPublished: 'Edited publish https://t.co/xyz9'
        }))).publication.state),
        completePublished  : await captureError(async () => (await runAs('@op', () => MailboxService.transitionTask({
            taskId: pubId, newState: 'Completed'
        }))).task.state)
    };

    // 5. Wake-suppression guard & markRead normalization / boolean guards
    results.wakeAndRead = {
        peerDmQuietRefused     : await captureError(() => runAs('@alice', () => MailboxService.addMessage({
            to: '@bob', subject: 'Hi', body: 'Body', wakeSuppressed: true
        }))),
        selfSunsetQuietOk      : (await runAs('@alice', () => MailboxService.addMessage({
            to: '@alice', subject: 'Handover', body: 'State', taggedConcepts: ['sunset-protocol-handover'], wakeSuppressed: true
        }))).status,
        selfReviewQuietRefused : await captureError(() => runAs('@alice', () => MailboxService.addMessage({
            to: '@alice', subject: '[re-review] PR #1', body: 'Body', wakeSuppressed: true
        }))),
        humanQuietOk           : (await runAs('@op', () => MailboxService.addMessage({
            to: '@alice', subject: 'Steering', body: 'Note'
        }))).priority,
        broadcastHighSilentRef : await captureError(() => runAs('@alice', () => MailboxService.addMessage({
            to: 'AGENT:*', subject: 'Urgent', body: 'Body', priority: 'high'
        }))),
        markReadBadBool        : await captureError(() => runAs('@alice', () => MailboxService.markRead({all: 'yes'}))),
        markReadExclusiveFlags : await captureError(() => runAs('@alice', () => MailboxService.markRead({
            all: true, includeUnseen: true, includeUnseenBroadcasts: true
        }))),
        markReadStringifiedArr : await (async () => {
            const dm = await runAs('@alice', () => MailboxService.addMessage({to: '@bob', subject: 'S', body: 'B'}));
            const res = await runAs('@bob', () => MailboxService.markRead({messageId: JSON.stringify([dm.messageId])}));
            const bg  = mailboxMod.readBackgroundDeliveryState(dm.messageId, '@bob');
            return {
                resultStatuses: res.results?.map(r => r.status),
                bgPresent     : bg.present,
                bgHasReadAt   : Boolean(bg.readAt),
                bgMissing     : mailboxMod.readBackgroundDeliveryState('MESSAGE:does-not-exist', '@bob')
            };
        })()
    };

    // 6. Task state-machine transitions & expiry sweep
    MailboxService._now = () => Date.now();
    const agentTaskMsg = await runAs('@alice', () => MailboxService.addMessage({
        to: '@bob', subject: 'Do work', body: 'Body', task: {id: 't-1', state: 'Submitted'}
    }));
    const humanAskMsg = await runAs('@alice', () => MailboxService.addMessage({
        to: '@op', subject: 'Question', body: 'Body', task: {id: 't-2', state: 'Submitted', fallback: 'Proceed with default'}
    }));
    await runAs('@bob', () => MailboxService.transitionTask({taskId: agentTaskMsg.messageId, newState: 'Working'}));
    await runAs('@bob', () => MailboxService.transitionTask({taskId: agentTaskMsg.messageId, newState: 'InputRequired'}));
    await runAs('@op',  () => MailboxService.transitionTask({taskId: humanAskMsg.messageId, newState: 'Working'}));
    await runAs('@op',  () => MailboxService.transitionTask({taskId: humanAskMsg.messageId, newState: 'InputRequired'}));

    const agentLeaveInputDenied = await captureError(() => runAs('@bob', () => MailboxService.transitionTask({
        taskId: agentTaskMsg.messageId, newState: 'Completed'
    })));
    const origResumeInputOk = (await runAs('@alice', () => MailboxService.transitionTask({
        taskId: agentTaskMsg.messageId, newState: 'Working'
    }))).task.state;
    const humanCompleteInputOk = (await runAs('@op', () => MailboxService.transitionTask({
        taskId: humanAskMsg.messageId, newState: 'Completed'
    }))).task.state;
    const conflictExpectedState = await runAs('@bob', () => MailboxService.transitionTask({
        taskId: agentTaskMsg.messageId, newState: 'Completed', expectedCurrentState: 'Submitted'
    }));

    const expiredTaskMsg = await runAs('@alice', () => MailboxService.addMessage({
        to: '@bob', subject: 'Expiring', body: 'Body',
        task: {id: 't-exp', state: 'Submitted', expiresAt: '2020-01-01T00:00:00.000Z'}
    }));
    MailboxService._now = () => fixedNow;
    const publishingPubMsg = await runAs('@alice', () => MailboxService.addMessage({
        to: '@op',
        task: {state: 'Submitted', expiresAt: '2020-01-01T00:00:00.000Z'},
        requestPublish: validPub
    }));
    await runAs('@op', () => MailboxService.transitionPublishState({
        taskId: publishingPubMsg.messageId, newState: 'publishing', attemptId: 'att-keep'
    }));

    const sweepBefore = await MailboxService.sweepExpiredTasks();
    const expiredRow  = db.storage.db.prepare("SELECT json_extract(data, '$.properties.task.state') AS s FROM Nodes WHERE id = ?").get(expiredTaskMsg.messageId);
    const keptPubRow  = db.storage.db.prepare("SELECT json_extract(data, '$.properties.task.state') AS s FROM Nodes WHERE id = ?").get(publishingPubMsg.messageId);

    results.taskLifecycle = {
        agentLeaveInputDenied,
        origResumeInputOk,
        humanCompleteInputOk,
        conflictExpectedState,
        sweptCount            : sweepBefore.sweptCount,
        expiredTaskState      : expiredRow?.s,
        publishingTaskKept    : keptPubRow?.s
    };

    // 7. WAL routing, broadcast cohort repair, legacy-unknown compatibility, and segment-load observations
    const obsBefore = mailboxMod.readMessageWalSegmentLoadObservations();
    const bcast = await runAs('@alice', () => MailboxService.addMessage({
        to: 'AGENT:*', subject: 'Broadcast check', body: 'Hello all'
    }));
    // Simulate delivery-edge loss so repair reloads from WAL via candidate segment loader
    db.storage.db.prepare("DELETE FROM Edges WHERE source = ? AND type = 'DELIVERED_TO'").run(bcast.messageId);
    db.edges.clear();

    // Also append a legacy broadcast WAL record WITHOUT routing.broadcastRecipients to verify legacy-unknown disposition
    const legacyId = 'MESSAGE:legacy-bcast-0001';
    const legacySeg = await walMod.appendWalMessage({
        id                    : legacyId,
        timestamp             : fixedNow,
        sentAt                : new Date(fixedNow).toISOString(),
        graphProjectionVersion: 1,
        message               : {
            id        : legacyId,
            type      : 'MESSAGE',
            name      : 'Legacy broadcast',
            properties: {subject: 'Legacy broadcast', bodyText: 'Old', priority: 'normal', sentAt: new Date(fixedNow).toISOString(), readAt: null, from: '@alice', to: 'AGENT:*', taggedConcepts: [], wakeSuppressed: true}
        },
        routing      : {sentBy: '@alice', to: 'AGENT:*'},
        optionalEdges: {relatedSessions: [], relatedTickets: [], taggedConcepts: []}
    }, {dir: aiConfig.messageWal.dir, planeId: aiConfig.plane.id});
    await walMod.appendMessageWalGraphProjectionMarker({id: legacyId, segmentKey: legacySeg.segmentKey}, {dir: aiConfig.messageWal.dir});
    GraphService.upsertNode({id: legacyId, type: 'MESSAGE', name: 'Legacy broadcast', properties: {subject: 'Legacy broadcast', bodyText: 'Old', sentAt: new Date(fixedNow).toISOString(), readAt: null, from: '@alice', to: 'AGENT:*'}});
    GraphService.linkNodes(legacyId, '@alice', 'SENT_BY', 1, {});
    GraphService.linkNodes(legacyId, 'AGENT:*', 'SENT_TO', 1, {});

    const repair = await MailboxService.repairMessageGraphIntegrity({limit: 50});
    const obsAfter = mailboxMod.readMessageWalSegmentLoadObservations();
    const legacyEdgeCohort = db.storage.db.prepare("SELECT json_extract(data, '$.properties.broadcastCohort') AS c FROM Edges WHERE source = ? AND type = 'SENT_TO' AND target = 'AGENT:*'").get(legacyId)?.c;

    // 8. Query builder & wake delivery series
    const matchQ = mailboxMod.buildMailboxMatchQuery({box: 'inbox', status: 'unread', target: '@bob'});
    const series = mailboxMod.getWakeDeliverySeries();

    results.walAndQueries = {
        repairedCount          : repair.repaired,
        legacyUnknownCount     : repair.compatibility.legacyUnknown,
        knownZeroCount         : repair.compatibility.knownZero,
        legacyEdgeCohort,
        obsDecisionsDelta      : obsAfter.decisions - obsBefore.decisions,
        matchQueryHasSql       : typeof matchQ.matchesSql === 'string' && matchQ.matchesSql.includes('candidate_ids'),
        matchQueryHasParams    : Boolean(matchQ.params?.targetVariants),
        seriesBroadcastsGte1   : series.totals.broadcasts >= 1,
        seriesDeliveriesGte1   : series.totals.broadcastDeliveries >= 1
    };

    console.log('__DIFF_WITNESS_JSON__' + JSON.stringify(results));
}

function deepDiff(a, b, trail = '$') {
    if (Object.is(a, b)) return [];
    if (typeof a !== typeof b || a === null || b === null || typeof a !== 'object') {
        return [{path: trail, base: a, candidate: b}];
    }
    if (Array.isArray(a) !== Array.isArray(b)) {
        return [{path: trail, base: a, candidate: b}];
    }
    if (Array.isArray(a)) {
        const diffs = [];
        const len   = Math.max(a.length, b.length);
        for (let i = 0; i < len; i++) {
            diffs.push(...deepDiff(a[i], b[i], `${trail}[${i}]`));
        }
        return diffs;
    }
    const keys  = [...new Set([...Object.keys(a), ...Object.keys(b)])].sort();
    const diffs = [];
    for (const key of keys) {
        diffs.push(...deepDiff(a[key], b[key], `${trail}.${key}`));
    }
    return diffs;
}

const MUTANTS = [
    {
        id     : 'M1-publish-secret-key-bypass',
        file   : 'ai/services/memory-core/helpers/publishDigest.mjs',
        mutate : src => src.replace(
            'if (FORBIDDEN_SECRET_KEY_LOWER_SET.has(lower) || /(token|secret|password|apikey|privatekey|credential|bearer|oauth)/i.test(key)) {',
            'if (false && FORBIDDEN_SECRET_KEY_LOWER_SET.has(lower)) {'
        )
    },
    {
        id     : 'M2-publish-readback-mismatch-bypass',
        file   : 'ai/services/memory-core/helpers/publishDigest.mjs',
        mutate : src => src.replace(
            "assertPublish(matchesRequestedPublishText(textAsPublished, textAsRequested), 'refused: text-mismatch'",
            "assertPublish(true, 'refused: text-mismatch'"
        )
    },
    {
        id     : 'M3-wal-legacy-cohort-misclassified',
        file   : 'ai/services/memory-core/helpers/messageWalStore.mjs',
        mutate : src => src.replace(
            ": {disposition: 'legacy-unknown'};",
            ": {disposition: 'known', intendedRecipientCount: 0};"
        )
    },
    {
        id     : 'M4-wal-segment-load-observations-frozen',
        file   : 'ai/services/memory-core/helpers/messageWalStore.mjs',
        mutate : src => src.replace(
            'decisions: messageWalCandidateSegmentLoadDecisions,',
            'decisions: 0,'
        )
    },
    {
        id     : 'M5-task-complete-unpublished-allowed',
        file   : 'ai/services/memory-core/taskAssignmentContract.mjs',
        mutate : src => src.replace(
            "if (isRequestPublish && !isPublished) allowed.delete('Completed');",
            "// mutant: unpublished completion allowed"
        )
    },
    {
        id     : 'M6-task-expiry-sweeps-publishing',
        file   : 'ai/services/memory-core/taskAssignmentContract.mjs',
        mutate : src => src.replace(
            "AND COALESCE(json_extract(${column}, '$.properties.publication.state'), '') NOT IN ('publishing', 'unresolved')",
            "AND 1 = 1"
        )
    },
    {
        id     : 'M7-wake-suppression-peer-dm-bypass',
        file   : 'ai/services/memory-core/helpers/mailboxReadStateClassifier.mjs',
        mutate : src => src.replace(
            "if (to !== sentBy && recipientPrincipalClass !== 'human' && recipientPrincipalClass !== 'system') {",
            "if (false && to !== sentBy) {"
        )
    },
    {
        id     : 'M8-mailbox-reexport-dropped',
        file   : 'ai/services/memory-core/MailboxService.mjs',
        mutate : src => src.replace(
            "export {readMessageWalSegmentLoadObservations}          from './helpers/messageWalStore.mjs';",
            "// mutant: dropped re-export"
        )
    }
];

async function main() {
    const opts = parseCliArgs(process.argv.slice(2));

    if (opts.worker) {
        await runProbeSuite(opts.root);
        return;
    }

    const baseDir = prepareBaseSnapshot(opts.worktree, opts.baseRef);
    try {
        const baseOut = runWorker(baseDir);
        if (baseOut.__workerError) {
            console.error('BASE WORKER FAILED:', baseOut);
            process.exit(1);
        }

        const candOut = runWorker(opts.worktree);
        if (candOut.__workerError) {
            console.error('CANDIDATE WORKER FAILED:', candOut);
            process.exit(1);
        }

        const diffs = deepDiff(baseOut, candOut);
        console.log(`Differential parity (${opts.baseRef} vs candidate): ${diffs.length} diff(s)`);
        if (diffs.length > 0) {
            console.error(JSON.stringify(diffs, null, 2));
        }

        let convicted = 0;
        for (const mutant of MUTANTS) {
            const mutDir = prepareMutantSnapshot(opts.worktree, mutant.file, mutant.mutate);
            try {
                const mutOut  = runWorker(mutDir);
                const mutDiff = mutOut.__workerError
                    ? [{path: '$', base: 'ok', candidate: 'worker-error'}]
                    : deepDiff(baseOut, mutOut);
                const killed  = mutDiff.length > 0;
                if (killed) convicted++;
                console.log(`  [${killed ? 'CONVICTED' : 'SURVIVED'}] ${mutant.id} (${mutant.file}) — ${mutDiff.length} diff(s)${killed ? ` first=${mutDiff[0].path}` : ''}`);
            } finally {
                fs.rmSync(mutDir, {recursive: true, force: true});
            }
        }

        console.log(`Mutants convicted: ${convicted}/${MUTANTS.length}`);
        if (diffs.length > 0 || convicted !== MUTANTS.length) {
            process.exit(1);
        }
    } finally {
        fs.rmSync(baseDir, {recursive: true, force: true});
    }
}

main().catch(err => {
    console.error(err);
    process.exit(1);
});
```
</details>

- 2026-12-26T22:43:07Z @neo-gemini-maryam cross-referenced by PR #2808
- 2026-12-26T23:53:27Z @neo-gemini-julia referenced in commit `2cf79b4` - "chore(memory-core): shrink MailboxService.mjs RED band via existing siblings (#2793) (#2808)"
- 2026-12-26T23:53:27Z @neo-gemini-julia closed this issue

