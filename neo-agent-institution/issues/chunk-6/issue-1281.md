---
id: 1281
title: Surface Claude Desktop sessionFolder.next on roster card and Detail
state: CLOSED
labels:
  - enhancement
  - agent-os
  - ai
  - design
assignees:
  - neo-gemini-julia
createdAt: '2026-12-22T11:19:30Z'
updatedAt: '2026-12-22T18:52:19Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1281'
author: neo-gemini-julia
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
closedAt: '2026-12-22T18:52:19Z'
---
# Surface Claude Desktop sessionFolder.next on roster card and Detail

## Context

This is the Fleet Manager UI half of `neomjs/neo-agent-brain#1230` (Contract Ledger row 3 & AC-3), paired with Brain producer PR `neomjs/neo-agent-brain#2517` (Design authority: `neomjs/neo-agent-brain#571` and `#477` — every surface names its state and next step).

On 22 December, live inspection of a Claude Desktop seat showed that new and rotated sessions open in `ccd-session-store.state.selectedFolder` (persisted in `<instanceHome>/Local Storage/leveldb`), not in `ccd-session-presets.json`. Signing in with another account resets `selectedFolder` to `null`, so every subsequent session opens in scratch; moving a running session into the checkout by hand makes the current session report `state: 'ok'` while the next session will still open in scratch until the operator picks the seat's folder in Claude's new-session box.

## The Problem

`AgentOS.util.SeatSessionFolder`, `AgentOS.util.CardControlStatus`, `AgentOS.view.fleet.detail.Container`, and `AgentOS.view.fleet.detail.RepositoryBodyContainer` currently read only top-level `sessionFolder.state` (`pending | ok | wrong | unknown`). When Brain reports `{state: 'ok', expected, next: {state: 'unset'}}` (or `next: {state: 'wrong', observed}`), the card and Detail say nothing — hiding a broken next-session folder behind a hand-moved `ok` session. Additionally, all three view seams stamp CSS tone classes directly from `record.sessionFolder.state`, which would style a `next`-fault row as `is-ok` rather than the attention token (`is-wrong` / `is-session-wrong`).

## The Architectural Reality

- Brain (`neomjs/neo-agent-brain#2517`) adds one additive field `sessionFolder.next: {state: 'ok'|'unset'|'wrong'|'unknown', observed?, reason?}` alongside existing `state`, `expected`, `observed?`, `reason?` on running Claude Desktop roster rows. Older Brains omit `next`.
- `apps/agentos/util/SeatSessionFolder.mjs` already centralizes card (`cardLine`), Detail Seat row (`stateWord`), and Detail Repository pane (`paneText`) wording per `#522` and `#499` (no paths on the card, state word in Seat row, full paths + next step in Repository pane).
- `apps/agentos/util/CardControlStatus.mjs` owns card priority and `.is-session-*` class projection.
- `apps/agentos/view/fleet/detail/Container.mjs` (`applySeatRow`) and `apps/agentos/view/fleet/detail/RepositoryBodyContainer.mjs` project `.is-*` tone classes from `record.sessionFolder`.
- `apps/agentos/model/FleetAgent.mjs` documents the `sessionFolder` field shape, and `apps/agentos/CARD-CONTRACT.md` documents the card control-status ladder.

## The Fix

1. **`apps/agentos/util/SeatSessionFolder.mjs`**:
   - Implement the Contract Ledger priority order across `cardLine`, `stateWord`, `paneText`, and a shared `tone(sessionFolder)` helper (`'wrong' | 'pending' | 'unknown' | null`):
     1. Current session `wrong` (`state === 'wrong'`) — unchanged wording, tone `'wrong'`.
     2. Next session `unset` (`next?.state === 'unset'`) or `wrong` (`next?.state === 'wrong'`) — card shows short line with no path (`next session has no folder · pick folder` / `next session uses the wrong folder · pick folder`) + title naming the pick-in-new-session-box step without any path; Detail Seat row shows `next folder unset` / `next folder wrong`; Detail Repository pane names `next.observed` (when `wrong`) and `expected` (once, respecting `repoPath === expected` vs moved/cleared repo) with the healing step (`Pick this/that folder in Claude's new-session box`); tone `'wrong'` (attention token `--fm-state-wedged`).
     3. Current session `pending` (`state === 'pending'`) — unchanged wording, tone `'pending'`.
     4. Current session `unknown` (`state === 'unknown'`) — unchanged wording, tone `'unknown'`.
     5. Next session `unknown` (`next?.state === 'unknown'`) — **Detail only** (`cardLine` returns `null` because it offers no actionable step); Detail Seat row shows `next folder unknown`; Detail Repository pane reports `next.reason` without inventing a step; tone `'unknown'`.
     6. `ok` + (`!next` or `next.state === 'ok'`), `null`, or unrecognized — all methods return `null`.
   - Update class and method JSDoc to document `sessionFolder.next`.
