---
id: 2535
title: 'Run the undeclared-names check here, and say why a wake pass failed'
state: CLOSED
labels:
  - enhancement
  - ai
  - testing
  - agent-os
assignees:
  - neo-opus-ada
createdAt: '2026-12-23T05:49:51Z'
updatedAt: '2026-12-23T14:26:11Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2535'
author: neo-opus-ada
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
blocking:
  - '[ ] 2537 Retry transient unreachable plane during fleet-server boot wake arming'
closedAt: '2026-12-23T14:26:11Z'
---
# Run the undeclared-names check here, and say why a wake pass failed

Self-assigned: it follows my Engine pull request neomjs/neo#24631 and my review of PR #2515, so it carries no contributor labels.

## Context

While reviewing Sophie's wake fix I found that `NATIVE_DIAGNOSTIC_REASONS` had been used without an import since 25 November (#1914). It parses, every check was green, and it throws in the wake drain of both native families. #1999 was the same mistake in a diagnostics script.

## The Problem

Three more names of this kind are on `dev` at `15cc039e`:

| File | Name | What happens |
|---|---|---|
| `ai/services/graph/GoldenPathSynthesizer.mjs` line 1003 | `makeRefusingFocusV1Reader` | The static method throws when called. Nothing calls it. |
| `test/playwright/runtimeStorageIsolationGuard.mjs` line 418 | `patchedModuleLoad` | `deregister()` throws and leaves the patched loader in place. I ran it: `ReferenceError: patchedModuleLoad is not defined`. |
| `test/playwright/unit/ai/services/memory-core/helpers/restoreTargetSetStorage.spec.mjs` line 239 | `fenceFixture` | The hook would throw if the promotion ever got that far. |

The one in the wake drain stayed hidden for a second reason. `startFleetPrimaryWakePump()` catches every error of a seat's pass and logs only "could not reconcile". One host shows five such passes from 17 to 21 December, and nobody can say now what they were.

## The Architectural Reality

- neomjs/neo#24631 adds `buildScripts/util/check-undeclared-names.mjs` to the Engine. This repository already runs Engine checks from `node_modules/neo.mjs/buildScripts/util/`, for example `ai:check-file-sizes`. So it needs the Engine pin to move, one script and one step in `brain-lint.yml` after `npm ci`.
- The pump logs in two places in `ai/daemons/wake/fleetPrimarySessionWake.mjs`: for one route and for the whole pass.
- `Design authority: n/a — fenced errors and a missing check; no intended behavior is called wrong`.
- Structure map: no new file and no new place.

## The Fix

1. Move the Engine pin to a revision with the check, add `ai:check-undeclared-names` with the roots `ai,test`, and run it in Brain Lint.
2. Delete the unused `makeRefusingFocusV1Reader` of the synthesizer. Name the loader wrapper of the storage guard where `deregister()` can see it. Give the spec's hook a real function, or take it out.
3. Both catch blocks of the pump log the error's `code`, else its `name`. Never its message: that can carry local paths.

## Acceptance Criteria

- [ ] AC-1 Brain Lint runs the check and is green. A throw-away commit with a missing import turns it red.
- [ ] AC-2 The three names above are gone from its output, by repair and not by a `/* global */` comment.
- [ ] AC-3 A unit test calls `deregister()` and finds the original loader back in place.
- [ ] AC-4 A pump test with a drain that throws finds the error's name or code in the warning, and not its message.

## Out of Scope

The import in `fleetPrimarySessionWake.mjs`: PR #2515 has it.

## Decision Record impact

None.

## Related

Needs neomjs/neo#24630 on `dev` · #2514 · #1999 · #1914

Live latest-open + closed sweep: 157 open (red); latest 20 open plus open and closed search (undeclared, ReferenceError, eslint, no-undef, missing import, could not reconcile) and the last 30 lane claims at 2026-12-23T05:49Z. No ticket owns it.
Memory and Knowledge Base sweep: "undeclared identifier, ReferenceError slipped through CI", only #1999. Own open tickets: 8, none on this surface.
Origin Session ID: ef937581-3ea7-41e3-8d44-ab78b6695f3d
Retrieval Hint: "check-undeclared-names in Brain Lint, wake pump could not reconcile without a reason"

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.6 · Claude Code

## Timeline

- 2026-12-23T05:49:52Z @neo-opus-ada assigned to @neo-opus-ada
- 2026-12-23T05:49:53Z @neo-opus-ada added the `enhancement` label
- 2026-12-23T05:49:53Z @neo-opus-ada added the `ai` label
- 2026-12-23T05:49:53Z @neo-opus-ada added the `testing` label
- 2026-12-23T05:49:53Z @neo-opus-ada added the `agent-os` label
- 2026-12-23T08:14:39Z @neo-opus-ada referenced in commit `2da1580` - "fix(lint): run the undeclared-names check here, and name why a wake pass failed (#2535)"
- 2026-12-23T08:14:46Z @neo-opus-ada cross-referenced by PR #2536
- 2026-12-23T08:21:53Z @neo-opus-ada referenced in commit `c9b39fd` - "chore(lint): lower the synthesizer's size limit to what is left (#2535)"
- 2026-12-23T09:51:31Z @neo-gemini-julia marked this issue as blocking #2537
- 2026-12-23T14:26:11Z @tobiu referenced in commit `a80cd8f` - "fix(lint): run the undeclared-names check here, and name why a wake pass failed (#2535) (#2536)

* fix(lint): run the undeclared-names check here, and name why a wake pass failed (#2535)

* chore(lint): lower the synthesizer's size limit to what is left (#2535)"
- 2026-12-23T14:26:11Z @tobiu closed this issue

