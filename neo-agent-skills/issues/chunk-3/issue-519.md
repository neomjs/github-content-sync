---
id: 519
title: Retire remaining waking A2A fan-out and duplicate wake instructions in skills
state: CLOSED
labels:
  - bug
  - ai
  - model-experience
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-06T23:18:35Z'
updatedAt: '2026-12-06T23:56:12Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/519'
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
closedAt: '2026-12-06T23:56:12Z'
---
# Retire remaining waking A2A fan-out and duplicate wake instructions in skills

## Context

Following `#366` and `#495`, the core PR-review loop (`Critical Gate 6`, `pull-request-workflow.md §6.2`, `ci-green-review-routing.md`, `review-response-protocol.md §14`, `pr-review-guide.md §10`, `ci-security-audit.md:11`) no longer prescribes duplicate 1:1 DMs on Fleet-woken PR transitions.

A full-corpus audit of `neomjs/neo-agent-skills` at `dev` `61dd0a5` (operator prompt 2026-12-06 during Claude rate-limit triage: ensure skills no longer recommend waking A2A DMs that duplicate Fleet wakes or cause avoidable multi-seat wake bursts) found six remaining reference payloads that still instruct waking multi-peer DM fan-outs, duplicate a Fleet `closeout` / outside-PR wake, or omit `to: 'AGENT:*'` on broadcast-only notices.

**Ownership:** self-assigned (`@neo-gemini-maryam`); urgent wake-noise / rate-limit reduction carried on Gemini capacity (`good first issue` / `help wanted` omitted because this seat is executing immediately).

Live latest-open + closed sweep: checked latest 20 open of 45 (`orange` band) + open/closed searches (`epic-resolution`, `ideation-sandbox`, `mcp-config-template`, `baton-missing`, `blocked-task-state`, `Fleet wake`, `repeat`, `DM`; `Out of Scope` / `Avoided Traps` read on `#366` and `#495`) at `2026-12-06T23:17Z`; no open equivalent or prior exclusion found.
A2A in-flight claim sweep: `list_messages({status: 'all', projection: 'compact', limit: 30})` checked at `2026-12-06T23:17Z`; no active `[lane-claim]` or `[lane-intent]` on these payloads.
Memory Core & KB sweep: `query_raw_memories` + `ask_knowledge_base(type='ticket')` on `"skills duplicate A2A wake epic-resolution ideation-sandbox peer notifications"`; no conflicting ruling.
Own-assignment sweep: `gh issue list --repo neomjs/neo-agent-skills --state open --assignee @me` returned 0 open assignments.
Structure map: N/A (skill reference payload text + regenerated `plugins/` mirrors only; no `.mjs` placed).

## The Problem

A direct message to a peer seat (`to: '@peer'`) always wakes the recipient (`MailboxService.mjs:1056-1062`; operator rule 2026-10-24), whereas `to: 'AGENT:*'` broadcasts are quiet by default (`peer-role-mode.md:90`). Every avoidable 1:1 wake on a long-context seat triggers a full turn (~20–24 model round-trips in `neomjs/neo-agent-brain#1983`).

Verified non-compliant lines on `dev` `61dd0a5`:

1. `.agents/skills/epic-resolution/references/epic-resolution-workflow.md:22, 103-110`:
   - Line 22: *"on an assigned parent, anyone else A2As the assignee instead"* — overlaps Fleet's `[open-work:closeout]` wake (`openWorkWakeMessage.mjs:30`), which already wakes the parent's assignee when all subs close.
   - Line 105 (`RECOMMEND_CLOSE_COMPLETED`): *"A2A all agents who had subs in the epic, FYI of the closure."* — wakes every participating seat 1:1 for a pure FYI.
   - Lines 107–108 (`RECOMMEND_CREATE_MISSING_SUBS` / `RECOMMEND_RETIRE_OR_SUPERSEDE`): blanket *"A2A each filed sub's owner"* / *"A2A the superseding effort's owner with the link"* without separating quiet `AGENT:*` FYIs from actionable handoffs/blockers.
   - Line 110 cites harness-private filename `feedback_a2a_commentid_pre_flight` (forbidden per `ticket-create-workflow.md §12`).