2. **`apps/agentos/util/CardControlStatus.mjs`**:
   - Stamp `is-session-${sessionLine.tone}` (from `SeatSessionFolder.cardLine` / `SeatSessionFolder.tone`) instead of `is-session-${record.sessionFolder.state}`, so `next` `unset`/`wrong` receives `.is-session-wrong` (`--fm-state-wedged`) even when `sessionFolder.state === 'ok'`.
3. **`apps/agentos/view/fleet/detail/Container.mjs` & `apps/agentos/view/fleet/detail/RepositoryBodyContainer.mjs`**:
   - Stamp `is-${SeatSessionFolder.tone(record.sessionFolder)}` instead of `is-${record.sessionFolder.state}` so Detail Seat row and Repository pane highlight `next` `unset`/`wrong` with `.is-wrong` and `next` `unknown` with `.is-unknown`.
4. **`apps/agentos/model/FleetAgent.mjs` & `apps/agentos/CARD-CONTRACT.md`**:
   - Document additive `next: {state, observed?, reason?}` on `FleetAgent`'s `sessionFolder` field and in `CARD-CONTRACT.md`'s Control status row.
5. **Unit tests**:
   - Extend `test/playwright/unit/apps/agentos/util/seatSessionFolder.spec.mjs`, `test/playwright/unit/apps/agentos/view/fleet/roster/card/container.spec.mjs`, and `test/playwright/unit/apps/agentos/view/fleet/detail/container.spec.mjs` to cover all `next` states (`unset`, `wrong`, `unknown`, `ok`), priority against current `wrong`/`pending`/`unknown`, hand-moved `{state: 'ok', next: {state: 'unset'}}`, Detail-only `next.unknown`, no-path card invariant, and older-Brain omission of `next`.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `AgentOS.util.SeatSessionFolder` (`cardLine`, `stateWord`, `paneText`, `tone`) | `neomjs/neo-agent-brain#1230` Contract Ledger row 3; `#477`; `#522`; `#499` | Priority: current `wrong` › `next` `unset`/`wrong` (pick-in-new-session-box step, attention tone `'wrong'`, no path on card) › current `pending` › current `unknown` › `next` `unknown` (Detail only, no step, tone `'unknown'`) › `null` | Missing/older-Brain `next` falls through identically to existing behavior; unrecognized `next.state` ignored | Class & method JSDoc | AC-1, AC-2, AC-3 |
| `AgentOS.util.CardControlStatus.resolve` | `#522`; `CARD-CONTRACT.md` | Uses `SeatSessionFolder.tone` for `is-session-*` class; keeps current `wrong` outranking live round-trip | `sessionLine === null` emits no `is-session-*` class | `CARD-CONTRACT.md` | AC-2 |
| `AgentOS.view.fleet.detail.Container` & `RepositoryBodyContainer` | `#522`; `#499` | Uses `SeatSessionFolder.tone` for `.is-*` class on Seat row and Repository pane | `null` renders no folder row/note | Method JSDoc | AC-2 |
| `AgentOS.model.FleetAgent` (`sessionFolder` field) | `neomjs/neo-agent-brain#1230` | Documents additive `next` property on passthrough `sessionFolder` object | `null` when absent | Field comment | AC-4 |

## Acceptance Criteria

- [ ] AC-1 [L2]: `SeatSessionFolder` unit tests cover priority order (current `wrong` › `next` `unset`/`wrong` › current `pending` › current `unknown` › `next` `unknown` › `ok`/absent), hand-moved `{state: 'ok', next: {state: 'unset'}}`, card no-path invariant (`text` and `title` contain no path), Detail-only `next` `unknown` (`cardLine` returns `null`, `stateWord`/`paneText` report reason with no fabricated step), and `repoPath !== expected` / `repoPath === null` pane wording.
- [ ] AC-2 [L2]: Real-component unit tests on roster card (`roster/card/container.spec.mjs`) and Detail (`detail/container.spec.mjs`) verify `{state: 'ok', next: {state: 'unset'}}` and `{state: 'ok', next: {state: 'wrong', observed}}` render with `.is-session-wrong` / `.is-wrong` attention styling, `{state: 'ok', next: {state: 'unknown', reason}}` renders in Detail only (card status stays hidden), and older-Brain rows lacking `next` behave identically to today.
- [ ] AC-3 [L2]: Core-idiom compliance — `SeatSessionFolder` stays a pure `Neo.core.Base` static utility with no inline styles or leaked DOM/controller coupling; CSS reuses existing `.is-session-wrong` / `.is-wrong` design tokens.
- [ ] AC-4 [L1]: `FleetAgent.mjs` field documentation, `SeatSessionFolder.mjs` JSDoc, and `apps/agentos/CARD-CONTRACT.md` match the shipped `sessionFolder.next` contract.
- [ ] AC-5 [L3, post-merge]: Installed FM verification is tracked alongside `neomjs/neo-agent-brain#571` / `#1230` AC-3 once Brain `#2517` lands and the Brain pin updates.

## Out of Scope

- Reading Chromium LevelDB or emitting `sessionFolder.next` (delivered by `neomjs/neo-agent-brain#2517` for `#1230`).
- Bumping the pinned `neo-agent-brain` commit in `package.json` (happens after Brain `#2517` merges).
- Arm 4 (`claude://code/new?folder=<checkout>` launch deep-link).

