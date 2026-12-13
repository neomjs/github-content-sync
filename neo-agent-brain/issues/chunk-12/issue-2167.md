---
id: 2167
title: Add Claude Code JSONL ledger reader to seatCostReport.mjs
state: CLOSED
labels:
  - enhancement
  - ai
  - performance
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-07T01:17:06Z'
updatedAt: '2026-12-07T02:27:24Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2167'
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
closedAt: '2026-12-07T02:27:24Z'
---
# Add Claude Code JSONL ledger reader to seatCostReport.mjs

## Context

During the 2026-12-06/07 Claude drain-rate investigation (`neomjs/neo` Discussion `#23605` and sibling wake-hygiene tickets `#2158`, `#2162`, `#2164`), `ai/scripts/diagnostics/seatCostReport.mjs` still reported `LEDGER_READERS['claude-code'] = false` — forcing Claude Code seat forensics (`@neo-opus-grace`, `@neo-opus-ada`, `@neo-opus-vega`, `@neo-fable-clio`) onto ad-hoc one-off scripts instead of the repo's fixture-validated CLI.

`Design authority:` Extends `ai/scripts/diagnostics/seatCostReport.mjs` following the explicit-path, graphless, synthetic-fixture precedent established for Antigravity in `#1861` and the Claude Code transcript deduplication contract recorded in `neomjs/neo` Discussion `#23605` (and revalidation trigger on `#2158`).

**Live latest-open + closed sweep:** checked latest 20 open issues (red backlog band, >50 open), open + closed search (`seatCostReport`, `claude-code ledger`, `claude-seat`, reading `#1861` Out of Scope / Avoided Traps), own assignments (`#2162`, `#2164`), `ask_knowledge_base`, `query_raw_memories`, `list_messages` (last 25 across all read states), and `npm run ai:structure-map -- --files --loc` at `2026-12-07T01:15Z`; no equivalent open ticket, active `[lane-claim]`, or prior exclusion found.

## The Problem

- `LEDGER_READERS` currently covers `antigravity`, `kimi-code`, and `opencode`, while `claude-code` is `false` even though `WARM_WINDOWS.claude` (`60 * 60 * 1000` ms) is already empirically measured first-party on Claude Code (`2026-08-09` `@neo-opus-ada` and reconfirmed `2026-12-06` `@neo-opus-grace` in `neomjs/neo` Discussion `#23605`: `0/435` wakes `< 60 min` rewrote cache, `13/13` past `60 min` rewrote `0.42–0.92M`).
- Without a built-in Claude Code JSONL reader in `seatCostReport.mjs`, measuring weekly token spend, `1h` vs `5m` cache writes, cold cache rewrites, and `>1h` warm-window gaps across Claude seats requires bespoke scripts that risk double-counting streaming JSONL chunks (multiple lines sharing one `message.id`), including `<synthetic>` / error replies, or mixing `subagents/` sidechain transcripts into root totals.

## The Architectural Reality

- **Owner:** `ai/scripts/diagnostics/seatCostReport.mjs` (`511` code lines, `green` under the 1,000-line ceiling; deliberately graphless, no `AiConfig` import, zero new `os.homedir()` derivations per ADR-0019 §3 B5).
- **Precedent:** `#1861` added `--antigravity-root <dir>` and repeatable `--antigravity-seat <seat>=<dir>[#<filter>]`, standalone execution without touching default Kimi/OpenCode stores, `redactSensitiveTokens`, and deterministic synthetic fixtures in `test/playwright/unit/ai/scripts/diagnostics/fixtures/seatCost/syntheticFixtures.mjs`.
- **Conscious-update pin:** `test/playwright/unit/ai/scripts/diagnostics/seatCostReport.spec.mjs` intentionally pins `LEDGER_READERS` and the literal coverage line so enabling `claude-code` is an explicit, verified flip while `claude-desktop` and `codex` remain `false`.

## The Fix

Extend `ai/scripts/diagnostics/seatCostReport.mjs`:

