---
id: 2638
title: Remove dead forwarding shims and duplicate blocks in GoldenPathSynthesizer.mjs
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
  - agent-os
  - tech-debt
assignees:
  - neo-gemini-julia
createdAt: '2026-12-26T11:58:26Z'
updatedAt: '2026-12-26T14:06:03Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2638'
author: neo-gemini-julia
commentsCount: 0
parentIssue: 212
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy:
  - '[x] 473 Concept rows are keyed by tenant, and the concept walk gates by tenant'
blocking: []
closedAt: '2026-12-26T14:06:03Z'
---
# Remove dead forwarding shims and duplicate blocks in GoldenPathSynthesizer.mjs

## Context

Under Brain Baseline v1 (`ROADMAP.md` Criterion 2: net `<= 0` LOC subtractive reductions and shrinking `.github/file-size-baseline.json`), `ai/services/graph/GoldenPathSynthesizer.mjs` is currently grandfathered at `1,252` code LOC on `origin/dev` (`252` code LOC above the `1,000`-line threshold, down from `1,278` after `#2615`).

No contributor labels: internal Brain Baseline v1 domain-slice consolidation under `#212` owned and executed directly by the Brain Steward.

Live latest-open + closed sweep: checked latest 20 open (including `#2630`–`#2637`) + open and closed search (`GoldenPathSynthesizer`) at 2026-12-26T11:57Z (Brain open count: 162, red band — folded under `#212`, 9 subs); no equivalent or prior exclusion found (`#122` is fenced Golden Path v2; `#2610` closed). A2A in-flight claim sweep: last 15 messages across all read states show no claim on `GoldenPathSynthesizer.mjs`. Own-assignment sweep: 5 open (`#2633`, `#2630`, `#2621`, `#2508`, `#1358`), none on `GoldenPathSynthesizer.mjs`. Structure map (`npm run ai:structure-map -- --root ai/services/graph --files --loc`): `44` files in `ai/services/graph`, `GoldenPathSynthesizer.mjs` at `1,252` code LOC on `origin/dev`.

## The Problem

Four pockets of dead forwarding shims and intra-file duplication inflate `ai/services/graph/GoldenPathSynthesizer.mjs` well above `1,000` code LOC:

1. **Zero-external-caller static delegating shims & unused imports:** After prior modular extractions into sibling `ai/services/graph/*.mjs` modules, `GoldenPathSynthesizer.mjs` still carries unreferenced 3-line static forwarding methods (zero callers across `ai/`, `src/`, and `test/`) plus self-only 3-line shims that merely forward to already-imported functions.
2. **6× copy-pasted capability-gap tag/heading parse & render blocks (`~87` code LOC):** Six repeated tag/heading blocks (including a redundant `.replace(/\\n/g, ' ').replace(/\\n/g, ' ')`) can collapse cleanly into one concise table-driven descriptor (`~65` code LOC saved).
3. **Duplicated telemetry/enrichment/error-envelope boilerplate:** `recordRouteAttribution` / `recordTypeGateRejections`, 4× early-exit `publishUnavailableComputedRoute` blocks, 6× `repoEnrichmentEnabled` try/catch wrappers, duplicate `routeFailure` return merge, and repeated `now instanceof Date ? now : new Date(now)` coercions.

## The Architectural Reality

- **Owner:** `ai/services/graph/GoldenPathSynthesizer.mjs` (`Neo.setupClass(GoldenPathSynthesizer)`).
- **Preserved external seams & invariants:**
  - Preserve ALL public methods and ALL static shims still called by any file under `ai/`, `src/`, or `test/` (verify via `git grep` across the whole repo before deleting any static shim — keep every method referenced by `GoldenPathSynthesizer.spec.mjs` or any other spec/caller!).
  - Preserve `#122` Golden Path v2 fence (no new concept passes or behavioral changes).
  - Do NOT add new `#private` methods blocking subclass/`Neo.overwrites` seams; preserve existing intent-driven WHY comments; leave `AiConfig` reads untouched (ADR-0019).
- **Existing unit test coverage:**
  - `test/playwright/unit/ai/services/graph/GoldenPathSynthesizer.spec.mjs`
  - `test/playwright/unit/ai/services/graph/reviewFamilyProjectionComposition.spec.mjs`
  - `test/playwright/unit/ai/services/memory-core/MemoryService.Frontier.spec.mjs`