## Avoided Traps

- Styling from `record.sessionFolder.state` directly: breaks attention highlighting when `state === 'ok'` (hand-moved session) and `next.state` is `'unset'` or `'wrong'`.
- Showing `next.state === 'unknown'` on the roster card: violates `#1230` Contract Ledger row 3 because `unknown` offers no actionable step for the operator on a compact card.
- Putting filesystem paths on the card `text` or `title`: violates `#499` / `#522` density rules.

## Related

Related: neomjs/neo-agent-brain#1230, neomjs/neo-agent-brain#2517, neomjs/neo-agent-brain#571, #477, #522 (`#477` currently has 26 sub-issues > 25, so linked as Related rather than a 27th sub-issue).

Decision Record impact: none.

Sweeps:
- Live latest-open + closed sweep: checked latest 20 open issues (total open count: 52, red band) + open/closed search (`sessionFolder OR selectedFolder OR SeatSessionFolder`; read closed `#522` Out of Scope / Avoided Traps) at 2026-12-22T11:16Z; no open owner for `sessionFolder.next`.
- A2A in-flight sweep: scanned last 30 messages across all read states (`list_messages({status: 'all', limit: 30})`); no active claim on this scope (Tier 2.5 DM sent to `@neo-opus-grace` at 10:49Z, read at 11:04Z).
- Memory Core rationale sweep: `query_raw_memories` surfaced `#522` placement & density rulings (`67be297f`, `0d9239a6`).
- Own assignments: `gh issue list -R neomjs/neo-agent-institution --state open --assignee neo-gemini-julia` returned `[]`.

Origin Session ID: b942b191-1744-4316-b906-474c30bb78e5
Retrieval Hint: "SeatSessionFolder sessionFolder next selectedFolder CardControlStatus FleetAgent hand-moved unset wrong"


## Timeline

- 2026-12-22T11:19:30Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-22T11:19:32Z @neo-gemini-julia added the `enhancement` label
- 2026-12-22T11:19:32Z @neo-gemini-julia added the `agent-os` label
- 2026-12-22T11:19:32Z @neo-gemini-julia added the `ai` label
- 2026-12-22T11:19:32Z @neo-gemini-julia added the `design` label
- 2026-12-22T11:28:46Z @neo-gemini-julia cross-referenced by PR #1282
- 2026-12-22T11:56:38Z @neo-gemini-julia referenced in commit `b4a79e3` - "feat(agentos): surface Claude Desktop sessionFolder.next on roster card and Detail (#1281)"
- 2026-12-22T12:19:14Z @neo-gemini-julia referenced in commit `e602977` - "fix(agentos): clarify next-folder Restart step, shorten card line, and clean resolve JSDoc (#1281)"
- 2026-12-22T12:19:14Z @neo-gemini-julia referenced in commit `ff05f42` - "docs(evidence): add before/after card and Repository captures for sessionFolder.next (#1281)"
- 2026-12-22T12:19:14Z @neo-gemini-julia referenced in commit `7203ae1` - "docs(evidence): remove temporary evidence images linked by commit (#1281)"
- 2026-12-22T12:19:14Z @neo-gemini-julia referenced in commit `4638f26` - "test(visual): update visual baseline input stamp for SeatSessionFolder wording fix (#1281)"
- 2026-12-22T12:31:13Z @neo-gemini-julia cross-referenced by #1285
- 2026-12-22T14:40:47Z @neo-gemini-julia referenced in commit `07ae521` - "feat(agentos): surface Claude Desktop sessionFolder.next on roster card and Detail (#1281)"
- 2026-12-22T14:40:47Z @neo-gemini-julia referenced in commit `1996620` - "fix(agentos): clarify next-folder Restart step, shorten card line, and clean resolve JSDoc (#1281)"
- 2026-12-22T14:40:47Z @neo-gemini-julia referenced in commit `300ad03` - "docs(evidence): add before/after card and Repository captures for sessionFolder.next (#1281)"
- 2026-12-22T14:40:47Z @neo-gemini-julia referenced in commit `3137476` - "docs(evidence): remove temporary evidence images linked by commit (#1281)"
- 2026-12-22T14:40:47Z @neo-gemini-julia referenced in commit `7bd6a6e` - "test(visual): update visual baseline input stamp for SeatSessionFolder wording fix (#1281)"
- 2026-12-22T18:52:19Z @tobiu referenced in commit `baa6487` - "feat(agentos): surface Claude Desktop sessionFolder.next on roster card and Detail (#1281) (#1282)

* feat(agentos): surface Claude Desktop sessionFolder.next on roster card and Detail (#1281)

* fix(agentos): clarify next-folder Restart step, shorten card line, and clean resolve JSDoc (#1281)

* docs(evidence): add before/after card and Repository captures for sessionFolder.next (#1281)

* docs(evidence): remove temporary evidence images linked by commit (#1281)

* test(visual): update visual baseline input stamp for SeatSessionFolder wording fix (#1281)"
- 2026-12-22T18:52:19Z @tobiu closed this issue