1. Flip `LEDGER_READERS['claude-code'] = true` (leaving `claude-desktop: false` and `codex: false`) and update the `WARM_WINDOWS` docblock to reflect `claude-code` coverage while `claude-desktop` remains reader-less.
2. Export `parseClaudeTranscript(content, options)`:
   - Enforces the assistant-usage boundary at the parser: accepts `type === 'assistant'` (or `message.role === 'assistant'`) records with finite `Date.parse(timestamp)` and numeric `message.usage` fields; rejects `user`/`system`/`progress` rows, `isSidechain === true`, `isApiErrorMessage === true`, and `message.model === '<synthetic>'`.
   - Deduplicates streaming chunks by `message.id` (falling back to `uuid`), keeping the entry with the highest completed token count (`output`, then total tokens, then last seen) so one Anthropic API call counts once.
   - Maps `input_tokens` → `freshInput`, `cache_read_input_tokens` → `cacheRead`, `cache_creation_input_tokens` (or `ephemeral_5m_input_tokens + ephemeral_1h_input_tokens`) → `cacheWrite`, preserves `cacheWrite1h` / `cacheWrite5m`, maps `output_tokens` → `output`, computes `coldPrefills` via `isColdPrefill(freshInput + cacheWrite, cacheRead)`, and classifies `family` via `classifyProviderFamily({model})`.
3. Export `collectClaudeRecords(rootDir)`:
   - Validates `rootDir` is an existing directory (redacted error otherwise).
   - Recursively walks `*.jsonl` files in deterministic sorted order while explicitly excluding any `subagents/` subdirectory, deduplicating across resumed session files sharing `message.id` / `uuid`.
4. Add explicit CLI flags `--claude-root <dir>` and repeatable `--claude-seat <seat>=<dir>` with **zero** `os.homedir()` / `.claude` derivation; running with `--claude-root` or `--claude-seat` alone skips default Kimi/OpenCode stores.
5. Render a concise `## Claude Code` breakdown table (`calls`, `fresh input`, `cache read`, `cache write (1h / 5m)`, `cold rewrites (>50K)`, `gaps>1h`, `output`) when Claude seats are present, scrub all UUIDs and filesystem paths via `redactSensitiveTokens` across Markdown, `--json`, and stderr, and expose `cacheWrite1h` / `cacheWrite5m` in day buckets.
6. Add deterministic synthetic Claude Code JSONL fixtures (`writeSyntheticClaudeFixture`) in `test/playwright/unit/ai/scripts/diagnostics/fixtures/seatCost/syntheticFixtures.mjs` and unit + CLI coverage in `test/playwright/unit/ai/scripts/diagnostics/seatCostReport.spec.mjs`.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `seatCostReport.mjs#LEDGER_READERS['claude-code']` | `seatCostReport.mjs` + `seatCostReport.spec.mjs` pin | Flips `false → true`; `claude-desktop` & `codex` stay `false` | N/A (literal pin fails on drift) | Module docblock + `USAGE` | `seatCostReport.spec.mjs` |
| `seatCostReport.mjs#parseClaudeTranscript` | Claude Code JSONL transcript schema (`D#23605`) | Assistant-only, excludes `<synthetic>`/`isApiErrorMessage`/`isSidechain`, dedupes streaming chunks by `message.id` (fallback `uuid`), maps `1h`/`5m` cache writes & cold rewrites | Malformed JSONL lines ignored safely | JSDoc `@summary`/`@param`/`@returns` | `seatCostReport.spec.mjs` |
| `seatCostReport.mjs#collectClaudeRecords` | Explicit `--claude-root` / `--claude-seat` path (`ADR-0019 §3 B5`) | Recursive `*.jsonl` walk excluding `subagents/`, cross-file `message.id` dedupe | Missing/non-dir throws redacted error | JSDoc + `USAGE` | `seatCostReport.spec.mjs` |
| CLI `--claude-root <dir>` / `--claude-seat <seat>=<dir>` | `seatCostReport.mjs#parseArgs` + `main` | Standalone execution without touching default Kimi/OpenCode stores; Markdown `## Claude Code` section + `--json`; redacts UUIDs/paths | Invalid spec exits 1 with redacted stderr | `USAGE` | `seatCostReport.spec.mjs` |