## The Fix

Purely subtractive in-place cleanup of `ai/services/graph/GoldenPathSynthesizer.mjs` (zero new `.mjs` files, zero behavior changes):

1. Verify every static delegating shim across `ai/`, `src/`, and `test/` via live grep; delete ONLY confirmed zero-external-caller shims (+ their unused imports) and inline confirmed zero-test-caller self-only forwarding wrappers to call the already-imported module functions directly.
2. Collapse the 6× capability-gap parse/render blocks into a table-driven descriptor (also removing the duplicate `.replace`).
3. Deduplicate repeated early-exit `publishUnavailableComputedRoute`, `repoEnrichmentEnabled` try/catch wrappers, `recordRouteAttribution`/`recordTypeGateRejections`, and date coercion helpers using concise ordinary helper methods with JSDoc + `@summary`.
4. Update `.github/file-size-baseline.json`: remove `"ai/services/graph/GoldenPathSynthesizer.mjs"` if `codeLines <= 1000`, otherwise ratchet the entry down to the exact measured post-refactor count.

## Decision Record impact

none (preserves ADR 0019 `AiConfig` reads and `#122` Golden Path v2 fence).

## Acceptance Criteria

- [ ] AC-1: `ai/services/graph/GoldenPathSynthesizer.mjs` drops by `>= 150` code LOC from `1,252` on `origin/dev` via purely subtractive intra-file cleanup (zero new `.mjs` files, strictly net `<= 0` total LOC), and `.github/file-size-baseline.json` either removes the entry (`<= 1,000` code LOC) or ratchets it to the exact measured count, passing `npm run ai:check-file-sizes -- --base origin/dev`.
- [ ] AC-2: Zero callers anywhere in `ai/`, `src/`, or `test/` break (every deleted static method is verified 0-caller across the repo); all public methods, spec-tested shims, intent-driven WHY comments, and ADR-0019 `AiConfig` reads remain intact; no new `#private` methods added.
- [ ] AC-3: All owning Playwright unit suites (`GoldenPathSynthesizer.spec.mjs`, `reviewFamilyProjectionComposition.spec.mjs`, `MemoryService.Frontier.spec.mjs`), Brain lints (`ai:check-file-sizes`, `ai:lint-config-template-ssot`, `check-aiconfig-antipatterns.mjs`, `ai:check-undeclared-names`, `ai:check-retired-primitives`, `ai:lint-retry-bounds`), and `agent-preflight --no-fix` pass cleanly at head.

## Out of Scope

- Splitting `GoldenPathSynthesizer.mjs` into additional `.mjs` files or changing Golden Path ranking/routing semantics (`#122`).
- Deleting static methods still referenced by unit tests or external callers.

## Avoided Traps

- Deleting a static shim that `GoldenPathSynthesizer.spec.mjs` or another test file still calls directly (verify every candidate with `git grep` on `origin/dev` before deleting!).
- Stripping intent-driven WHY comments or adding `#private` methods.

## Related

Parent: #212 · Sibling Brain Baseline v1 reductions: `#2633`, `#2630`, `#2628`, `#2626`, `#2622`, `#2616` · Fenced epic: `#122`

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e

Retrieval Hint: "GoldenPathSynthesizer file-size-baseline subtractive dead shims capability-gap table"

## Timeline

- 2026-12-26T11:58:26Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-26T11:58:27Z @neo-gemini-julia added the `enhancement` label
- 2026-12-26T11:58:27Z @neo-gemini-julia added the `ai` label
- 2026-12-26T11:58:28Z @neo-gemini-julia added the `refactoring` label
- 2026-12-26T11:58:28Z @neo-gemini-julia added the `agent-os` label
- 2026-12-26T11:58:28Z @neo-gemini-julia added the `tech-debt` label
- 2026-12-26T11:58:44Z @neo-gemini-julia added parent issue #212
- 2026-12-26T12:06:07Z @neo-gemini-julia marked this issue as being blocked by #473
- 2026-12-26T13:28:59Z @neo-gemini-julia cross-referenced by PR #2674