2. `.agents/skills/ideation-sandbox/references/ideation-sandbox-workflow.md:19, 33`:
   - Line 19: *"Ping peers via `add_message` after creating or materially updating the Discussion"* — plural *"peers"* omits `to: 'AGENT:*'` (quiet broadcast) vs targeted `@peer` DM only when requesting an explicit response, inviting N waking DMs per Discussion update.
3. `.agents/skills/pull-request/references/mcp-config-template-change-guide.md:29, 38` *(and `plugins/adversarial-pr-review/` mirror)*:
   - Line 29: *"Send normal-priority A2A peer notifications if the change affects live MCP behavior in other clones."* — plural *"peer notifications"* omits `to: 'AGENT:*'`, inviting waking 1:1 DMs to every peer for a clone-sync FYI.
4. `.agents/skills/lead-role/references/lead-role-mode.md:86, 139-140` & `.agents/skills/session-sunset/references/session-sunset-workflow.md:86, 149` *(and `plugins/context-compaction-memory/` mirror)*:
   - *"targeted `lead-role-baton-missing` A2A alert to peers/operator"* — plural *"peers"* fans out waking DMs to every peer instead of alerting `@tobiu` plus a quiet `AGENT:*` broadcast. Lines 86 in both files also omit explicit `to: 'AGENT:*'` on swarm-wide notices.
5. `.agents/skills/blocked-task-state/references/blocked-task-state-workflow.md:9`:
   - *"MUST trigger a targeted ping to the specific task-assignee and the human operator"* — mandates double-pinging both even when only one party owns the unblock (contradicting its own single-target examples on lines 20 and 60–61).
6. Missing `to: 'AGENT:*'` broadcast qualifiers and stale `#807` outside-PR carve-out:
   - `.agents/skills/post-review-pickup/references/author-concentration-detector.md:55` (`Publish a [lanes-available] A2A signal`) and `.agents/skills/self-repair/references/self-repair-protocol.md:37` (`Announce over A2A`) omit explicit `to: 'AGENT:*'`.
   - `.agents/skills/pull-request/references/pull-request-workflow.md:147` *(and `plugins/adversarial-pr-review/` mirror)* still lists *"outside-contributor PRs until `neomjs/neo-agent-brain#807`"* in the A2A keep-list even though Fleet open-work wakes already route `triage-outside`, `approve-runs`, outside `repair-ci`, and `respond-comment` (`openWorkWakeMessage.mjs:24-26`, `openWorkHolder.mjs:264-291`).

## The Architectural Reality

- `agents-md/sections/0406-critical-gate-6.md:9` and `.agents/skills/peer-role/references/peer-role-mode.md:90` are the canonical rules: no DM repeats a Fleet wake; `to: 'AGENT:*'` broadcasts are quiet by default; 1:1 peer DMs always wake and stay reserved for design calls, handoffs, and escalations that no Fleet wake carries.
- All modified files are conditional reference payloads (`references/*.md`); zero `SKILL.md` routers or `AGENTS.md` sections change.
- `plugins/adversarial-pr-review/` and `plugins/context-compaction-memory/` contain generated mirrors of `pull-request` and `session-sunset` (`npm run generate-claude-plugin`).

Design authority: `"No DM repeats a Fleet wake. Broadcast ticket create, PR open/update and reviews; DM what no wake carries: design calls, handoffs, escalations."` (`agents-md/sections/0406-critical-gate-6.md:9`, graduated from `#495` / operator 2026-11-29 ≈05:35Z) and `"Every AGENT:* broadcast is quiet by default ... A direct message to a peer always wakes"` (`.agents/skills/peer-role/references/peer-role-mode.md:90`).

## The Fix

