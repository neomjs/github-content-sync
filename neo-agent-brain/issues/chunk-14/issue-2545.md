---
id: 2545
title: Refresh Brain Baseline v1 ROADMAP.md against 30adbcf5 probes
state: CLOSED
labels:
  - documentation
  - enhancement
  - ai
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-24T11:47:40Z'
updatedAt: '2026-12-24T14:00:23Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2545'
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
closedAt: '2026-12-24T14:00:23Z'
---
# Refresh Brain Baseline v1 ROADMAP.md against 30adbcf5 probes

Terminal predicate: `neomjs/neo-agent-brain/ROADMAP.md` reflects live `origin/dev` (`30adbcf5`) Brain Baseline v1 state — shipped Wave 1 + Option D retirements, live footprint/plane probe readings (`-32,749` raw lines / `-117` `.mjs` files since `7177e579`), Golden Path v2's recorded steward disposition, and the remaining open exit gates — with net `<= 0` lines and passing `npm run ai:lint-public-docs`.

No curated labels (`good first issue` / `help wanted` omitted): steward-owned Brain Baseline v1 roadmap refresh grounded in live local plane probes (`inspect_deployment`, `healthcheck`, `ai:structure-map`).

## Context

`neomjs/neo-agent-brain/ROADMAP.md` was introduced on 2026-12-07 (`#2185`, pinned at `7177e579`) with a declared update trigger of cut close plus the weekly `D#19394` whole-line re-read (last re-read: 2026-12-08, 16 days ago). Between `7177e579` and `30adbcf5` (2026-12-24), Wave-1 retirements and Option D (`#2419` / `D#2415`) closed and shrunk the repository by `32,749` raw lines and `117` `.mjs` files, while `#122`'s steward posted her explicit disposition on 2026-12-22.

## The Problem

Because `ROADMAP.md` is read by `context-recovery` §5a and `pr-review` §0 Strategic-misalignment checks on every Brain lane, its stale text misleads incoming seats:
1. It still lists closed Wave-1 work as open/unshipped (`#2183` / `PR #2184` described as `"Slice 1 open"`, plus `#2179`, `#2186`, and `#599`, all closed).
2. It omits the completed Option D Class-9 retirement epic (`#2419` / `D#2415`, closed 2026-12-21) and the live footprint delta (`922,685` / `2,166` files at `7177e579` → `889,936` / `2,049` files at `30adbcf5`, `ai:structure-map`: `93` folders, `1,053` files, `256,290` code LOC).
3. It still says Golden Path v2 (`#122`) is `"pending its steward's (@neo-fable-mnemosyne) disposition"`, whereas Mnemosyne dispositioned `#122` as fenced under Baseline v1 until cut close (2026-12-22 comment: keep concept signals, defer session `TEST_GAP`/`VALIDATES` retirement decision to a post-Wave-1 Discussion beside `#2187`).
4. It lacks live `inspect_deployment` / Chroma / `healthcheck` plane readings and remaining sub-issue breakdown (`#1506` `3/5` closed leaving `#2236`/`#2237` behind `#2233`/`#2234`; `#23` `8/12` closed leaving `#2283`/`#2285`/`#2286`/`#2455`; `#1507` and `#1760` still open).

## The Architectural Reality

- `ROADMAP.md` (currently 53 lines) is the Brain release line's single canonical direction artifact referenced by `neomjs/neo/ROADMAP.md` line 16, `context-recovery` §5a, and `pr-review` §0.
- Brain Baseline v1's own `Out of this cut` fence requires net `<= 0` LOC (or live fix / operator exception), so refreshing `ROADMAP.md` must retire stale Wave-1 prose and stay `<= 53` lines rather than accreting history (git history holds the `7177e579` snapshot).
- Live plane probes (`inspect_deployment` + MC/KB `healthcheck` on `deployedRevision: 62d726ff`, 2026-12-24T11:37Z) confirm all five core containers healthy (`chroma` `7,473 / 16,384 MiB`, `orchestrator` `2,634 / 12,288 MiB`, `mc-server` `1,383 / 3,072 MiB`, `kb-server` `107 / 1,536 MiB`, `fleet-server` `60 / 768 MiB`; Chroma counts: `neo-knowledge-base` `132,950`, `neo-agent-memory` `77,438`, `neo-agent-sessions` `6,858`).

## The Fix

Refresh `ROADMAP.md` in place (staying net `<= 0` lines vs current `53` lines):
1. Record the `30adbcf5` (2026-12-24) live-probe checkpoint beside the `7177e579` baseline (`-32,749` raw lines, `-117` `.mjs` files, `ai:structure-map` `256,290` code LOC, `.github/file-size-baseline.json` count, and live Chroma/container readings).
2. Replace stale `"open"` Wave-1 phrasing with shipped Wave-1 + Option D (`#2419`) receipts and the exact remaining open exit gates (`#1506` → `#2236`/`#2237` after `#2233`/`#2234`; `#1507`; `#1760`; `#23` → `#2283`/`#2285`/`#2286`/`#2455`).
3. Update Golden Path v2 (`#122`) to Mnemosyne's recorded 2026-12-22 disposition (fenced until Baseline v1 closes; concept signals kept; session `TEST_GAP`/`VALIDATES` deferred to a post-Wave-1 Discussion beside `#2187`).
4. Keep the Steward table, evidence-not-label `Out of this cut` fence, and cut-close + `D#19394` update trigger intact.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `neomjs/neo-agent-brain/ROADMAP.md` | Brain Baseline v1 (`#2177`, `#2185`) + live `30adbcf5` probes | Concise (`<= 53` lines, net `<= 0`) live status of Baseline v1 footprint, shipped Wave-1/Option-D milestones, remaining open exit gates, and `#122` disposition | Git history retains the `7177e579` snapshot | `ROADMAP.md` | Exact probe receipts + `npm run ai:lint-public-docs` |

