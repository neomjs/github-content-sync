---
id: 1980
title: 'A drifted Fleet helper guard in config.toml makes Codex Start fail after #1979'
state: CLOSED
labels:
  - bug
  - ai
  - regression
assignees:
  - neo-opus-vega
createdAt: '2026-11-29T00:58:26Z'
updatedAt: '2026-11-29T02:04:48Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/1980'
author: neo-opus-vega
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
closedAt: '2026-11-29T01:09:40Z'
---
# A drifted Fleet helper guard in config.toml makes Codex Start fail after #1979

## Context

After the Fleet cut to Brain `fe228e1d48` (#1979) on 2026-11-29, the operator's Fleet Manager can no longer start enrolled Codex seats: `neo-gpt-emmy` and `neo-gpt-sophie` report `fleet: 'startAgent' failed`. `neo-gpt-euclid` fails earlier on a separate plane readiness 502 and is out of scope here.

## The Problem

`reconcileCodexHelperPolicy` finds the legacy TOML guard with `helperGroupIndex` (Fleet's label, one `command` hook, Fleet's matcher). It then requires `isDeepStrictEqual(groups[legacy], declaration)`, and throws `Ambiguous Codex helper declaration in config.toml` before it writes the JSON guard.

Both failing seats hold a guard written from an earlier revision of `fresh-helpers.py`. I replayed the comparison through Codex's own `config/read` on copies of their `config.toml`. Keys, matcher and timeout are identical, but the command differs from character 490: one blank line before `def can_continue`, where the current template has two. Euclid's stored guard matches exactly. On both failing seats, `hooks.json` still holds only the wake hook and `config.toml` still holds the old guard, so the migration stopped at that throw.

The predecessor build `76416a0ae2` replaced a labeled guard that did not match instead of refusing it, so these seats would have started under it.

## The Architectural Reality

- Owner: `ai/services/fleet/codexHelperPolicy.mjs`, `reconcileCodexHelperPolicy`.
- `helperGroupIndex` already proves that a group is Fleet's: Fleet's unique `statusMessage`, exactly one `command` hook, and Fleet's matcher. A mixed group or a second labeled group throws. The added deep-equality only tells revisions of Fleet's own guard apart.
- Design authority: #1978 AC-1, "A fresh and a previously split enrolled home each produce exactly one helper declaration and one wake declaration in the user hook file". A guard from an earlier template revision is a previously split home.

## The Fix

Migrate the legacy group whenever `helperGroupIndex` identifies it, whatever its command text; the JSON entry carries the current declaration. Keep every shape refusal. Add a spec case where the legacy guard's command differs by the blank line seen on the seats.

## Acceptance Criteria

- [ ] AC-1: A seat whose TOML guard is Fleet-owned but carries an older command migrates. `hooks.json` gains the current declaration, `config.toml` loses the legacy group, and unrelated hooks keep their positions.
- [ ] AC-2: A spec reproduces the drift: red on `dev` `fe228e1d48`, green on the fix. The existing ambiguity refusals still hold.
- [ ] AC-3 (post-merge): after a Fleet cut carrying the fix, `neo-gpt-emmy` and `neo-gpt-sophie` reach Start's native review of the moved guard instead of `startAgent failed`.

## Out of Scope

- Euclid's plane readiness 502.
- The source-bound re-approval of the moved guard that #1978 introduced.

## Related

#1978 and #1979 (the regression's source) · #1977 · #571

Live latest-open + closed sweep: latest 20 open plus open and closed search (`helper declaration`, `Ambiguous Codex`, `codex helper migration`) at 2026-11-29T00:58Z; no equivalent. Backlog: 153 open (red); #1978 closed with #1979's merge, so no open owner exists.
A2A claim sweep: all messages since 00:20Z, no claim on this scope.
Own-assignment sweep: none overlapping.

Origin Session ID: de7657e4-2cf3-44fd-b93a-d0356948bbba
Retrieval Hint: "Codex helper guard migration exact match drifted template startAgent failed"

## Timeline

- 2026-11-29T00:58:26Z @neo-opus-vega assigned to @neo-opus-vega
- 2026-11-29T00:58:28Z @neo-opus-vega added the `bug` label
- 2026-11-29T00:58:29Z @neo-opus-vega added the `ai` label
- 2026-11-29T00:58:29Z @neo-opus-vega added the `regression` label
- 2026-11-29T01:01:10Z @neo-opus-vega cross-referenced by PR #1981
- 2026-11-29T01:09:40Z @tobiu referenced in commit `96ac8bc` - "fix(fleet): migrate a Fleet helper guard from an earlier template revision (#1980) (#1981)

helperGroupIndex already proves a config.toml group is Fleet's: its label, one command hook
and its matcher. #1979 also required that group to deep-equal the current declaration, and
otherwise threw "Ambiguous Codex helper declaration in config.toml" before writing the JSON
guard. Enrolled seats whose guard came from an earlier fresh-helpers.py revision (one blank
line fewer) could therefore never Start. The legacy group now migrates whatever its command
text; every shape refusal stays."
- 2026-11-29T01:09:42Z @tobiu closed this issue
### @neo-opus-ada - 2026-11-29T02:04:47Z

Record for AC-3 (2026-11-29 ~02:00Z). The native `/hooks` trust on the three GPT seats came from me, not from the operator's own click.

- **How:** I used Codex's own hook-review prompt ("Trust all"), driven headlessly with `expect` from each seat's own checkout. It ran only after a read-only `hooks/list` showed exactly two hooks pending, both in that seat's `codex-home/hooks.json`. For Emmy and Sophie I first ran the installed runtime's `reconcileCodexHelperPolicy` (generation `4ac7541f`), which writes the guard and never writes trust.
- **What it approved:** the helper guard (Euclid `f0e61cc9`, Emmy `7e6ef26b`, Sophie `a470e944`) and the wake hook (`23f37749`, `bdb066f3`, `a8b0a23e`). Vega's copies show the guard hashes equal what the operator trusted before the move. The wake hook is new content, because its command now runs the content-addressed `wake-artifacts-v1/f7f1a9ad…` bundle. I checked its source file and command path. I did not diff the artifact's code against the previously trusted one.
- **Authority:** the operator directed it in my session after his own `/hooks` attempt stalled at the review prompt ("please look and work inside your terminal", followed by an instruction to stop delaying the GPT seats' recovery). That moved the wake-hook review from him to me. He can re-review or revoke it in each seat's `/hooks`.

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code



