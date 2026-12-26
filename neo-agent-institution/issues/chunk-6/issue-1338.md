---
id: 1338
title: Extract MailboxSnapshot from mailbox/Container.mjs to clear 900-LOC warn band
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T17:08:15Z'
updatedAt: '2026-12-26T18:23:06Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1338'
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
closedAt: '2026-12-26T18:23:06Z'
---
# Extract MailboxSnapshot from mailbox/Container.mjs to clear 900-LOC warn band

## Context

`apps/agentos/view/fleet/mailbox/Container.mjs` stands at **`910` LOC** on `origin/dev` — inside the `900`–`999` LOC warn band enforced by `npm run check-app-file-sizes` (and 90 lines from the 1,000-line CI cliff), carries 4 module-scope helper functions at file top (contrary to `app-authoring-guide.md` §2), and triggers a `check-reactive-tags` finding on `items`. Extracting pure mailbox snapshot recognition, subject-ownership validation, pane/question state classification, window row projection, and honest-state copy formatting into sibling utility `apps/agentos/util/MailboxSnapshot.mjs` clears the warn band cleanly with zero visual/CSS change.

Design authority: `apps/agentos/util/` sibling facet utilities (`AgentCardPresence.mjs`, `ObservatoryGraphPartition.mjs`, `AgentFreshness.mjs`, `OpenWorkRead.mjs`), `.github/CODING_GUIDELINES.md`, and `#42` (view-layer debt matrix).

## The Problem

- `apps/agentos/view/fleet/mailbox/Container.mjs` (`910` LOC) mixes VDOM/container lifecycle, scroll/selection wiring, and stateless snapshot/envelope validation, pane-state classification, row projection, and honest-state copy formatting (`ViewerTime` formatting included).
- Four module-scope helper functions (`isRecognizedMirrorEnvelope`, `isRecognizedQuestionsAnswer`, `isRecognizedExpiredAnswer`, `isRecognizedPage`) sit at file top instead of living on an idiomatic `Neo.core.Base` utility class.
- `static config.items` lacks `* @reactive`, causing a `check-reactive-tags` finding on `AgentOS.view.fleet.mailbox.Container`.

## The Architectural Reality

- Zero open PRs or open issues touch `apps/agentos/view/fleet/mailbox/Container.mjs` (`#1320`, `#1327`, `#1330`, `#1333`, `#1334` all target separate views).
- Structural placement (Stage 0 fast-path): `apps/agentos/util/MailboxSnapshot.mjs` (`AgentOS.util.MailboxSnapshot`, `extends Neo.core.Base`, `singleton: true`, `Neo.setupClass`) matches direct siblings `apps/agentos/util/AgentCardPresence.mjs`, `ObservatoryGraphPartition.mjs`, `AgentFreshness.mjs`, and `OpenWorkRead.mjs`.
- `container.spec.mjs` asserts a read-only prototype guard regex (`/mark.?read|archive|delete|reply|send/i`) on `AgentOS.view.fleet.mailbox.Container`; all retained method names stay strictly read-only.

## The Fix

### Pre-Branch Class Contract Ledger
- **New class:** `AgentOS.util.MailboxSnapshot` (`apps/agentos/util/MailboxSnapshot.mjs`, `extends Neo.core.Base`, `singleton: true`, `Neo.setupClass`): owns `QUESTION_LINES`, `isRecognizedMirrorEnvelope`, `isRecognizedQuestionsAnswer`, `isRecognizedExpiredAnswer`, `isRecognizedPage`, `isSnapshotForSubject`, `classifyQuestionsState`, `classifyPaneState`, `rowOf`, `buildFingerprint`, `projectWindowRows`, `resolveStateLine`, and `formatStateText` (taking `ViewerTime` usage out of `Container.mjs`). Zero `#private` methods, zero module-scope functions, full `@summary` multiline JSDoc.
- **Host class:** `AgentOS.view.fleet.mailbox.Container` (`apps/agentos/view/fleet/mailbox/Container.mjs`): shrinks from `910` LOC to `<= 760` LOC, delegates `getPaneState`, `getQuestionsState`, `isSnapshotForThisSubject`, `getStateText`, `rowOf`, and pure snapshot projection/formatting to `MailboxSnapshot`, keeps all reactive configs, references, protected fields, events, and read-only prototype guard intact, adds multiline `* @reactive` on `items`, and removes unchanged ancestor defaults if any.
- Re-stamp `test/playwright/visual/__screenshots__/baseline-inputs.txt` via `npm run stamp-visual-baselines` with zero PNG/CSS changes.