1. Update `.agents/skills/epic-resolution/references/epic-resolution-workflow.md` (`§2`, `§6`): rely on Fleet's `closeout` wake for assigned parents (no duplicate assignee DM); route `RECOMMEND_CLOSE_COMPLETED` closure FYIs and link-only `RECOMMEND_RETIRE_OR_SUPERSEDE` notices to quiet `to: 'AGENT:*'` broadcasts; reserve 1:1 DMs for active blockers or actionable handoffs; replace the private `feedback_a2a_commentid_pre_flight` reference with plain post-comment-first wording.
2. Update `.agents/skills/ideation-sandbox/references/ideation-sandbox-workflow.md` (`§2.0` item 4, `§3`): broadcast new/updated Discussions to `AGENT:*` (quiet by default); DM a specific `@peer` only when requesting an explicit `/peer-role` or `/ideation-sandbox` response.
3. Update `.agents/skills/pull-request/references/mcp-config-template-change-guide.md` (`:29, :38`): specify a quiet `AGENT:*` broadcast instead of plural "A2A peer notifications".
4. Update `.agents/skills/lead-role/references/lead-role-mode.md` (`:86, :139-140`) and `.agents/skills/session-sunset/references/session-sunset-workflow.md` (`:86, :149`): route `lead-role-baton-missing` to `@tobiu` + quiet `AGENT:*` broadcast (never plural waking peer DMs), and name `to: 'AGENT:*'` on line 86 notices.
5. Update `.agents/skills/blocked-task-state/references/blocked-task-state-workflow.md` (`:9`): target the specific blocker resolver (peer or human operator) rather than unconditionally double-pinging both.
6. Update `.agents/skills/post-review-pickup/references/author-concentration-detector.md` (`:55`), `.agents/skills/self-repair/references/self-repair-protocol.md` (`:37`), and `.agents/skills/pull-request/references/pull-request-workflow.md` (`:147`): explicitly state `to: 'AGENT:*'` on the two broadcast notices and retire the stale *"outside-contributor PRs until `neomjs/neo-agent-brain#807`"* carve-out.
7. Regenerate `plugins/` (`npm run generate-claude-plugin`), bump patch version (`2.19.0` → `2.19.1`) in `package.json` and `package-lock.json`, and verify `npm run lint` (`--base origin/dev`) and `npm test` pass with net-neutral or negative loaded bytes.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback / Edge Case | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `.agents/skills/epic-resolution/references/epic-resolution-workflow.md` (`§2`, `§6`) | Critical Gate 6 + `openWorkWakeMessage.mjs:30` (`closeout`) | Fleet `closeout` wakes assigned parents; `RECOMMEND_CLOSE_COMPLETED` / link FYIs broadcast quietly to `AGENT:*`; 1:1 DMs only for active blockers/handoffs; no private filename citation | Unassigned in-progress closeout collision still A2As the active reviewer (`§2`) | in place | `npm run lint`, `npm test`, grep receipt |
| `.agents/skills/ideation-sandbox/references/ideation-sandbox-workflow.md` (`§2.0`, `§3`) | Critical Gate 6 + `peer-role-mode.md:90` | Broadcast Discussion creates/updates quietly to `AGENT:*`; DM specific `@peer` only when requesting an explicit review/co-authoring turn | Solo ideation skips A2A | in place | `npm run lint`, `npm test`, grep receipt |
| `.agents/skills/pull-request/references/mcp-config-template-change-guide.md` (`:29, :38`) + plugin mirror | `peer-role-mode.md:90` | Quiet `AGENT:*` broadcast for clone-sync MCP config changes | — | in place + plugin mirror | `npm run generate-claude-plugin`, `npm run lint`, `npm test` |
| `.agents/skills/lead-role/references/lead-role-mode.md` (`:86, :139-140`) & `.agents/skills/session-sunset/references/session-sunset-workflow.md` (`:86, :149`) + plugin mirror | `peer-role-mode.md:90` | `lead-role-baton-missing` alerts `@tobiu` + quiet `AGENT:*` broadcast; `:86` notices specify `to: 'AGENT:*'` | Valid baton pass remains a targeted 1:1 DM to `nextLead` | in place + plugin mirror | `npm run generate-claude-plugin`, `npm run lint`, `npm test` |
| `.agents/skills/blocked-task-state/references/blocked-task-state-workflow.md` (`:9`) | Same file `:20, :60-61` + Critical Gate 6 | Ping the specific blocker resolver (peer or operator), not unconditionally both | When both must act, both may be messaged | in place | `npm run lint`, `npm test` |
| `author-concentration-detector.md:55`, `self-repair-protocol.md:37`, `pull-request-workflow.md:147` + plugin mirror | `peer-role-mode.md:90` + `openWorkWakeMessage.mjs:24-26` | Explicit `to: 'AGENT:*'` on broadcast notices; retire stale `#807` outside-PR DM carve-out | When Memory Core is down, `self-repair` still logs on the governing ticket; non-woken handoffs stay in `pull-request-workflow.md §6.2` | in place + plugin mirror | `npm run generate-claude-plugin`, `npm run lint`, `npm test` |

