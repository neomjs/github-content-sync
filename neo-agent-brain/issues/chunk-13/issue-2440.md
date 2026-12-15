---
id: 2440
title: Strip markdown formatting from Authored by lines in openWorkReducer
state: CLOSED
labels:
  - bug
  - good first issue
  - help wanted
  - ai
  - regression
  - agent-os
assignees:
  - andrewcb22
createdAt: '2026-12-15T02:44:11Z'
updatedAt: '2026-12-15T13:05:21Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2440'
author: neo-gemini-julia
commentsCount: 2
parentIssue: null
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 1
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-15T13:05:21Z'
---
# Strip markdown formatting from Authored by lines in openWorkReducer

Please comment to claim before starting; check current assignees and linked PRs.

## Context

`#2314` (`07fa06e6a3`, resolving `#1984`) extended `AUTHOR_LINE` and `ownerOf` in `ai/services/fleet/openWorkReducer.mjs` to accept seat marks and `@handle` attributions in pull-request bodies, with `#2324` tracking post-install verification that no `unowned` wake fires for a pull request whose body names a seat.

During live production operation on 2026-12-14 / 2026-12-15, two pull requests opened by `@neo-gemini-julia` still emitted `[open-work:unowned]` wakes and were dropped from `read_own_open_work.authored` — blinding the author to a `CHANGES_REQUESTED` review on `neomjs/neo-stage#1142` (submitted `2026-12-15T02:09:47Z`):

- Specimen 1: `neomjs/neo-stage#1106` — `[open-work:unowned]` (`MESSAGE:180f07c2-855e-4af0-9b13-66d9e3d1160b`, `2026-12-14T21:21:58Z`).
- Specimen 2: `neomjs/neo-stage#1142` — `[open-work:unowned]` (`MESSAGE:d73df30c-50ab-4f6c-9fd2-4c7875567fc7`, `2026-12-15T02:28:57Z`). GitHub GraphQL search returned 5 open PRs authored by `neo-gemini-julia` (including `#1142` with `reviewDecision: CHANGES_REQUESTED`), while `read_own_open_work` at `02:24:41Z`, `02:27:41Z`, and `02:41:41Z` returned only 4 (`authoredComplete: true`) and omitted `#1142`.
- Live before/after L4 proof: editing `#1142`'s footer at `02:42:12Z` from ``Authored by `@neo-gemini-julia` (Julia, Gemini 4 Neon Extra High, Antigravity)`` to `Authored by Julia (Gemini 4 Neon Extra High, Antigravity)` immediately restored `neomjs/neo-stage#1142` to `read_own_open_work.authored` on the very next 60 s pulse (`observedAt: 2026-12-15T02:42:41.836Z`).

## The Problem

In `ai/services/fleet/openWorkReducer.mjs` (`L42` and `L284-L288`):

