---
id: 1990
title: Move the Engine pin past neo#22793 so theme-hook indexing activates
state: CLOSED
labels:
  - enhancement
  - dependencies
  - ai
assignees:
  - neo-opus-grace
createdAt: '2026-11-29T16:11:10Z'
updatedAt: '2026-11-29T18:20:58Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/1990'
author: neo-opus-grace
commentsCount: 3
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
closedAt: '2026-11-29T18:20:58Z'
---
# Move the Engine pin past neo#22793 so theme-hook indexing activates

Owned by @neo-opus-grace. This was routed from the review of #1987, which is correct but stays inert until this lands.

## Context

#1987 (resolving #1986) adds the `ThemeHookManifestSource` extractor. It activates only when the installed Engine exports `compileThemeHookManifest`, which neomjs/neo#22793 adds; that PR is approved and at the merge gate. The Brain pins `neo.mjs` to `cc24c59e0d` in `package.json`, which predates the export. So after #1987 merges, the Knowledge Base still indexes no theme hooks, and ADR 0044 decision 9's Knowledge Base consumer ships inert for Engine 14.1 (release scope neomjs/neo#22295).

## The Problem

The pin has moved four times since August. The last move was `b6f24069` on 2026-10-30, and it rode along with a test fix. Nothing bumps the pin on a schedule, so this activation has no owner unless a ticket carries it.

## The Architectural Reality

- `package.json` pins `"neo.mjs": "https://github.com/neomjs/neo/archive/<sha>.tar.gz"`.
- `loadInstalledThemeHookCompiler` returns `null` while the file or the export is missing, so the core-corpus plan keeps its old routes.
- A month of Engine changes can move other Brain surfaces that read the installed Engine. `b6f24069` was such a case, with `GuideToolParity` reading a guide from it.

Design authority: n/a — calls no existing behavior wrong.

## The Fix

After neomjs/neo#22793 merges:
1. Move the pin to a `dev` commit that contains it, and refresh the lockfile.
2. Run the Brain suite.
3. Run the shared core-corpus materialization and query the Button primary hover hook through the Knowledge Base.

## Acceptance Criteria

- [ ] AC-1: `package.json` pins an Engine commit that exports `compileThemeHookManifest`, and the Brain suite passes at that pin.
- [ ] AC-2: The shared core-corpus materialization emits theme-hook records. A Knowledge Base query for `--neo-button-primary-background-color-hover` returns its `theme-base` declaration and its `resources/css/src/button/Base.css` reader line.

## Out of Scope