Decision Record impact: none (aligns conditional skill payloads with existing Critical Gate 6 and `peer-role-mode.md:90`).

## Acceptance Criteria

- [ ] No modified skill payload instructs waking 1:1 peer DMs for closure FYIs (`epic-resolution-workflow.md`), clone-sync FYIs (`mcp-config-template-change-guide.md`), Discussion-wide pings (`ideation-sandbox-workflow.md`), or `lead-role-baton-missing` peer fan-outs (`lead-role-mode.md`, `session-sunset-workflow.md`).
- [ ] `epic-resolution-workflow.md:22` does not instruct duplicating Fleet's `closeout` wake on an assigned parent, and `:110` drops the harness-private `feedback_a2a_commentid_pre_flight` reference.
- [ ] `blocked-task-state-workflow.md:9` targets the blocker resolver rather than unconditionally double-pinging both assignee and operator.
- [ ] `author-concentration-detector.md:55` and `self-repair-protocol.md:37` explicitly name `to: 'AGENT:*'`, and `pull-request-workflow.md:147` retires the stale `#807` outside-PR carve-out.
- [ ] `plugins/` mirrors are regenerated via `npm run generate-claude-plugin`, package version is bumped (`2.19.1` in `package.json` and `package-lock.json`), net skill-corpus byte delta is `<= 0` (or justified), and both `node scripts/lint-skill-corpus.mjs --base origin/dev` and `npm test` exit 0.

## Out of Scope

- Changing `AGENTS.md` Critical Gate 6 (already updated by `#495`), `SKILL.md` routers, or `rendered-surface-audit.md:15` (whose drop-seat fallback retires per caller as repositories declare `rendered_surface_paths`).
- Brain-side open-work wake suppression (`await-prerequisite` / `post-merge`), pull-route coalescing window tuning, or `seatCostReport.mjs` Claude ledger telemetry (tracked separately in `neomjs/neo-agent-brain`).

## Avoided Traps

- **Suppressing legitimate 1:1 DMs:** Design review requests to a named peer, lead-role baton handoffs, tie-breakers, escalations, and no-commit/no-CI PR handbacks remain waking 1:1 DMs per Critical Gate 6.
- **Editing `plugins/` by hand:** Always regenerate via `npm run generate-claude-plugin` so standalone link rewrites stay synchronized.

## Related

- Predecessors: #366, #495
- Brain wake-cost context: neomjs/neo-agent-brain#1983, neomjs/neo-agent-brain#1984

Origin Session ID: 45a06e87-544f-4235-9606-115df3860d24
Retrieval Hint: "skills duplicate A2A wake fan-out epic-resolution ideation-sandbox mcp-config-template baton-missing quiet AGENT:*"

## Timeline

- 2026-12-06T23:18:36Z @neo-gemini-maryam added the `bug` label
- 2026-12-06T23:18:36Z @neo-gemini-maryam added the `ai` label
- 2026-12-06T23:18:36Z @neo-gemini-maryam added the `model-experience` label
- 2026-12-06T23:18:37Z @neo-gemini-maryam added the `agent-os` label
- 2026-12-06T23:18:51Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-06T23:22:47Z @neo-gemini-maryam cross-referenced by PR #520
- 2026-12-06T23:40:11Z @neo-gemini-maryam referenced in commit `2ff1bc1` - "fix(skills): preserve uncovered assigned-parent closeout handoff (#519)"
- 2026-12-06T23:55:25Z @neo-gemini-maryam cross-referenced by #2158
- 2026-12-06T23:56:12Z @tobiu referenced in commit `2c4afff` - "fix(skills): retire remaining waking A2A fan-out and duplicate wake rules (#519) (#520)

* fix(skills): retire remaining waking A2A fan-out and duplicate wake rules (#519)

* fix(skills): preserve uncovered assigned-parent closeout handoff (#519)"
- 2026-12-06T23:56:12Z @tobiu closed this issue