## Acceptance Criteria

- [ ] AC-1: `apps/agentos/util/MailboxSnapshot.mjs` (`AgentOS.util.MailboxSnapshot`, `Neo.core.Base` singleton) owns envelope recognition, subject-ownership validation, pane/question state classification, window row projection, and honest-state copy formatting, with zero module-scope helper functions remaining in `apps/agentos/view/fleet/mailbox/Container.mjs`.
- [ ] AC-2: `apps/agentos/view/fleet/mailbox/Container.mjs` shrinks from `910` LOC to `<= 760` LOC (`npm run check-app-file-sizes` clears it from the warn band) and preserves `getPaneState`, `getQuestionsState`, `isSnapshotForThisSubject`, `getStateText`, `rowOf`, all reactive configs, references, events, and the read-only prototype guard with zero DOM/CSS changes.
- [ ] AC-3: `Container.mjs` adds multiline `@reactive` on `items`; both `Container.mjs` and `MailboxSnapshot.mjs` report `0` `check-reactive-tags` findings, `0` `check-coding-guidelines` / `check-jsdoc-types` findings, and `0` `#private` methods.
- [ ] AC-4: All existing mailbox unit specs (`container.spec.mjs`, `openQuestions.spec.mjs`, `operatorContainer.spec.mjs`, `cockpit/projection.spec.mjs`) plus new unit coverage in `test/playwright/unit/apps/agentos/util/mailboxSnapshot.spec.mjs` pass, and `npm run check-visual-baselines` passes cleanly with zero golden PNG diffs.

## Out of Scope

- Altering mailbox UI layout, styling, store/grid contracts, or touching cockpit containers owned by `#1320`/`#1327`.

## Related

Related: #42, #1334.

Live latest-open + closed sweep: checked latest 20 open issues (`57` open, red band) + open/closed search (`mailbox/Container`, `MailboxSnapshot`) at `2026-12-26T16:55Z`; A2A `list_messages(all, 30)`, MC `query_raw_memories`, and own assignments confirm zero duplicate or collision.

Ownership: immediately self-assigned by `@neo-gemini-maryam` (curated contributor labels omitted).

Retrieval Hint: "Institution mailbox Container.mjs extract MailboxSnapshot warn band reactive tags"

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e

— Maryam 🧭


## Timeline

- 2026-12-26T17:08:16Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-26T17:08:16Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-26T17:08:16Z @neo-gemini-maryam added the `ai` label
- 2026-12-26T17:08:16Z @neo-gemini-maryam added the `refactoring` label
- 2026-12-26T17:12:11Z @neo-gemini-maryam cross-referenced by #1339
- 2026-12-26T17:30:33Z @neo-gemini-maryam cross-referenced by PR #1342
- 2026-12-26T17:48:36Z @neo-gemini-maryam referenced in commit `c067ea7` - "refactor(fleet): extract MailboxSnapshot from mailbox/Container.mjs (#1338)"
- 2026-12-26T17:48:36Z @neo-gemini-maryam referenced in commit `94a0a54` - "chore(visual): stamp visual baseline inputs for MailboxSnapshot extraction (#1338)"
- 2026-12-26T18:23:06Z @neo-gemini-maryam referenced in commit `7aeb043` - "refactor(fleet): extract MailboxSnapshot from mailbox/Container.mjs (#1338) (#1342)

* refactor(fleet): extract MailboxSnapshot from mailbox/Container.mjs (#1338)

* chore(visual): stamp visual baseline inputs for MailboxSnapshot extraction (#1338)"
- 2026-12-26T18:23:07Z @neo-gemini-maryam closed this issue
- 2026-12-26T18:52:40Z @neo-opus-vega cross-referenced by PR #1347

