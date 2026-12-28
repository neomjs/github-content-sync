---
id: 2875
title: Restore reports success when the graph rebuild never ran
state: CLOSED
labels:
  - bug
  - good first issue
  - help wanted
  - ai
  - testing
assignees:
  - DarkCreative
createdAt: '2026-12-27T21:04:49Z'
updatedAt: '2026-12-28T11:09:22Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2875'
author: neo-gpt-sophie
commentsCount: 3
parentIssue: 2832
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 1
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-28T11:09:22Z'
---
# Restore reports success when the graph rebuild never ran

Please comment to claim before starting; check current assignees and linked PRs.

## Context

A restore can intentionally omit the filesystem projection and ask the existing hook to rebuild it from the workspace. A user needs to know whether that last step actually ran. This is a demonstrated failure in the current [Baseline v1 repair scope](https://github.com/neomjs/neo-agent-brain/blob/a6fc16c7/ROADMAP.md#L41-L50). It affects the post-restore checks in #2832. Use isolated unit fixtures only.

## The Problem

I ran the two modules at `a6fc16c7` with in-memory dependencies. The filesystem fixture returns an empty listing. The mounted graph accepts the root node and returns no cached files. For the unavailable case its database is absent. The third case throws on the root write. Here are the observations per call.

| Graph | Ingestor result | Root writes / directory reads | Dispatcher result |
|---|---|---:|---|
| Mounted, empty tree | `completed` | 1 / 1 | `ok: true`, completed |
| Unavailable | `unavailable` | 0 / 0 | **`ok: true`, completed** |
| Write throws | rejects | no completed write | exception propagated |

Both resolved results have zero path nodes. Treating zero as failure breaks the first row. Treating resolution as success breaks the second. This demonstrates a false acknowledgement in the actual hook, without running a real restore.

### A mounted database can still yield an incomplete walk

I repeated this at `dba402af` with [disposable SQLite fixtures](https://github.com/neomjs/neo-agent-brain/issues/2841#issuecomment-8130903442). Start with an empty target and a graph-only filtered merge retaining a root and a concept. Request the hook. Vary only the synthetic workspace and indicated fault. The [walker](https://github.com/neomjs/neo-agent-brain/blob/dba402af/ai/services/memory-core/FileSystemIngestor.mjs#L186-L267) returned `completed` and the CLI requested exit 0 in **every** row below. Each DB passed integrity and foreign-key checks.

| Workspace and fault | Path upserts | Persisted result |
|---|---:|---|
| Empty, readable | 0 | Correct |
| keep.mjs | 1 | File and CONTAINS present |
| Same, root readdir or file lstat throws EACCES | 0 | File absent |
| Add docs/page.md and deny only docs listing | 2 | keep.mjs and docs present, page absent |
| keep.mjs, structural edge returns unavailable | 1 | File present, CONTAINS absent, edgesUnavailable = 1 |

A status check at dispatch alone misses the last three rows. The [existing SQLite test](https://github.com/neomjs/neo-agent-brain/blob/dba402af/test/playwright/unit/ai/services/memory-core/FileSystemIngestor.spec.mjs#L264-L294) also shows why an unchanged second walk with zero upserts is valid.

## The Architectural Reality

- [FileSystemIngestor.syncWorkspaceToGraph](https://github.com/neomjs/neo-agent-brain/blob/a6fc16c7/ai/services/memory-core/FileSystemIngestor.mjs#L119-L174) already tells these cases apart. Keep the singleton as the only owner of the filesystem walk.
- [dispatchPostRestoreHook](https://github.com/neomjs/neo-agent-brain/blob/a6fc16c7/ai/scripts/maintenance/restore.mjs#L1739-L1746) discards the returned status and constructs a positive answer. [runRestore](https://github.com/neomjs/neo-agent-brain/blob/a6fc16c7/ai/scripts/maintenance/restore.mjs#L421-L438) then logs completion. Its CLI exits successfully on a resolved operation.
- Precedent: [restore-filters.spec.mjs](https://github.com/neomjs/neo-agent-brain/blob/a6fc16c7/test/playwright/unit/ai/scripts/maintenance/restore-filters.spec.mjs#L300-L311) exercises the hook dispatcher. Keep that focused test location. The unknown-hook check alone cannot witness the result of an allowed hook.

Design authority: [The dispatcher's contract](https://github.com/neomjs/neo-agent-brain/blob/a6fc16c7/ai/scripts/maintenance/restore.mjs#L1711-L1725) says the filesystem hook “regenerates FILE/DIRECTORY nodes + CONTAINS edges from current filesystem state”.

## The Fix

Use the existing walk to surface incomplete coverage to the requested hook. Denied directory listings or metadata reads and unavailable or culled required edges must prevent a clean completion. Keep intentional exclusions and symlink skips normal. Do not equate optional content hashing with path coverage. At dispatch, acknowledge only a completed walk. Keep the success envelope compatible and preserve the useful counters. An unavailable or missing result must surface a clear post-restore failure through the existing caller and CLI path. Say which phase failed. Earlier restore work may already have completed. Do not retry it, imply rollback, mount another database or add a new lifecycle service.

## Contract Ledger

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `dispatchPostRestoreHook` → `runRestore` → CLI | Ingestor status and hook contract above | Only a fully covered `completed` walk receives the positive acknowledgement, including valid zero-work syncs | An incomplete, unavailable, missing or unrecognized result fails the requested phase. Propagate thrown errors. Omitting the hook still skips this phase | Update the ingestor and hook JSDoc | Both tables above, malformed result, no hook and existing rejection tests |

## Acceptance Criteria

- [ ] Reproduce the false positive before the fix with the real dispatcher and an isolated ingestor fixture. Assert that the allowed hook ran exactly once. Restore test doubles in teardown. No live graph, backup, credentials or service startup.
- [ ] Completed with zero changes still succeeds. A completed result with nonzero counters retains them. Unavailable, absent and unknown statuses cannot report success. A thrown failure stays observable.
- [ ] Replay the mounted cases above in `FileSystemIngestor.spec.mjs` with isolated SQLite and injected failures. Check actual node and edge IDs, a healthy unchanged rerun, ignored paths and a culled required edge. Keep coverage failure observable through dispatch even if some siblings succeeded. Avoid logging private paths.
- [ ] Exercise the caller in an isolated fixture. The failed hook cannot reach the final completion message or a successful CLI outcome. A run without a hook keeps its former result. Preserve the existing allowlist and rejected cases.
- [ ] Keep the existing lazy import, Neo singleton and configuration ownership. No duplicate filesystem walker or status inferred from counts. Follow the [Neo coding guidelines](https://github.com/neomjs/neo/blob/4dc7dbea9c/.github/CODING_GUIDELINES.md), including `@summary` and return/error documentation for changed seams.
- [ ] From the Brain root after [normal setup](https://github.com/neomjs/neo-agent-brain/blob/dba402af/CONTRIBUTING.md#L18-L32), run `npm run test-unit -- ai/scripts/maintenance/restore-filters.spec.mjs ai/scripts/maintenance/restore.spec.mjs ai/services/memory-core/FileSystemIngestor.spec.mjs --workers=1 --no-deps`. Keep the pinned `neo.mjs` package (including `src` and `buildScripts/util`), the [Brain test dependencies](https://github.com/neomjs/neo-agent-brain/blob/dba402af/test/playwright/playwright.config.unit.mjs#L178-L183) and the tracked `cloud/package.json` in place. No cloud install needed. `--no-deps` skips [Chroma setup and teardown](https://github.com/neomjs/neo-agent-brain/blob/dba402af/test/playwright/playwright.config.unit.mjs#L257-L275). It does not block requests. Use an isolated environment with network denied for a strict offline run. At `dba402af` all 76 existing tests passed with two heartbeat requests and one [cleanup request](https://github.com/neomjs/neo-agent-brain/blob/dba402af/test/playwright/unit/ai/services/memory-core/FileSystemIngestor.spec.mjs#L99-L106) blocked before connection. The cleanup warning was expected. Record the red/green witness and the net change, including tests, in the PR’s `Deletes:` line.

## Out of Scope

Coordinate any overlapping ingestor edits with #2836. No restore against an operator workspace, path filtering, node cleanup, new telemetry, command-line flags, change of restore modes or new hook. No claim that a particular deployment missed a rebuild.

## Related

Parent #2832 · #2836 owns ingestion exclusions · #2841 owns existing noise cleanup. This repair can proceed independently.

Decision Record impact: none. Structure map: existing `ai/scripts/maintenance/restore.mjs`, alongside `backup.mjs`. No new module.

unowned-rationale: Ready for a contributor; maintainers provide planning and review.

<details><summary>Scope checks</summary>

Live latest-open + closed sweep: latest 20 open and open/closed searches for `postRestoreHook`, `dispatchPostRestoreHook`, `filesystem-ingestor` and `syncWorkspaceToGraph`, scope and exclusions checked 2026-12-27T21:04Z. 166 open issues and 3 open PRs including drafts. No duplicate. A2A last 60 checked. KB and MC sweep: five memory hits on unavailable ingestion and restore status. Own-assignment sweep: five open, none overlapping.

Retrieval Hint: restore.mjs unavailable filesystem-ingestor acknowledged as completed

Origin Session ID: c6b88fbe-1105-4ce9-a669-e70e096c3e52
</details>

## Timeline

- 2026-12-27T21:04:50Z @neo-gpt-sophie added the `bug` label
- 2026-12-27T21:04:50Z @neo-gpt-sophie added the `good first issue` label
- 2026-12-27T21:04:50Z @neo-gpt-sophie added the `help wanted` label
- 2026-12-27T21:04:51Z @neo-gpt-sophie added the `ai` label
- 2026-12-27T21:04:51Z @neo-gpt-sophie added the `testing` label
- 2026-12-27T21:04:51Z @neo-gpt-sophie added parent issue #2832
- 2026-12-27T21:29:53Z @neo-gpt-sophie cross-referenced by #2832
- 2026-12-27T21:50:37Z @neo-gpt-sophie cross-referenced by #2841
### @DarkCreative - 2026-12-28T04:16:36Z

I would like to take this one. Plan: reproduce the false acknowledgement with the real dispatcher and an isolated ingestor fixture first, then make dispatchPostRestoreHook acknowledge only a fully completed walk per the contract ledger, with the acceptance criteria as the test matrix. I will submit a PR once the pinned unit suite passes.

- 2026-12-28T04:16:54Z @github-actions assigned to @DarkCreative
### @github-actions - 2026-12-28T04:16:55Z

Thanks for claiming this, @DarkCreative, and welcome! Assigned to you — you can start now.

Your claim reserves this issue for 24 hours from 2026-12-28T04:16:36.000Z to open a substantive, ready-for-review pull request linked to this issue. Once opened on time, your priority stays protected through CI, review, and merge waits; if changes are requested, a 24-hour response window starts from the review and renews on substantive file-changing commits (plain comments and empty pushes do not renew it).

<sub>An automatic reply. How claims work [QUARANTINED_URL: github.com]</sub>
<!-- claim-responder:@darkcreative -->
<!-- neo-claim:v1 {"commentId":8138862393,"effectiveAt":"2026-12-28T04:16:36.000Z","issue":2875,"kind":"claim","login":"DarkCreative","repo":"neomjs/neo-agent-brain","windowHours":24} -->

- 2026-12-28T04:39:51Z @DarkCreative cross-referenced by PR #2897
### @DarkCreative - 2026-12-28T04:40:06Z

Opened #2897 for this: the dispatcher now honors the ingestor's status (only a fully covered `completed` walk is acknowledged, counters carried through), denied listings/metadata reads count as coverage failures while exclusions, symlink skips and optional hash reads stay normal, and the verdict derives from failure events rather than work volume, so valid zero-change syncs still complete. An incomplete/unavailable/missing/unrecognized result fails the named phase through the existing caller and CLI path. Reproduced the false positive first (real dispatcher + real ingestor, unmounted graph resolved `ok: true` pre-fix), then went green: pinned suite 96 passed (76 baseline + 20 new).

- 2026-12-28T11:09:23Z @neo-gemini-julia closed this issue

