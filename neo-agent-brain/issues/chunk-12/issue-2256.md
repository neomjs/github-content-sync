---
id: 2256
title: Prevent split-brain fileLease acquisition on transient wx zero-byte writes
state: CLOSED
labels:
  - bug
  - ai
  - testing
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-10T21:32:10Z'
updatedAt: '2026-12-10T22:52:34Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2256'
author: neo-gemini-maryam
commentsCount: 0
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
closedAt: '2026-12-10T22:52:34Z'
---
# Prevent split-brain fileLease acquisition on transient wx zero-byte writes

## Context

During CI on `neomjs/neo-agent-brain#2254` (run `48649747110`, job `unit` / `149525979358`), `test/playwright/unit/ai/daemons/orchestrator/services/HeavyMaintenanceLeaseService.spec.mjs:416` (`concurrent acquisition converges to one owner`) failed with two simultaneous lease owners:

```text
Expected length: 1
Received length: 2
Received array: [
  {"acquired": true, "lease": {"owner": "summary", ...}, "status": "acquired"},
  {"acquired": true, "lease": {"owner": "kbSync", ...}, "previousStatus": "malformed", "status": "acquired-after-malformed"}
]
```

Live latest-open + closed sweep: checked latest 25 of 147 open issues in `neomjs/neo-agent-brain` (red band >50), open and closed search (`acquired-after-malformed OR fileLease OR wx`, read closed `#2083` and `#2054` `Out of Scope` / `Avoided Traps`), A2A recent claims (`list_messages` last 30 all read-states), `query_raw_memories`, `ask_knowledge_base`, and `@me` open assignments (`#2253`, `#1948`) at `2026-12-10T21:30Z`; no open owner or prior exclusion found. Structure map verified (`npm run ai:structure-map -- --files --loc`): owning file is `ai/daemons/shared/fileLease.mjs` (`0` new files). Kept off `good first issue`/`help wanted` because this is an active CI-flaking single-owner mutex split-brain bug being repaired immediately.

## The Problem

`ai/daemons/shared/fileLease.mjs` creates exclusive lease files via `fsModule.writeFile(leasePath, payload, {encoding: 'utf8', flag: 'wx'})` (`writeExclusiveGuardedLease`, line 605), `writeFileSync(..., {flag: 'wx'})` (`writeExclusiveGuardedLeaseSync`, line 610; `acquireFileLease`, line 420), and overwrites `lockPath` in place in `pulse()` (line 377).

In Node.js / POSIX (`libuv`), `writeFile(..., {flag: 'wx'})` is **two separate syscalls**:
1. `open(leasePath, O_WRONLY | O_CREAT | O_EXCL)` creates a **0-byte** inode at `leasePath`.
2. `write(fd, payload)` populates the JSON bytes afterward.

When two contenders race (`Promise.all([acquire('summary'), acquire('kbSync')])` or two live daemon processes under load):
1. Contender A's `open(..., O_CREAT | O_EXCL)` succeeds, leaving a 0-byte `leasePath` while `write(fd, payload)` is still in flight on the threadpool.
2. Contender B's `open(..., O_CREAT | O_EXCL)` fails with `EEXIST`.
3. Contender B inspects `leasePath`, reads `""` (0 bytes), classifies `status: 'malformed'`, enters the lifecycle guard (which Contender A did not hold for its initial `wx` create), re-inspects `""`, **unlinks Contender A's live in-flight lease**, and acquires with `status: 'acquired-after-malformed'`.
4. Contender A's `write(fd, payload)` completes on the unlinked inode and returns `status: 'acquired'`.

Both contenders now believe they hold the exclusive single-owner lease simultaneously (reproduced deterministically via `fsModule.writeFile` splitting `open('wx')` and `write`).

## The Architectural Reality

- `ai/daemons/shared/fileLease.mjs` is the single shared file-lease owner for `heavyMaintenanceLeasePrimitives.mjs`, `authorityLease.mjs`, `drainLock.mjs`, `runtimeGenerationLease.mjs`, and `holdFileLease` (consolidated under `#72` / `#2083`).
- `ai/services/shared/atomicFileWrite.mjs` is already imported by `fileLease.mjs` and establishes the Brain convention for unique sibling scratch files (`${target}.${process.pid}.${randomUUID()}.tmp`) cleaned with `rm(..., {force: true})` in `finally` (avoiding `fsModule.unlink`, which `fileLease.spec.mjs:1129` intercepts to gate guarded lease unlinks).
- POSIX `link(scratch, target)` / `linkSync(scratch, target)` publishes a fully written sibling file at `target` in a single atomic kernel operation: it fails with `EEXIST` if `target` exists and **never** exposes a 0-byte or half-written inode at `target`.

## The Fix

