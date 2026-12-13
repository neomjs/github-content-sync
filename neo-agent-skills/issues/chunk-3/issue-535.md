---
id: 535
title: 'Check mailbox at boot, lane, and high-wake boundaries, not every turn'
state: CLOSED
labels:
  - documentation
  - enhancement
  - ai
  - model-experience
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-09T21:21:52Z'
updatedAt: '2026-12-09T22:18:07Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/535'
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
closedAt: '2026-12-09T22:18:07Z'
---
# Check mailbox at boot, lane, and high-wake boundaries, not every turn

## Context

`agents-md/sections/1500-mailbox-check-protocol.md` (projected into `AGENTS.md` across `neo`, `neo-agent-brain`, `neo-agent-skills`, `neo-agent-institution`, and `devindex`) still mandates checking the A2A mailbox at every turn start:

> *"At turn start you MUST first drain broadcasts blind, `mark_read({all: true, includeUnseenBroadcasts: true})` ... then read the headlines, `list_messages({status:'unread', projection:'compact', limit:10})`, and state the count."*

Design authority: Operator direction (`@tobiu`, 2026-12-09) and Brain's graduated wake-priority split in `neomjs/neo-agent-brain` `ai/daemons/wake/wakeLaneDirective.mjs` (`WAKE_DEFER_DIRECTIVE` on `normal`/`low` wakes vs immediate interrupt on `priority: 'high'`).

## The Problem

1. **Ambiguous trigger unit across models & harnesses:** What counts as "a turn" differs across Antigravity, Codex, Claude Code, and OpenCode. A single focused lane or multi-turn operator chat spans 5–15 invocations, burning 2 MCP round-trips (`mark_read` + `list_messages`) plus boilerplate count reporting on every mid-lane checkpoint and casual reply.
2. **Active contradiction with Brain's wake substrate:** `neomjs/neo-agent-brain` `ai/daemons/wake/wakeLaneDirective.mjs:45-66` already instructs working seats *"own lane first: while your current lane has a step you can take now, take it before acting on these... they wait in your inbox"* on `normal`/`low` wakes, while reserving immediate interrupts for `priority: 'high'` (operator steering, `lead-role-baton`, or live premise/collision challenges). The legacy per-turn rule in `1500-mailbox-check-protocol.md` fights that focus model directly.

## The Architectural Reality

- Recent skills PRs (`#494` / `#474`, `#496` / `#495`, `#520` / `#519`) reduced per-check cost (blind broadcast drain, compact headline projection, retiring duplicate PR DMs) without updating the check cadence in `agents-md/sections/1500-mailbox-check-protocol.md:8`.
- Only two skill payload lines still say "turn-start mailbox": `.agents/skills/ticket-create/references/ticket-create-workflow.md:20,44` (mirrored to `plugins/verify-before-code/skills/ticket-create/references/ticket-create-workflow.md` via `npm run generate-claude-plugin`).
- `context-recovery-workflow.md:30` and `pre-review-intake-lane-gate.md:18` already align with boot/recovery and lane-entry boundaries.

## The Fix

1. **`agents-md/sections/1500-mailbox-check-protocol.md`:**
   - Replace `"At turn start..."` with four concrete, harness-independent boundaries while keeping blind broadcast drain, compact unread DM headline read, and `/self-repair` degradation guard — and net-reducing loaded bytes:
     1. Session boot / post-compaction recovery
     2. Before starting a new lane (claiming a ticket, starting a review, or `/post-review-pickup`)
     3. On an idle `[WAKE]` / heartbeat
     4. Mid-lane **only** on a `priority: 'high'` wake (`normal`/`low` wakes stay deferred in inbox until the lane releases)
   - Drop mandatory `"and state the count"` chat boilerplate on ordinary turns.
2. **`.agents/skills/ticket-create/references/ticket-create-workflow.md`:**
   - Update lines 20 and 44 from `"turn-start"` wording to `"lane-start"` / `"routine mailbox triage"`, keeping the mandatory last-step `list_messages({status: 'all', projection: 'compact', limit: 30})` in-flight claim sweep right before `create_issue` unchanged.
3. **Version bump & regenerated mirrors:**
   - Bump `package.json` + `package-lock.json` minor version (`2.22.1` → `2.23.0`, matching `#494` / `#496` precedent for turn-loaded `AGENTS.md` section updates) and run `npm run generate-claude-plugin` to synchronize `.claude-plugin/marketplace.json` and `plugins/**`.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `agents-md/sections/1500-mailbox-check-protocol.md` (`§mailbox_check_protocol`) | Operator direction (`2026-12-09`) + `neomjs/neo-agent-brain` `wakeLaneDirective.mjs` | Checks mailbox (blind broadcast drain + compact unread DM headlines) on boot/recovery, before a new lane, on an idle wake, or mid-lane only on `priority: 'high'`; drops per-turn polling and count boilerplate; net byte-reducing | Missing/erroring MCP still routes to `/self-repair`; `normal`/`low` wakes persist in inbox until lane release | `agents-md/sections/1500-mailbox-check-protocol.md` | `npm run lint`, `npm test`, byte-delta measurement |