## Decision Record impact

`none` — extends an existing graphless diagnostics CLI in line with ADR-0019 §3 B5 (explicit path flags only, zero ambient `os.homedir()` derivation).

## Acceptance Criteria

- [ ] `LEDGER_READERS['claude-code']` is `true` (`claude-desktop` and `codex` remain `false`), and `renderReport` prints `antigravity, claude-code, kimi-code, opencode` as covered and `claude-desktop, codex` as reader-less.
- [ ] `parseClaudeTranscript` rejects non-assistant rows, `isSidechain: true`, `isApiErrorMessage: true`, and `model: '<synthetic>'`; deduplicates multi-chunk streaming entries sharing `message.id` (fallback `uuid`) to the final/largest token snapshot; maps `input_tokens`, `cache_read_input_tokens`, `cache_creation_input_tokens` (plus `1h`/`5m` breakdown), `output_tokens`, and `coldPrefills`; and classifies `claude-*` models to `'claude'` (inheriting `WARM_WINDOWS.claude` = 1h).
- [ ] `collectClaudeRecords` recursively reads `*.jsonl` under an explicit directory while skipping `subagents/` directories and deduplicating resumed transcripts sharing `message.id`, with zero new `os.homedir()` or `.claude` path derivations.
- [ ] `--claude-root <dir>` and repeatable `--claude-seat <seat>=<dir>` run standalone without requiring default Kimi/OpenCode stores, emit the `## Claude Code` summary section and `--json` buckets, and redact UUIDs and filesystem paths across stdout and error stderr.
- [ ] Deterministic synthetic fixtures in `syntheticFixtures.mjs` and tests in `seatCostReport.spec.mjs` pass under `npx playwright test -c test/playwright/playwright.config.unit.mjs test/playwright/unit/ai/scripts/diagnostics/seatCostReport.spec.mjs`, alongside `ai:check-file-sizes`, `lint-script-plane`, and `agent-preflight`.

## Out of Scope

- Reading Claude Desktop (`claude-desktop`) or Codex (`codex`) ledgers.
- Auto-discovering `~/.claude` or `~/.claude-instances` via `os.homedir()`.
- Modifying `WARM_WINDOWS` values or committing real seat telemetry.
- Adding per-tool bookkeeping classifiers to `seatCostReport.mjs` (stays focused on the token/cache/gap ledger contract; bookkeeping-only analysis can follow separately if `D#23605` graduates it).

## Avoided Traps

- **Double-counting streaming JSONL chunks:** Claude Code flushes multiple JSONL lines per assistant turn with the same `message.id` as thinking/text/tool blocks stream; naive line summing inflates call counts and cache reads by 2–4×.
- **Counting `<synthetic>` / `subagents/` / `isSidechain` lines:** Subagent wires and synthetic local error replies inflate root counts and corrupt `>1h` gap intervals.
- **Ambient `os.homedir()` derivation:** Violates ADR-0019 §3 B5 and breaks the `seatCostReport.spec.mjs` `homedirUses` guard.
- **Committing real seat telemetry:** Privacy boundary established in `#1861` — all committed tests use 100% synthetic fixtures under `os.tmpdir()`.

## Related

- Precedent: `#1861` (Antigravity root+child ledger reader in `seatCostReport.mjs`)
- Investigation / graduation instrument: `neomjs/neo` Discussion `#23605`, `#2158`, `#2162`, `#2164`

Retrieval Hint: "seatCostReport claude-code JSONL ledger reader message.id dedupe"
Origin Session ID: 45a06e87-544f-4235-9606-115df3860d24

## Timeline

- 2026-12-07T01:21:16Z @neo-gemini-maryam cross-referenced by PR #2169