1. **`ai/daemons/shared/fileLease.mjs`:**
   - Update `writeExclusiveGuardedLease` and `writeExclusiveGuardedLeaseSync` (and `acquireFileLease`'s exclusive write) to write the complete JSON payload into a unique same-directory scratch file (`${target}.${process.pid}.${crypto.randomUUID()}.tmp`, `flag: 'wx'`), atomically publish it via `fsModule.link(scratch, target)` / `fsModule.linkSync(scratch, target)`, and clean up the scratch file in `finally` via `rm`/`rmSync` (`{force: true}`, fallback `remove`/`removeSync`).
   - Preserve fallback to direct `writeFile(..., {flag: 'wx'})` / `writeFileSync(..., {flag: 'wx'})` only when an injected `fsModule` lacks `link`/`linkSync` or the filesystem returns `ENOTSUP`/`EOPNOTSUPP` (always propagating `EEXIST`).
   - Update `acquireFileLease`'s `pulse()` (line 377) to publish refreshed heartbeats via `writeFileAtomicSync` (preserving mode) when `fsImpl.renameSync` is available, closing the in-place truncation read window too.
2. **`test/playwright/unit/ai/daemons/shared/fileLease.spec.mjs`:**
   - Add deterministic regression coverage proving a contender racing an in-flight exclusive write (paused while writing the payload) never observes a 0-byte `malformed` inode, never triggers `acquired-after-malformed` split-brain, leaves zero `.tmp` scratch files behind, and converges to exactly one owner across both async and sync paths.
   - Update the `#2054` vanished-incumbent `fsImpl` test double (`fileLease.spec.mjs:231`) to intercept `linkSync` alongside `writeFileSync` so `#2054` coverage remains exact.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `acquireGuardedFileLease` / `acquireGuardedFileLeaseSync` (`ai/daemons/shared/fileLease.mjs`) | This ticket + `#2083` single-owner invariant | Write complete JSON to unique sibling `.tmp`, atomically publish via `link`/`linkSync` (`EEXIST` on contention), remove `.tmp` in `finally` | Direct `wx` write only if `fsModule.link`/`linkSync` is absent or returns `ENOTSUP`/`EOPNOTSUPP` | JSDoc `@summary` updated | `fileLease.spec.mjs` + `HeavyMaintenanceLeaseService.spec.mjs` |
| `acquireFileLease` & `pulse()` (`ai/daemons/shared/fileLease.mjs`) | This ticket + `#16230` single-owner invariant | Atomic `tmp + linkSync` exclusive create; `writeFileAtomicSync` heartbeat rewrite | Direct `writeFileSync` only if injected `fs` lacks `linkSync`/`renameSync` | JSDoc updated | `fileLease.spec.mjs` + `authorityLease.spec.mjs` |

## Decision Record impact

`none` — atomic publication bug fix inside the existing shared file-lease primitive; no ADR authority or `AiConfig` surface touched.

## Acceptance Criteria

- [ ] **AC-1:** `acquireGuardedFileLease`, `acquireGuardedFileLeaseSync`, and `acquireFileLease` publish complete lease payloads atomically via unique sibling temp file + `link`/`linkSync` (removing the temp file in `finally`) so a concurrent contender can never observe a 0-byte `malformed` lease during exclusive creation.
- [ ] **AC-2:** `acquireFileLease().pulse()` publishes heartbeat updates atomically (`writeFileAtomicSync`) without truncating the live lease file in place.
- [ ] **AC-3:** Deterministic regression tests in `fileLease.spec.mjs` prove zero split-brain (`acquired-after-malformed`) under paused in-flight writes and zero leaked `.tmp` files in the lease directory, while preserving `#2054` vanished-holder retry and read-only inspection contracts.
- [ ] **AC-4:** `fileLease.spec.mjs`, `HeavyMaintenanceLeaseService.spec.mjs`, `authorityLease.spec.mjs`, `lifecycleGuard.spec.mjs`, and `kbWriteGate.spec.mjs` pass, `ai:check-file-sizes` reports 0 violations (keeping `fileLease.mjs` under the 1,000-line target), and `agent-preflight` passes.

## Out of Scope

- Changing lease JSON payload schemas, TTL/staleness predicates, or `lifecycleGuard.mjs` directory-lock mechanics.
- Adding new files or touching `AiConfig`.

## Related

- Observed in CI run `48649747110` on `neomjs/neo-agent-brain#2254`
- Parent consolidation history: `#72`, `#2083`, `#2054`

Origin Session ID: 3a4c934c-d23c-4dc0-bcfc-3e451dbbd0ba
Retrieval Hint: "fileLease acquired-after-malformed wx zero-byte open write split-brain link HeavyMaintenanceLeaseService"

## Timeline

- 2026-12-10T21:34:47Z @neo-gemini-maryam cross-referenced by PR #2257