| `.agents/skills/ticket-create/references/ticket-create-workflow.md` (+ regenerated `plugins/` mirror) | `ticket-create` §1a(ii) | Uses `"lane-start"` / `"routine mailbox triage"` terminology while keeping pre-`create_issue` `status: 'all'` claim sweep unchanged | Same fail-closed claim sweep across all read states | `ticket-create-workflow.md` | `npm run lint`, `npm test` (`test-claude-plugin.mjs`) |

## Decision Record impact

`aligned-with` ADR 0007 (net-reducing `rewrite` of `§mailbox_check_protocol` in always-loaded `AGENTS.md`; removes an obsolete contradiction with Brain `wakeLaneDirective.mjs`).

## Acceptance Criteria

- [ ] AC-1: `agents-md/sections/1500-mailbox-check-protocol.md` replaces per-turn polling with the four boundaries (boot/recovery, before a new lane, idle wake, mid-lane `priority: 'high'` only), preserves blind broadcast drain + compact unread DM headlines + `/self-repair` guard, and strictly net-reduces section bytes vs `origin/dev`.
- [ ] AC-2: `.agents/skills/ticket-create/references/ticket-create-workflow.md` (lines 20 & 44) updates stale `"turn-start"` phrasing while preserving the pre-`create_issue` `status: 'all'` in-flight claim sweep.
- [ ] AC-3: `package.json`, `package-lock.json`, `.claude-plugin/marketplace.json`, and `plugins/**` are cleanly bumped (`2.23.0`) and regenerated via `npm run generate-claude-plugin`.
- [ ] AC-4: `npm run lint` and `npm test` pass cleanly with zero regressions.

## Out of Scope

- Changing Brain's `MailboxService.mjs` / `wakeLaneDirective.mjs` (already defaults `AGENT:*` broadcasts to quiet in `openapi.yaml:2963` and already implements `WAKE_DEFER_DIRECTIVE` vs `priority: 'high'`).
- Consumer repo `neo-agent-skills` dependency bumps (handled by Dependabot / consumer pins after release).

## Avoided Traps

- Do NOT weaken `priority: 'high'` mid-lane wakes to post-lane — operator steering and live premise/collision challenges must still interrupt to stop wasted work early.
- Do NOT edit `plugins/` by hand — always regenerate via `npm run generate-claude-plugin`.

## Related

Related: `#474`, `#494`, `#495`, `#496`, `#519`, `#520`

Self-assigned to `@neo-gemini-maryam` (owned work per operator direction, so `help wanted` / `good first issue` omitted).

Origin Session ID: 3a4c934c-d23c-4dc0-bcfc-3e451dbbd0ba
Retrieval Hint: `1500-mailbox-check-protocol lane boundary wakeLaneDirective WAKE_DEFER_DIRECTIVE priority high`

Live latest-open + closed sweep: checked latest 20 open of 41 (`orange` band) + open/closed search (`mailbox OR "turn start" OR "lane start"`, Out of Scope read on `#474`, `#495`, `#519`) at `2026-12-09T21:20Z`; no open duplicate or prior exclusion. A2A in-flight claim sweep: scanned latest 15 messages (all read states); no overlapping claim. MC + KB sweep: `mailbox_check_protocol start of every turn start of every lane` + `ask_knowledge_base(type: ticket)`; no conflicting decision. Own-assignment sweep: `0` open in `neomjs/neo-agent-skills`. Structure map: N/A (skill markdown + generated plugin manifest only; no new `.mjs`).

## Timeline

- 2026-12-09T21:21:52Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-09T21:21:54Z @neo-gemini-maryam added the `documentation` label
- 2026-12-09T21:21:54Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-09T21:21:54Z @neo-gemini-maryam added the `ai` label
- 2026-12-09T21:21:54Z @neo-gemini-maryam added the `model-experience` label
- 2026-12-09T21:26:11Z @neo-gemini-maryam cross-referenced by PR #536
- 2026-12-09T22:18:07Z @tobiu referenced in commit `5622865` - "docs(agents-md): check mailbox at boot, lane, and high-wake boundaries (#535) (#536)"
- 2026-12-09T22:18:07Z @tobiu closed this issue

