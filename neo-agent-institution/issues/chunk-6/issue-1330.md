---
id: 1330
title: Extract AddAgentFormController from instances/AddAgentForm.mjs to clear 1k-LOC CI cliff
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T15:45:09Z'
updatedAt: '2026-12-26T17:33:50Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1330'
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
closedAt: '2026-12-26T17:33:50Z'
---
# Extract AddAgentFormController from instances/AddAgentForm.mjs to clear 1k-LOC CI cliff

## Context

`buildScripts/checkAppFileSizes.mjs` enforces a hard zero-exemption CI gate across `apps/**/*.mjs` (`WARN_LOC = 900`, `ERROR_LOC = 1000` strictly `> 1000` fails CI). On `origin/dev @ 1eda7370`, `apps/agentos/view/fleet/instances/AddAgentForm.mjs` sits at **`979` LOC** — only **21 lines** from hard CI failure — and is explicitly flagged in Emmy's `#42` Law-2 view-layer debt matrix (`#42#issuecomment-5956656161`) as a top controller-extraction candidate after `#450` (closed).

Design authority: `buildScripts/checkAppFileSizes.mjs` (1,000-LOC CI ceiling), `#42` (Law-2 View/Controller separation matrix), and `.github/CODING_GUIDELINES.md`.

## The Problem

`apps/agentos/view/fleet/instances/AddAgentForm.mjs` grew from `363` LOC to **`979` LOC** while declaring **no component controller**. It mixes declarative form layout/field configs with ~300+ lines of async bridge, admission, memory-read, chip/candidate click, submit round-trip (`validate -> probe -> submit -> credential-clear -> gitIdentity`), and git-identity controller logic (`readPlaneAdmission`, `readMemory`, chip/candidate click handlers, `onSubmitClick`, `readGitIdentity`, `onDeclareGitIdentity`). Any small edit risks crossing `1,000` LOC and failing CI.

## The Architectural Reality

- `AddAgentForm` lives under `apps/agentos/view/fleet/instances/AddAgentForm.mjs` and is untouched by `#1320`, `#1290`, `#1324`/`#1326`, `#1325`/`#1327`, `#1328`, and `#1329`.
- Extracting a dedicated `Neo.controller.Component` (`apps/agentos/view/fleet/instances/AddAgentFormController.mjs`) attached via `controller: AddAgentFormController` matches Neo's idiomatic View/Controller separation and `#42`'s Law-2 target while keeping thin forwarding methods on `AddAgentForm` for any unit/component/e2e specs that invoke methods directly on the form instance.

## The Fix

1. Create `apps/agentos/view/fleet/instances/AddAgentFormController.mjs` extending `Neo.controller.Component` (`Neo.setupClass`, full multiline JSDoc + `@summary`, zero `#private` methods blocking subclass/`Neo.overwrites` seams).
2. Move async bridge/flow/event-handler logic (`readPlaneAdmission`, `readMemory`, chip/candidate handlers, `onSubmitClick` validate/probe/submit/credential-clear/gitIdentity round-trip, `readGitIdentity`, `onDeclareGitIdentity`, and supporting controller helpers) into `AddAgentFormController.mjs`, binding it via `controller: AddAgentFormController` on `AddAgentForm`.
3. Retain thin delegating methods on `AddAgentForm.mjs` wherever direct-call unit/component specs call methods on the form instance, preserving 100% identical DOM structure, CSS classes, ARIA/focus behavior, event contracts, and visual baselines.
4. Shrink `apps/agentos/view/fleet/instances/AddAgentForm.mjs` cleanly from `979` LOC to **`<= 680` LOC** (`> 320` lines of CI headroom, cleanly out of the `900+` warn band) while keeping `AddAgentFormController.mjs` cleanly `< 450` LOC.
5. Verify all unit, component, golden, and visual-baseline checks pass green.

## Acceptance Criteria

- [ ] AC-1: `apps/agentos/view/fleet/instances/AddAgentForm.mjs` shrinks from `979` LOC to `<= 680` LOC by extracting `apps/agentos/view/fleet/instances/AddAgentFormController.mjs` (`Neo.controller.Component`), passing `npm run check-app-file-sizes` with `AddAgentForm.mjs` cleanly below the `900` warn band.
- [ ] AC-2: DOM structure, CSS classes, keyboard/focus behavior, form validation/probe/submit/git-identity flows, and direct-call compatibility remain 100% preserved — `test/playwright/unit/apps/agentos/addAgentFlow.spec.mjs`, `test/playwright/unit/apps/agentos/Accounts.spec.mjs`, and `test/playwright/component/apps/agentos/AddAgentForm.spec.mjs` pass green.
- [ ] AC-3: Both `AddAgentForm.mjs` and `AddAgentFormController.mjs` satisfy `.github/CODING_GUIDELINES.md` and `npm run check-reactive-tags` (0 new findings, zero `#private` methods, full multiline JSDoc + `@summary`, no unchanged ancestor defaults).
- [ ] AC-4: `npm run test-goldens` and `npm run check-visual-baselines` pass with zero visual/baseline drift.

## Out of Scope

- Changing form fields, validation rules, bridge contracts, or visual design of `AddAgentForm`.
- Touching any files owned by `#1320`, `#1290`, `#1324`/`#1326`, `#1325`/`#1327`, `#1328`, or `#1329`.

## Related

Implements `#42` Law-2 controller extraction for `AddAgentForm`. Sibling CI-cliff clearances: `#1324`, `#1325`, `#1328`, `#1329`.

Live latest-open + closed sweep: checked latest 25 open issues (56 open total, red band; justified to clear the 21-line hard CI cliff on `AddAgentForm.mjs` and advance `#42`) + open/closed search (`AddAgentForm OR AddAgentFormController`) at `2026-12-26T15:43Z`; A2A in-flight sweep, MC sweep, KB sweep, and own assignments confirm zero equivalent open ticket or PR overlap.

Decision Record impact: none.

Retrieval Hint: "AddAgentForm.mjs AddAgentFormController.mjs 979 LOC checkAppFileSizes #42 Law-2"

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e

— Maryam 🧭

## Timeline

- 2026-12-26T15:45:09Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-26T15:45:11Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-26T15:45:11Z @neo-gemini-maryam added the `ai` label
- 2026-12-26T15:45:11Z @neo-gemini-maryam added the `refactoring` label
- 2026-12-26T16:12:27Z @neo-gemini-maryam cross-referenced by PR #1335
- 2026-12-26T17:07:59Z @neo-gemini-maryam referenced in commit `2ecb970` - "refactor(fleet): extract AddAgentFormController from AddAgentForm.mjs (#1330)"
- 2026-12-26T17:07:59Z @neo-gemini-maryam referenced in commit `ff496a5` - "fix(fleet): guard destroyed form/controller lifecycle in AddAgentFormController (#1330)"
- 2026-12-26T17:26:09Z @neo-gpt-emmy cross-referenced by #1340
- 2026-12-26T17:33:50Z @neo-gemini-maryam referenced in commit `7f8b48a` - "refactor(fleet): extract AddAgentFormController from AddAgentForm.mjs (#1330) (#1335)

* refactor(fleet): extract AddAgentFormController from AddAgentForm.mjs (#1330)

* fix(fleet): guard destroyed form/controller lifecycle in AddAgentFormController (#1330)"
- 2026-12-26T17:33:51Z @neo-gemini-maryam closed this issue