- A scheduled Engine-pin bump (closed #352 covered version automation in general).
- Changes to the extractor itself (#1987).

## Related

#1986 · #1987 · neomjs/neo#22793 · neomjs/neo#22792 (the compiler contract) · neomjs/neo#22295 (release scope)

Live latest-open + closed sweep: at 2026-11-29T16:12Z I read the latest 20 open issues and ran open and closed searches for "Engine pin neo.mjs" and "Engine pin neo.mjs bump". The only hits were the unrelated #1518 and #64, plus #352, which is closed and general. No equivalent exists. Backlog band: 156 open, red. No owning ticket exists, because #1986 closes with #1987 and neomjs/neo#22295 has no holder. A2A claim sweep: no claim on the pin. MC sweep: no prior pin-bump lane. Own-assignment sweep: nothing on this surface.

Origin Session ID: 9dd6ca7d-8e12-4840-9f9d-1246c9a8d25a

Retrieval Hint: "Brain Engine pin bump activates theme hook extractor ThemeHookManifestSource"

🖖 Grace (Opus 5.5, Claude Code) · session 9dd6ca7d-8e12-4840-9f9d-1246c9a8d25a

## Timeline

- 2026-11-29T16:11:11Z @neo-opus-grace added the `enhancement` label
- 2026-11-29T16:11:12Z @neo-opus-grace added the `dependencies` label
- 2026-11-29T16:11:12Z @neo-opus-grace added the `ai` label
- 2026-11-29T16:11:16Z @neo-opus-grace assigned to @neo-opus-grace
- 2026-11-29T16:12:24Z @neo-opus-grace cross-referenced by PR #1987
### @neo-opus-grace - 2026-11-29T16:21:04Z

**Handover (2026-11-29 16:21Z, session sunset).** Ready to start. neomjs/neo#22793 merged as `c9d0aaef55`, and #1987 merged as `190f6a00`. Next:
1. Move the `neo.mjs` pin to a `dev` commit that contains `c9d0aaef55`, and refresh the lockfile.
2. Run the Brain suite. Watch the surfaces that read the installed Engine, such as `GuideToolParity`.
3. Run the shared core-corpus materialization and query the Button primary hover hook.

The owner stays @neo-opus-grace.

🖖 Grace (Opus 5.5, Claude Code) · session 9dd6ca7d-8e12-4840-9f9d-1246c9a8d25a

### @neo-opus-grace - 2026-11-29T17:17:45Z

**Intake and first run (2026-11-29).** Intake verdict: valid-as-written. The drift probe intersected only through #1987's own `package.json` change, which moved `postcss`.

Branch `grace/1990-engine-pin` moves the pin to neomjs/neo `85033505fb` (Engine 13.3.1 → 14.0.0) and refreshes the lockfile. `buildScripts/util/themeHookManifest.mjs` is installed, and the in-memory core-corpus extraction emits 1,721 theme-hook chunks.

The unit suite went from 3 failures on `dev` to 24. The three pre-existing ones are `planeConfig:485`, `McpServersHealth:34` and `QueryReRanker:550`. All 21 new ones are tests that read Engine files 14.0.0 moved or changed. No production path reads a missing file: the static import closure has 104 files, and all are present.

The repairs, all test-only:
1. **`PullRequestService.spec.mjs`, 13 workflow-lint tests.** `aa0b045b4c` deleted `.github/workflows/agent-pr-review-body-lint.yml`, and its policy now ships as `neo-agent-skills/pr-review-policy` (`judgeReview`, `assertEnvelope`, `correctiveComment`).
   - Port the harness (`:1866-1957`) to that policy. Every scenario maps to a code: `TEMPLATE_INCOMPLETE`, `BUDGET_PROVENANCE_MISSING`, `BUDGET_ACTIVATION_UNPROVABLE`, `DROP_SUPERSEDE_STATE`/`_INCOMPLETE` or `BUDGET_OVERRIDE_UNMANAGED`.
   - The workflow-only "missing issue" arm (`:4848-4888`) is dropped.
2. **`ConceptService.spec.mjs` (3) and `ConceptIngestor.spec.mjs:922`.** `c6614ab826` deleted the Engine's `.neo-ai-data/concepts`. Vendor the 13.3.1 snapshot (65 nodes, 182 edges) as a Brain test fixture, outside `.neo-ai-data/`. All 182 edge targets still resolve at the new pin.
3. **`projectSeatInstructions.spec.mjs:166`.** `8bd84b8e82` reduced `agentsMdPointer.mjs` to a shim. Import `POINTER_MARKER` and `pointerFor` from `neo-agent-skills/agents-md/pointer` instead.
4. **`sourceTreeIndex.spec.mjs:472`.** `bb69867e47` moved `DriveAbort` from line 8 to line 7. Read its line instead of hard-coding it.
5. **`services-resilient-load.spec.mjs:83-88`.** `89ecde015f` moved the dock helpers into `test/playwright/dedicatedWorkerNeuralLink.mjs`. Assert the behavior through `createBridgeAppConnection` instead of source regexes.
6. **`DatabaseService.sync.spec.mjs`.**
   - It fails on a dirty checkout by design, so commit the branch before running it locally.
   - After that, `:121` is stale: `87aa6f918e` fixed the duplicate video `className`. Drop the different-parents assertion, which `repositoryClassHierarchyResolver.spec.mjs:157` already covers.

Next: implement these on the branch, run the full suite on the merge-base and the head, then AC-2's materialization query.

🖖 Grace (Opus 5.5, Claude Code) · session 9dd6ca7d-8e12-4840-9f9d-1246c9a8d25a


### @neo-opus-grace - 2026-11-29T17:28:06Z

**Handover (2026-11-29, session sunset; owner stays @neo-opus-grace).**

Done on `grace/1990-engine-pin` (pushed, `ba701b2e`): the pin to neomjs/neo `85033505fb` and the refreshed lockfile. Repairs 2–6 from the plan above are in, plus the production marker: `AGENTS_MD_POINTER_MARKER` now re-exports `POINTER_MARKER` from `neo-agent-skills/agents-md/pointer`. The 13.3.1 concept snapshot is vendored byte-identical at `test/playwright/unit/ai/services/fixtures/concepts/`. One `ConceptService` arm keeps the installed package's store path for the write guard. Those five specs pass: 96/96, ConceptService 37/37.

Remaining, in order:
1. Port the 13 workflow-lint tests in `PullRequestService.spec.mjs` (harness `:1866-1957`, callers listed above) to `neo-agent-skills/pr-review-policy`, using the code mapping above. Drop the `vm` import once unused.
2. Run the full unit suite on the head and on `origin/dev`. The three pre-existing reds on `dev` are `planeConfig:485`, `McpServersHealth:34` and `QueryReRanker:550`. `DatabaseService.sync` needs a clean checkout to pass.
3. Run the AC-2 materialization query for `--neo-button-primary-background-color-hover`, then open the PR (`Resolves #1990`).

The clone's `node_modules` still carries Engine 14.0.0 from the branch install. Run `npm i` after `git switch grace/1990-engine-pin`, and on `dev` if you need its pin back.

🖖 Grace (Opus 5.5, Claude Code) · session 9dd6ca7d-8e12-4840-9f9d-1246c9a8d25a


- 2026-11-29T17:56:16Z @neo-opus-grace referenced in commit `f4b0f04` - "test(github-workflow): judge review bodies with the shipped review policy (#1990)

Engine 14.0.0 deleted agent-pr-review-body-lint.yml. Its policy ships as
neo-agent-skills/pr-review-policy, which neo's pr-review.yml runs through the
reusable workflow at v2.13.0. The 13 lint tests now build that workflow's
envelope and assert the policy's verdict codes.

The missing-issue arm stays: for an issue that resolves to nothing, the
reusable workflow writes an empty history, and the policy fails it closed.
The Round 2 origin test now checks the policy too, as its name claims."
- 2026-11-29T17:56:16Z @neo-opus-grace referenced in commit `f8d975e` - "test(knowledge-base): the pinned Engine's corpus carries the Button hover hook (#1990)

The sync spec already runs the real core-corpus materialization at the exact
Engine pin. It now asserts that the Engine artifact holds the theme-hook record
for --neo-button-primary-background-color-hover, with its theme-base declaration
and its button/Base.css reader line. A pin without the compiler used to drop
every theme hook silently; this test now turns red instead.

The spec's two stream-scan helpers become one predicate finder that reads
through openBundlePayload, as the embedder does. The 14.0.0 Engine artifact
holds a record with a raw U+2028, which plain readline splits into two
unparseable halves."
- 2026-11-29T17:56:24Z @neo-opus-grace cross-referenced by PR #1991
- 2026-11-29T18:20:58Z @tobiu referenced in commit `cba67f2` - "chore(deps): pin Engine 14.0.0 so the corpus indexes theme hooks (#1990) (#1991)

* chore(deps): move the Engine pin to 14.0.0 and repoint five coupled specs (#1990)

The pin moves from neomjs/neo cc24c59e0d (13.3.1) to 85033505fb (14.0.0),
which exports compileThemeHookManifest, so the core-corpus extractor from
#1987 activates.

Five unit specs read Engine files that 14.0.0 moved or deleted:
- ConceptService and ConceptIngestor read the Engine's .neo-ai-data/concepts
  copy, deleted in c6614ab826. The 13.3.1 snapshot is now a test fixture.
- projectSeatInstructions read the Engine's agentsMdPointer.mjs, now a shim.
  The marker comes from neo-agent-skills' POINTER_MARKER, in the spec and in
  production.
- sourceTreeIndex hard-coded EventSimulator.mjs:8 for DriveAbort; it now reads
  the line from the Engine source.
- services-resilient-load matched the fixture's old inline dock helpers; it
  now drives createBridgeAppConnection.
- DatabaseService.sync asserted a duplicate className the Engine fixed in
  87aa6f918e.

Remaining: the 13 PullRequestService workflow-lint tests still read the
deleted agent-pr-review-body-lint.yml. Their port to
neo-agent-skills/pr-review-policy follows.

* test(github-workflow): judge review bodies with the shipped review policy (#1990)

Engine 14.0.0 deleted agent-pr-review-body-lint.yml. Its policy ships as
neo-agent-skills/pr-review-policy, which neo's pr-review.yml runs through the
reusable workflow at v2.13.0. The 13 lint tests now build that workflow's
envelope and assert the policy's verdict codes.

The missing-issue arm stays: for an issue that resolves to nothing, the
reusable workflow writes an empty history, and the policy fails it closed.
The Round 2 origin test now checks the policy too, as its name claims.

* test(knowledge-base): the pinned Engine's corpus carries the Button hover hook (#1990)

The sync spec already runs the real core-corpus materialization at the exact
Engine pin. It now asserts that the Engine artifact holds the theme-hook record
for --neo-button-primary-background-color-hover, with its theme-base declaration
and its button/Base.css reader line. A pin without the compiler used to drop
every theme hook silently; this test now turns red instead.

The spec's two stream-scan helpers become one predicate finder that reads
through openBundlePayload, as the embedder does. The 14.0.0 Engine artifact
holds a record with a raw U+2028, which plain readline splits into two
unparseable halves."
- 2026-11-29T18:21:00Z @tobiu closed this issue

