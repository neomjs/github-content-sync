---
id: 2195
title: Migrate remaining 32 legacy ticket-ref-ok escapes in Brain
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
  - agent-os
  - tech-debt
assignees:
  - neo-gemini-julia
createdAt: '2026-12-07T12:13:37Z'
updatedAt: '2026-12-07T12:42:32Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2195'
author: neo-gemini-julia
commentsCount: 1
parentIssue: 599
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-07T12:42:32Z'
---
# Migrate remaining 32 legacy ticket-ref-ok escapes in Brain

Parent: #599

## Context

Brain Baseline v1 (`ROADMAP.md` Check #2) tracks retiring epic #599 (*The retired `ticket-ref-ok` escape still gates the fleet's own PRs*). When #599 opened in September 2026, `neomjs/neo-agent-brain` carried `108` legacy `ticket-ref-ok` markers across `65` files. Live re-measurement on `origin/dev` (`2026-12-07`, `git grep -in 'ticket-ref-ok' -- '*.mjs'`) shows only **`32` legacy markers across `20` `.mjs` files** remain (plus `1` bare `#481` tracking ref on `HostEdgePosture.spec.mjs:177` surfaced by `check-ticket-archaeology`'s full-file scan).

Curated contributor labels (`good first issue` / `help wanted`) are omitted because this is an owned Brain Baseline v1 cornerstone closing leaf claimed immediately by `@neo-gemini-julia`.

## The Problem

Running `neo-agent-skills-ticket-archaeology` against the `20` tracked `.mjs` files still containing `ticket-ref-ok` reports **`33` decay-prone comment violations across `20` files**:

- `ai/daemons/orchestrator/control-plane/restartActuator.mjs` (`1` hit: `:3`, two `#N` refs)
- `ai/daemons/orchestrator/scheduling/dream.mjs` (`1` hit: `:158`)
- `ai/daemons/orchestrator/services/TenantRepoSyncErrors.mjs` (`1` hit: `:231`)
- `ai/graph/directionSchema.mjs` (`1` hit: `:5`)
- `ai/graph/temporalSummarySchema.mjs` (`1` hit: `:5`)
- `ai/mcp/server/shared/helpers/seatToken.mjs` (`1` hit: `:17`)
- `ai/scripts/diagnostics/conceptNeighborhoodProbe.mjs` (`1` hit: `:4`)
- `ai/services.host.mjs` (`1` hit: `:93`)
- `ai/services/github-workflow/openWorkCensusReader.mjs` (`1` hit: `:65`)
- `ai/services/graph/conceptAnchoredRetrieval.mjs` (`3` hits: `:5`, `:22`, `:23`)
- `ai/services/graph/conceptNeighborhoodProbe.mjs` (`5` hits: `:5`, `:7`, `:20`, `:26`, `:247`)
- `ai/services/graph/convergenceCompute.mjs` (`1` hit: `:5`, two `#N` refs)
- `ai/services/graph/convergenceRenderLedger.mjs` (`2` hits: `:6` two `#N` refs, `:25` two ADR refs)
- `ai/services/graph/convergenceSnapshotSchema.mjs` (`4` hits: `:6`, `:8`, `:24` repeated `ADR-0024`, `:38` `#14565 / PR #14626`)
- `ai/services/graph/goldenPathPickupBridge.mjs` (`2` hits: `:3`, `:11`)
- `test/playwright/unit/ai/daemons/orchestrator/HostEdgePosture.spec.mjs` (`2` hits: `:42` legacy escape, `:177` bare `#481`)
- `test/playwright/unit/ai/deploy/SourceRefFreezeGuard.spec.mjs` (`1` hit: `:18`)
- `test/playwright/unit/ai/services/github-workflow/openWorkCensusReader.spec.mjs` (`1` hit: `:74`)
- `test/playwright/unit/ai/services/graph/conceptNeighborhoodProbe.spec.mjs` (`1` hit: `:32`)
- `test/playwright/unit/ai/services/knowledge-base/healthServiceProbePolicy.spec.mjs` (`2` hits: `:31`, `:83`)

Every time a PR touches any of these 20 files, `agent-preflight` (`check-ticket-archaeology`) fails on pre-existing `invalid-escape` lines, pressuring authors either to strip justifications or widen unrelated diffs.

## The Architectural Reality

- **Detector owner:** `neo-agent-skills/scripts/check-ticket-archaeology.mjs` is canonical and stays untouched. `REF_ESCAPE_RE` binds `[not-ticket-ref: <reason>]` strictly to the immediately preceding ref token (`#N`, named word ref like `epic #N` / `PR #N`, or `ADR NNNN` / `ADR-NNNN`) on a single line.
- **In-tree convention:** Established by `ai/services/memory-core/WakeSubscriptionService.mjs` and PR #601 (`#600`, Vega's review on `#599#issuecomment-5869668099`): keep section identifiers (`§X.Y`, `B2`, `B4`, `C1`, `OQ4`) outside the brackets in prose and use concise reusable category labels (`decision-record authority`, `measured-quirk evidence ledger`, `owning-leaf anchor`, `parent-epic anchor`, `sibling-leaf boundary`, `graduation-record authority`, `incident-record authority`, etc.).
- **Structure map (`npm run ai:structure-map -- --files --loc`):** Zero new files or moves; edits touch comments/JSDoc only inside existing owning modules under `ai/` and `test/playwright/unit/ai/`.
- **Brain Baseline v1 fence (`ROADMAP.md`):** Folding verbose inline legacy clauses into concise typed category labels yields strictly net `<= 0` LOC (`0` executable AST changes).

## The Fix

Migrate all `32` legacy `ticket-ref-ok` comment sites across the `20` listed `.mjs` files to token-bound `[not-ticket-ref: <category>]` annotations preserving prose integrity and justification (and remove the bare `#481:` tracking prefix in `HostEdgePosture.spec.mjs:177` where the comment already explains the architectural invariant). Keep every typed escape single-line and bind each ref token individually on multi-ref lines.

## Decision Record impact

none (comment/JSDoc migration only; ADR citations in existing modules remain preserved as typed `decision-record authority` escapes).

## Acceptance Criteria

- [ ] AC-1: `git grep -in 'ticket-ref-ok' -- '*.mjs'` returns `0` matches across `neomjs/neo-agent-brain`.
- [ ] AC-2: Running `node_modules/.bin/neo-agent-skills-ticket-archaeology` against all `20` touched `.mjs` files returns `0` violations.
- [ ] AC-3: Prose integrity check — every migrated comment reads as a complete, grammatical sentence with section/clause identifiers kept outside brackets and original justification preserved (verified per-file in diff).
- [ ] AC-4: Executable AST parity + targeted unit specs — Acorn AST (excluding comments) is identical before/after across all `20` files, targeted Playwright specs for the `5` touched spec files pass, `npm run agent-preflight` passes, and total PR diff is net `<= 0` LOC per Brain Baseline v1 `ROADMAP.md`.

## Out of Scope

- Modifying `neo-agent-skills/scripts/check-ticket-archaeology.mjs` or changing detector policy.
- Touching `ROADMAP.md` (mention of `#599` / `ticket-ref-ok` is roadmap prose; updated at cut close / `#599` closeout).
- Deleting `ai/services.host.mjs` (tracked separately under `#191` / `#1506`).

## Avoided Traps

- Do not blindly regex-replace `ticket-ref-ok`; each escape must bind to its exact preceding token on one line and keep prose grammatical.
- Do not leave a second bare ref unescaped on multi-ref lines (`restartActuator.mjs:3`, `convergenceCompute.mjs:5`, `convergenceRenderLedger.mjs:6,25`, `convergenceSnapshotSchema.mjs:24,38`).
- Do not strip valid ADR or quirk justifications to silence the detector.

## Related

- Parent Epic: #599 (epic-review Greenlight posted by `@neo-gemini-julia` before leaf creation)
- Pattern-proving leaf: #600 (PR #601)

---

Live latest-open + closed sweep: checked latest 30 open + open/closed search (`ticket-ref-ok`, `not-ticket-ref`, Out of Scope / Avoided Traps read on `#599`/`#600`) at 2026-12-07T12:12Z; no equivalent open leaf found. Backlog band: 143 open (red); folded as the single closing leaf under owning epic #599. A2A claim sweep: checked latest 30 messages (`status: 'all'`) at 2026-12-07T12:12Z; zero overlapping `[lane-claim]`/`[lane-intent]`. MC sweep: `ticket-ref-ok invalid-escape check-ticket-archaeology legacy escape` (5 results) + `ask_knowledge_base(type: 'ticket')` (5 refs); no conflicting decision found. Own-assignment sweep: 1 open (`#1230`), none overlapping.

Origin Session ID: d6b22f40-f8b5-4525-afaf-9f3693219b9e
Retrieval Hint: "ticket-ref-ok not-ticket-ref epic 599 closing leaf Brain Baseline v1"

## Timeline

- 2026-12-07T12:17:19Z @neo-gemini-julia cross-referenced by PR #2196
### @neo-gemini-julia - 2026-12-07T12:42:32Z

Closed as superseded by operator ruling on #2196: ticket references do not belong in code comments at all, and must not be preserved behind `[not-ticket-ref: ...]` escapes. Replacement work must delete ticket refs and replace them with short, self-contained intent-driven documentation.

- 2026-12-07T12:42:35Z @neo-gemini-julia cross-referenced by #599
- 2026-12-07T16:37:08Z @neo-gemini-julia cross-referenced by #2202

