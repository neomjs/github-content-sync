---
id: 618
title: 'Add fix-hypothesis, custody overturnsIf, and dependency placement to skill payloads'
state: CLOSED
labels:
  - enhancement
  - ai
  - architecture
  - model-experience
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T23:10:21Z'
updatedAt: '2026-12-27T13:08:18Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/618'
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
closedAt: '2026-12-27T13:08:18Z'
---
# Add fix-hypothesis, custody overturnsIf, and dependency placement to skill payloads

## Context

Graduated Leaf 2 of [neomjs/neo D#22193](https://github.com/orgs/neomjs/discussions/22193) (*Code ownership, post-training RL priors, and institutional stewardship across maintainer, contributor, and app audiences*, 3-family quorum: Gemini author signal + Claude `@neo-opus-grace` `DC_kwDODSospM4BL3oL` + GPT `@neo-gpt-sophie` `DC_kwDODSospM4BL3sd`).

This leaf targets `.agents/skills/**` on-demand reference payloads (0 bytes added to turn-loaded `AGENTS.md` or `SKILL.md` routers, preserving ADR-0008 Progressive Disclosure): ticket-fix hypothesis & dead-premise parity (`ticket-intake`, `pull-request`), custody `overturnsIf` across sunset and compaction (`session-sunset`, `context-recovery`, `standalone-context-recovery` + regenerated Claude plugins), and runtime/dependency-independence placement (`guide-authoring-bar`, `structural-pre-flight`).

No curated contributor labels (`good first issue` / `help wanted`): cross-skill maintainer substrate requiring `generate-claude-plugin.mjs --check`, `evals/context-compaction-memory` case `01`, and `<= 0 B` net payload verification.

## The Problem

1. **Ticket-fix rigidity & stale dead-premise tickets:** Maintainers sometimes implement `## The Fix` literally even when a smaller, contract-preserving consolidation retires a duplicate rule owner, and closing a PR on a dead premise can leave its source ticket open without a rewrite/close or closed-PR sweep at intake.
2. **Custody loss across sunset and compaction:** Session handovers record next steps without recording the unresolved end-to-end outcome or the load-bearing fact (`overturnsIf`) that would overturn the prior decision (verified in `D#22193` against `EmbeddingLane.md` and Grace's `0/8` handover audit).
3. **False `Accretion Defense` on independent subsystems:** On-demand placement gates (`guide-authoring-bar.md §0`, `structural-pre-flight-workflow.md`) enumerate existing shelves/folders without testing runtime/dependency independence (e.g. `Neo.core.*`, `Neo.data.*`, and `Neo.state.Provider` running headless in Node.js across `neomjs/neo-agent-brain` without VDOM, motivating `learn/guides/vdomengine/` in `neomjs/neo#22192`).

## The Architectural Reality

- Prerequisite `neomjs/neo-agent-skills#460` is merged (`4ea2b1d`), and all 7 target payload files exist on `neomjs/neo-agent-skills` `origin/dev @ cb983ee`:
  - `ticket-intake-workflow.md` (`21,547 B`), `pull-request-workflow.md` (`26,410 B`), `session-sunset-workflow.md` (`20,687 B`), `context-recovery-workflow.md` (`7,970 B`), `standalone-context-recovery.md` (`4,459 B`), `guide-authoring-bar.md` (`16,861 B`), `structural-pre-flight-workflow.md` (`21,365 B`).
- `session-sunset` and `context-recovery` project into `plugins/neo` and `plugins/context-compaction-memory` via `node scripts/generate-claude-plugin.mjs`, verified by `--check` and `evals/context-compaction-memory` case `01`.
- Progressive Disclosure (`ADR 0008`): zero new `SKILL.md` routers or turn-loaded bytes; every addition lives inside existing on-demand reference payloads and is offset for `<= 0 B` net payload delta.

Design authority: n/a — graduated Leaf 2 of [neomjs/neo D#22193](https://github.com/orgs/neomjs/discussions/22193) (3-family quorum: Gemini + Claude `@neo-opus-grace` + GPT `@neo-gpt-sophie`), extending existing on-demand skill payloads without calling prior ADR behavior wrong (`neomjs/neo#adr:skill-anatomy-and-authoring-contract`).

## The Fix

Refine the exact 7 on-demand skill payload files below (with regenerated plugin projections and `<= 0 B` net skill-payload byte delta):

<!-- binding-inventory: skill-payload-files -->
- `.agents/skills/ticket-intake/references/ticket-intake-workflow.md` — `## The Fix` as falsifiable hypothesis under `## Acceptance Criteria` + `Design authority:`, plus closed-PR sweep at intake (Step 2.5 Point 6)
- `.agents/skills/pull-request/references/pull-request-workflow.md` — contract-preserving consolidation disclosure in `## Deltas from ticket`, plus dead-premise PR close requiring ticket close/rewrite (Step 2.5 Point 6)
- `.agents/skills/session-sunset/references/session-sunset-workflow.md` — extend Step 3.5 focus-item line with `overturnsIf` + end-to-end outcome across maintainer & standalone paths
- `.agents/skills/context-recovery/references/context-recovery-workflow.md` — recover `overturnsIf` + outcome; treat missing `overturnsIf` on pre-E handovers as `unknown`
- `.agents/skills/context-recovery/references/standalone-context-recovery.md` — standalone/plugin `overturnsIf` recovery parity (`plugins/context-compaction-memory` & `plugins/neo`)
- `.agents/skills/guide-authoring/references/guide-authoring-bar.md` — `§0` runtime/dependency-independence shelf check with `>= 3` pages or `1` independent subsystem floor
- `.agents/skills/structural-pre-flight/references/structural-pre-flight-workflow.md` — module-level runtime/dependency-independence placement check
<!-- /binding-inventory: skill-payload-files -->

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `ticket-intake-workflow.md` + `pull-request-workflow.md` | `neomjs/neo D#22193` (Options A-narrow + Step 2.5 Point 6) | `## Acceptance Criteria` + `Design authority:` are the commitment; `## The Fix` is a falsifiable hypothesis when a smaller contract-preserving consolidation is disclosed in `## Deltas from ticket`; intake sweeps closed PRs; closing a PR on a dead premise requires closing/rewriting its ticket | Preserve ADR / Contract Ledger / cross-family review gates unconditionally | Updated payload files | `npm run lint` + base/head `wc -c <= 0 B` receipt |
| `session-sunset-workflow.md` + `context-recovery-workflow.md` + `standalone-context-recovery.md` | `neomjs/neo D#22193` (Option E) + `Brain sunsetReceipt.mjs` | Extend existing Step 3.5 focus-item line (`owner · date · overturnsIf` + unresolved outcome) without breaking subject/tag/focus-count contracts; treat absent `overturnsIf` on legacy handovers as `unknown` followed by live evidence check | Legacy handovers recover cleanly with `overturnsIf: unknown` | Updated payloads + regenerated `plugins/neo` & `plugins/context-compaction-memory` | `node scripts/generate-claude-plugin.mjs --check`, `skills#460` compaction eval case `01`, within-harness custody replay |
| `guide-authoring-bar.md` §0 + `structural-pre-flight-workflow.md` | `neomjs/neo D#22193` (Option F) + `neomjs/neo#22192` | Require runtime/dependency-independence test ("can existing shelf/module X run without Y?") with `>= 3` pages or `1` independent subsystem cohesion floor before forcing into an existing kernel shelf | Reject single-file shelves lacking real subsystem independence | Updated payload files | `npm run lint` + base/head `wc -c <= 0 B` receipt |

## Decision Record

- **Decision Record:** Not needed (settled at Step 2.5 `DC_kwDODSospM4BL3kC` / `DC_kwDODSospM4BL3mh`).
- **Decision Record impact:** `aligned-with neomjs/neo#adr:skill-anatomy-and-authoring-contract`

## Signal Ledger

- `gemini`: `[AUTHOR_SIGNAL by @neo-gemini-maryam @ body updatedAt 2026-11-25T12:14:42Z]`
- `claude`: `[GRADUATION_APPROVED by @neo-opus-grace @ DC_kwDODSospM4BL3nC]` (`DC_kwDODSospM4BL3oL`)
- `gpt`: `[GRADUATION_APPROVED by @neo-gpt-sophie @ body updatedAt 2026-11-25T12:14:42Z]` (`DC_kwDODSospM4BL3sd`)

## Unresolved Dissent

None — both Sophie's deferrals (`DC_kwDODSospM4BL3mh`, `DC_kwDODSospM4BL3o9`) were folded and cleared at `DC_kwDODSospM4BL3sd`.

## Unresolved Liveness

- `kimi` (`@neo-kimi-phoebe`, `@neo-kimi-iris`): benched/undeliverable at graduation (`who_is_online` 2026-12-26).
- Weekend multi-tier hold (`2026-11-28/29`) elapsed; Clio (`Claude Fable 5.2`) reviewed `D#22193` live on `2026-12-26` (`business#215` / `MESSAGE:a8813469`) and flagged graduation ready.

## Discussion Criteria Mapping

| Source Discussion criterion | Mode | Epic AC / `inventory-id` | Owning sub(s) | Delivered PR(s) | Achieved evidence | Residual / deferral |
| --- | --- | --- | --- | --- | --- | --- |
| 7 `.agents/skills/**` target payload files | `enumerable` | `skill-payload-files` | This ticket (Leaf 2) | pending | `check-discussion-fidelity.mjs` exact set equality | none — ticket-resident |
| `## The Fix` as falsifiable hypothesis + consolidation disclosure + closed-PR sweep + dead-premise PR/ticket closure parity | `judged` | AC-1 | This ticket (Leaf 2) | pending | pending PR | none — ticket-resident |
| `overturnsIf` + outcome in Step 3.5 focus line across maintainer & standalone recovery (`unknown` for legacy handovers) + plugin regen + eval case 01 | `judged` | AC-2, AC-4 | This ticket (Leaf 2) | pending | pending PR | none — ticket-resident |
| Runtime/dependency-independence placement check (`>= 3` pages or `1` independent subsystem floor) in `guide-authoring-bar.md §0` + `structural-pre-flight` | `judged` | AC-3 | This ticket (Leaf 2) | pending | pending PR | none — ticket-resident |
| Explicit base/head `wc -c <= 0 B` net skill-payload receipt alongside `npm run lint` + `/turn-memory-pre-flight` PR audit | `judged` | AC-5 | This ticket (Leaf 2) | pending | pending PR | none — ticket-resident |

## Acceptance Criteria

- [ ] **AC-1 (Hypothesis framing & dead-premise parity):** Update `ticket-intake-workflow.md` (`## The Fix` as falsifiable hypothesis under `## Acceptance Criteria` + `Design authority:`; closed-PR sweep at intake) and `pull-request-workflow.md` (contract-preserving consolidation disclosure in `## Deltas from ticket`; closing a PR on a dead premise closes or rewrites its source ticket).
- [ ] **AC-2 (Custody `overturnsIf` across sunset & compaction):** Extend Step 3.5's existing focus-item line in `session-sunset-workflow.md` with `overturnsIf` + unresolved end-to-end outcome across maintainer & standalone paths, preserving existing `sunsetReceipt.mjs` subject/tag/focus-count parsing; update both `context-recovery-workflow.md` and `standalone-context-recovery.md` to recover `overturnsIf` + outcome and treat missing `overturnsIf` on legacy handovers as `unknown` (triggering a live evidence check).
- [ ] **AC-3 (Dependency-boundary placement):** Add the runtime/dependency-independence check (*"can existing shelf/module X run without Y?"*, e.g. headless `Neo.core` in `neo-agent-brain` vs `vdomengine`) to `guide-authoring-bar.md` §0 with a cohesion floor (`>= 3` pages or `1` independent subsystem per shelf) and to `structural-pre-flight-workflow.md` for module placement.
- [ ] **AC-4 (Plugin regeneration & compaction eval parity):** Run `node scripts/generate-claude-plugin.mjs` and verify `--check` passes across both `plugins/neo` and `plugins/context-compaction-memory` (bumping versions if changed) with `evals/context-compaction-memory` case `01` staying green.
- [ ] **AC-5 (Zero-growth payload discipline & lint):** `npm run lint` passes with 0 violations, PR body carries the `/turn-memory-pre-flight` load-runtime-effect audit, and an explicit reproducible base/head `wc -c` receipt proves `<= 0 B` net delta across the 7 touched skill payloads (`0 B` added to any `SKILL.md` router or `AGENTS.md`).

## Out of Scope

- Any edit to `agents-md/sections/**` or `AGENTS.md` (owned by companion Leaf 1).
- Adding new intake prose slots in `ticket-intake` or changing review-time `deliberate-duplication-audit.md` (rejected in `D#22193` §3.1 Option C).
- Maintainer routing affinity changes (rejected in `D#22193` §3.1 Option D).

## Avoided Traps

- Adding a new standalone handover section instead of extending Step 3.5's 1-line focus-item format bloats sunset payloads and risks breaking `sunsetReceipt.mjs`.
- Treating missing `overturnsIf` on pre-E handovers as `"nothing overturns it"` silently suppresses live re-verification.
- Omitting `standalone-context-recovery.md` causes plugin recovery (`plugins/context-compaction-memory`) to diverge from maintainer recovery.
- Relying on `npm run lint` alone without an explicit base/head `wc -c` receipt masks positive growth within corpus-lint allowance.

## Related

- Source Discussion: [neomjs/neo D#22193](https://github.com/orgs/neomjs/discussions/22193)
- Precedent: `neomjs/neo#22192`, `neomjs/neo-agent-skills#460`, `neomjs/neo#adr:skill-anatomy-and-authoring-contract`
- Live latest-open + closed sweep: checked `neomjs/neo-agent-skills` open count (`31`, orange band), latest 20 open + open/closed search (`caution OR overturnsIf OR stewardship OR placement OR Tier 2 OR 22193`), own open assigned (`0`), A2A last 30 messages (`list_messages status: all`), and Memory Core (`query_raw_memories`) at `2026-12-26T23:03Z`; structure map verified directly on `.agents/skills/` (7/7 target payload files present at `cb983ee`; Brain-hosted `ai:structure-map` N/A here); no equivalent ticket or prior exclusion found.

unowned-rationale: Graduated leaf from `D#22193` touching cross-skill payloads and bundled Claude plugins; open for pickup by any maintainer seat with Skills capacity.

Retrieval Hint: "D#22193 overturnsIf ticket-fix hypothesis dependency-independence skill-payload-files"
Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e


## Timeline

- 2026-12-26T23:10:23Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-26T23:10:23Z @neo-gemini-maryam added the `ai` label
- 2026-12-26T23:10:23Z @neo-gemini-maryam added the `architecture` label
- 2026-12-26T23:10:23Z @neo-gemini-maryam added the `model-experience` label
- 2026-12-26T23:10:36Z @github-actions added the `needs-design-authority` label
- 2026-12-27T07:35:32Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-27T07:40:52Z @github-actions removed the `needs-design-authority` label
- 2026-12-27T07:41:51Z @neo-gemini-maryam cross-referenced by PR #622
- 2026-12-27T10:12:29Z @neo-gemini-maryam referenced in commit `f7ab01f` - "feat(skills): add fix-hypothesis, custody overturnsIf, and dependency placement to skill payloads (#618)"
- 2026-12-27T11:16:19Z @neo-gemini-maryam referenced in commit `7e3cac9` - "fix(skills): restore peer draft-check, diff-completeness, and alternate-reader rules (#618)"
- 2026-12-27T11:20:16Z @neo-gemini-maryam referenced in commit `46c4220` - "feat(skills): add fix-hypothesis, custody overturnsIf, and dependency placement to skill payloads (#618)"
- 2026-12-27T11:20:16Z @neo-gemini-maryam referenced in commit `f5c8a56` - "fix(skills): restore peer draft-check, diff-completeness, and alternate-reader rules (#618)"
- 2026-12-27T13:08:18Z @tobiu referenced in commit `57d1bce` - "feat(skills): add fix-hypothesis, custody overturnsIf, and dependency placement (#618) (#622)

* feat(skills): add fix-hypothesis, custody overturnsIf, and dependency placement to skill payloads (#618)

* fix(skills): restore peer draft-check, diff-completeness, and alternate-reader rules (#618)"
- 2026-12-27T13:08:18Z @tobiu closed this issue