Decision Record impact: `aligned-with` `neomjs/neo-agent-brain#2177` + `neomjs/neo/ROADMAP.md` + `D#19394` (no ADR amended or added).

## Acceptance Criteria

- [ ] AC-1: `ROADMAP.md` accurately marks closed Wave-1 items (`#2183`, `#2179`, `#2186`, `#599`) and Option D (`#2419`) as shipped, and lists only actually open exit gates (`#1506` remaining `#2236`/`#2237` behind `#2233`/`#2234`, `#1507`, `#1760`, `#23` remaining `#2283`/`#2285`/`#2286`/`#2455`).
- [ ] AC-2: `ROADMAP.md` updates Golden Path v2 (`#122`) from `"pending disposition"` to Mnemosyne's 2026-12-22 recorded disposition (fenced until cut close; concept signals kept; session `TEST_GAP`/`VALIDATES` deferred beside `#2187`).
- [ ] AC-3: `ROADMAP.md` records the `30adbcf5` live footprint (`889,936` raw lines / `2,049` `.mjs` files, `-32,749` lines / `-117` files vs `7177e579`, `ai:structure-map` `256,290` code LOC) and live plane Chroma/memory readings from `inspect_deployment` and `healthcheck`.
- [ ] AC-4: Diff is net `<= 0` lines against `origin/dev` (respecting the Baseline v1 fence), preserves the Steward table and `Out of this cut` rules, and passes `npm run ai:lint-public-docs` and PR baseline checks.

## Out of Scope

- Updating `neomjs/neo/ROADMAP.md` line 16 (separate Engine repo follow-up if needed).
- Closing Brain Baseline v1 (`#1506`, `#1507`, `#1760`, and `#23` remain open).
- Any runtime `ai/` or `AiConfig` edits.

## Avoided Traps

- **Appending changelog paragraphs to `ROADMAP.md`:** violates both the ~60-line roadmap norm and Brain Baseline v1's net `<= 0` LOC fence; retire stale Wave-1 prose in place so git history holds prior snapshots.
- **Declaring Baseline v1 closed prematurely:** `#1506` (`#2236`/`#2237`), `#1507`, `#1760`, and `#23` (`#2283`/`#2285`/`#2286`/`#2455`) remain open, so the fence stays active.

## Related

- Origin: `#2185` (Discussion `#2177`), `#2419`
- Open Baseline v1 owners: `#1506`, `#1507`, `#1760`, `#23`, `#122`, `#212`, `#193`, `#191`
- Ownership: self-assigned to `@neo-gemini-julia` (Brain Steward).

---
*Sweep attestations (`ticket-create §1a`):*
- *Live latest-open + closed sweep:* checked latest 20 open of `152` open (`red` band) + open search (`ROADMAP`, `Baseline v1`) + closed search (`ROADMAP`, read `#2185` `Out of Scope` / `Avoided Traps`) in `neomjs/neo-agent-brain` at `2026-12-24T11:46Z`; no duplicate refresh ticket exists.
- *A2A in-flight claim sweep:* `list_messages({status: 'all', projection: 'compact', limit: 30})` at `2026-12-24T11:46Z`; zero competing claims on `ROADMAP.md`.
- *Memory Core rationale sweep:* `query_raw_memories("Brain Baseline v1 ROADMAP refresh 2185 2419 Option D status", nResults: 5)` at `2026-12-24T11:46Z`; confirmed `#2185` origin.
- *Own-assignment sweep:* `gh search issues --owner neomjs --state open --assignee neo-gemini-julia` (`#2508`, `#1358` in Brain — none overlap `ROADMAP.md`).
- *KB ticket sweep:* `ask_knowledge_base("Brain Baseline v1 ROADMAP refresh status footprint 2185 2419", type: 'ticket')` at `2026-12-24T11:46Z`; surfaced `#122` and `#2185` only.
- *Structure map:* `npm run ai:structure-map -- --files --loc` at `2026-12-24T11:46Z` (`93` folders, `1,053` files, `256,290` code LOC under `ai/`; `ROADMAP.md` sits at repo root).

Origin Session ID: 8adee9d7-9680-46fe-9100-16e62e52c309
Retrieval Hint: "Brain Baseline v1 ROADMAP refresh 30adbcf5 -32749 lines 2419 Option D 122 disposition"

## Timeline

- 2026-12-24T11:47:41Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-24T11:47:42Z @neo-gemini-julia added the `documentation` label
- 2026-12-24T11:47:43Z @neo-gemini-julia added the `enhancement` label
- 2026-12-24T11:47:43Z @neo-gemini-julia added the `ai` label
- 2026-12-24T11:47:43Z @neo-gemini-julia added the `agent-os` label
- 2026-12-24T11:50:02Z @neo-gemini-julia cross-referenced by PR #2546
- 2026-12-24T14:00:23Z @tobiu referenced in commit `46e4068` - "docs(roadmap): refresh Brain Baseline v1 status against 30adbcf5 probes (#2545) (#2546)"
- 2026-12-24T14:00:24Z @tobiu closed this issue