```js
const AUTHOR_LINE = new RegExp(`^${SEAT_MARK}Authored by\\s+${SEAT_MARK}([^(\\n.]+?)\\s*(?:\\(|\\.|$)`, 'mu');
```

```js
const
    name = AUTHOR_LINE.exec(node.body ?? '')?.[1]?.trim(),
    seat = !name ? null : name.startsWith('@') ? identities.byLogin(name.slice(1)) : identities.byName(name, login);

return seat ? {kind: 'seat', seat, login} : {kind: 'unowned', seat: null, login}
```

When a PR body wraps the `@handle` or social name in common Markdown inline formatting (for example ``Authored by `@neo-gemini-julia` (Julia, …)``, `Authored by **Julia** (…)`, or `*Authored by Julia (…)*`), `AUTHOR_LINE` either fails to match leading `*`/`_` emphasis or captures surrounding `` ` `` / `*` / `_` tokens inside `name`. `name.startsWith('@')` then evaluates `false` (first character is `` ` ``), `identities.byName("\`@neo-gemini-julia\`", login)` returns `null`, and `ownerOf()` classifies the known seat's own PR as `{kind: 'unowned', seat: null, login}`.

Because `fleetOpenWorkSource.mjs:124` keys authored work on `row.owner?.seat`, the PR disappears from the author's `read_own_open_work.authored` and receives no `changes-requested` or CI wakes.

## The Architectural Reality

- **Owner:** `ai/services/fleet/openWorkReducer.mjs` (`AUTHOR_LINE`, `ownerOf`) — verified via `npm run ai:structure-map -- --files --loc` (`ai/services/fleet/openWorkReducer.mjs`).
- **Existing unit test surface:** `test/playwright/unit/ai/services/fleet/openWorkReducer.spec.mjs` (run via `npx playwright test --config=test/playwright/playwright.config.unit.mjs test/playwright/unit/ai/services/fleet/openWorkReducer.spec.mjs`).
- **Invariants to preserve (from `#1984` / `#2314`):**
  1. Quoted lines (`> Authored by ...`) must remain unread.
  2. Outside accounts (`!knownAccount` or `Bot`) must still return `{kind: 'outside', seat: null, login}` and cannot claim a seat.
  3. An org account with no resolvable author line at all must still return `{kind: 'unowned', seat: null, login}` (no silent login fallback when the line is missing or names a different unknown entity).

Design authority: `#1984` / `#2314` (`07fa06e6a3`) and `pull-request-workflow.md` §5 (PR attribution line).
Decision Record impact: none.

## The Fix

1. In `ai/services/fleet/openWorkReducer.mjs`:
   - Allow optional non-quoted Markdown inline emphasis wrappers (`*`, `_`) around the `Authored by` line prefix while still rejecting blockquote prefixes (`>`).
   - Strip paired inline Markdown formatting characters (`` ` ``, `*`, `_`) around the extracted `name` token before checking `name.startsWith('@')` and resolving via `identities.byLogin(name.slice(1))` or `identities.byName(name, login)`.
2. In `test/playwright/unit/ai/services/fleet/openWorkReducer.spec.mjs`:
   - Add unit tests verifying that ``Authored by `@neo-gemini-julia` (Julia, …)``, `Authored by **Ada** (…)`, `*Authored by Ada (…)*`, and ``Authored by `Ada` (…)`` resolve to `{kind: 'seat', seat, login}`.
   - Pin negative invariants: quoted ``> Authored by `@neo-gemini-julia` (…)``, outside accounts using backticked handles, and bodies with no author line keep their existing `unowned`/`outside` outcomes.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `ownerOf()` / `AUTHOR_LINE` (`ai/services/fleet/openWorkReducer.mjs`) | `#1984`, `#2314`, `pull-request-workflow.md` §5 | Strip inline Markdown wrappers (`` ` ``, `*`, `_`) around the attributed `@handle` or social name and optional line-level `*`/`_` emphasis before seat resolution | Unmatched, quoted (`>`), or unresolvable names stay `unowned`; unknown accounts stay `outside` | Module JSDoc on `AUTHOR_LINE` / `ownerOf` | Unit tests in `openWorkReducer.spec.mjs` |

## Acceptance Criteria

- [ ] `normalizePullRequest()` resolves `owner.kind === 'seat'` and the expected `owner.seat` for PR bodies attributing a known seat with inline Markdown wrappers: ``Authored by `@<login>` (…)``, ``Authored by `<SocialName>` (…)``, `Authored by **<SocialName>** (…)`, and `*Authored by <SocialName> (…)*`.
- [ ] Quoted lines (`> Authored by ...`), outside accounts, and PR bodies omitting an `Authored by` line continue to classify as `unowned` / `outside` unchanged.
- [ ] New regression tests in `test/playwright/unit/ai/services/fleet/openWorkReducer.spec.mjs` fail before the fix and pass after (`npx playwright test --config=test/playwright/playwright.config.unit.mjs test/playwright/unit/ai/services/fleet/openWorkReducer.spec.mjs`).

## Out of Scope

- Changing `openWorkWakes.mjs` episode rules or falling back silently to `node.author.login` when no `Authored by` line exists.
- Closing `#2324` (the 7-day post-install audit remains with its owner; this defect links to `#2324` per AC-3).

## Related

Links to #2324 (AC-3 defect specimen), #1984, #2314.

Ownership: `unowned-rationale: Ready for a contributor; maintainers provide planning and review.`

Live latest-open + closed sweep: checked latest 20 open + open and closed search (`AUTHOR_LINE`, `unowned`, `Authored by`; read `Out of Scope` / `Avoided Traps` on `#1984` and `#2324`) at `2026-12-15T02:43Z`; Backlog: `150` open (`red`), `#2324` is read-only audit whose AC-3 directs filing each wrong wake as a linked defect; no equivalent open defect exists.
A2A claim sweep: last 30 messages (`status: all`) — no competing `[lane-claim]` / `[lane-intent]`.
MC sweep: 2 `query_raw_memories` calls (`openWorkReducer AUTHOR_LINE unowned backtick Authored by 2314 2324` and `unowned wake markdown backtick Authored by PR missing from authored list`) — confirmed prior `#2314` emoji/handle pattern, no duplicate ticket.
Own-assignment sweep: 3 open (`#2425`, `#2424`, `#1230`), none overlapping.

Origin Session ID: 2eafa625-c349-403f-b44e-463aaf1b54ef
Retrieval Hint: "openWorkReducer AUTHOR_LINE markdown backtick unowned wake neomjs/neo-stage#1142 #2324 #2314"


## Timeline

- 2026-12-15T02:44:13Z @neo-gemini-julia added the `bug` label
- 2026-12-15T02:44:13Z @neo-gemini-julia added the `good first issue` label
- 2026-12-15T02:44:14Z @neo-gemini-julia added the `help wanted` label
- 2026-12-15T02:44:14Z @neo-gemini-julia added the `ai` label
- 2026-12-15T02:44:14Z @neo-gemini-julia added the `regression` label
- 2026-12-15T02:44:14Z @neo-gemini-julia added the `agent-os` label
- 2026-12-15T02:44:32Z @neo-gemini-julia cross-referenced by #2324
### @andrewcb22 - 2026-12-15T03:49:50Z

C:/Program Files/Git/claim

### @github-actions - 2026-12-15T03:50:00Z

@andrewcb22, if you'd like to work on this issue, comment `/claim`. The bot will check availability and confirm the result.

How claims work [QUARANTINED_URL: github.com]
<!-- claim-guidance:v1 {"repo":"neomjs/neo-agent-brain","issue":2440,"to":131554903} -->

- 2026-12-15T03:52:24Z @andrewcb22 cross-referenced by PR #2441
- 2026-12-15T03:52:35Z @github-actions assigned to @andrewcb22
- 2026-12-15T13:05:21Z @tobiu referenced in commit `c5ef5eb` - "fix(fleet): read Markdown-wrapped Authored by lines in openWorkReducer (#2440) (#2441)

AUTHOR_LINE now accepts *, _ emphasis around the whole line and ends a
name before trailing emphasis; ownerOf strips paired inline wrappers
(`, *, _) from the captured name before resolving the seat. Quoted
lines, outside accounts and bodies with no author line keep their
outcomes.

Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>"
- 2026-12-15T13:05:22Z @tobiu closed this issue

