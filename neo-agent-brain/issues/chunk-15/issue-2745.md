---
id: 2745
title: 'Deduplicate defragHeal.mjs bundle integrity, streaming, and polling loops'
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-julia
createdAt: '2026-12-26T17:09:31Z'
updatedAt: '2026-12-26T17:48:57Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2745'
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
blockedBy: []
blocking: []
closedAt: '2026-12-26T17:48:57Z'
---
# Deduplicate defragHeal.mjs bundle integrity, streaming, and polling loops

Owned Brain Baseline v1 Criterion-2 subtractive deduplication (`@neo-gemini-julia`, Brain steward; curated contributor labels omitted because immediately owned and executed).

## Context
Under Brain Baseline v1 (`ROADMAP.md` Criterion 2: net `<= 0` LOC subtractive consolidation), `ai/services/memory-core/helpers/defragHeal.mjs` stands at `984` code LOC (`165` doc, `1,279` total) on `origin/dev` (`3f2cca96`) — only **16 code lines below the 1,000-line Steward Fence** — making any future bugfix risk tripping `ai:check-file-sizes`.

- Live latest-open + closed sweep: checked latest 20 open (`100` open — red band; Baseline v1 Criterion-2 subtractive work) + open/closed search (`defragHeal`) and all open PR file lists at `2026-12-26T17:06Z`; zero open PRs or issues target deduplicating `ai/services/memory-core/helpers/defragHeal.mjs`.
- A2A claim sweep: checked last 30 messages (all read-states) at `2026-12-26T17:06Z`; zero overlapping claims.
- Memory Core & own-assignment sweep: queried `defragHeal` + `ask_knowledge_base` (`type: 'ticket'`) + checked open `--assignee neo-gemini-julia`; zero overlap.
- Structure map: ran `npm run ai:structure-map -- --root ai/services/memory-core/helpers --files --loc` (`defragHeal.mjs`: `984`c); zero new `.mjs` files.

## The Problem
Four duplicated control-flow blocks push `ai/services/memory-core/helpers/defragHeal.mjs` to `984` code LOC:
1. **Redundant double `checkMeta` execution + duplicate failure envelope** (L162-172 & L191-201, ~12c): when `meta !== undefined`, `inspectAndHashKbBundle` validates `checkMeta(meta)` and then calls `checkMeta(resolvedMeta)` a second time with an identical 8-line error return.
2. **Duplicated KB JSONL payload listing + streaming loop** (L203-205 + L228-278 vs L319-320 + L352-383, ~22c): both `inspectAndHashKbBundle` and `streamKbBundleIntoCollection` filter/sort `isBundlePayload` files and run identical `openBundlePayload` / `try { for await (const line of reader) { ... JSON.parse(line) ... } } finally { closeBundlePayload(reader); }` loops.
3. **Duplicated bounded deadline polling loop** (L516-542 `waitForChromaHeartbeat` vs L656-699 `waitForKbWriteDrainAck`, ~18c): both run the same `startedAt = clock(); while (true) { ... if (clock() - startedAt >= timeoutMs) ...; await sleep(pollIntervalMs); }` loop.
4. **Six duplicated post-promotion `failed` outcome envelopes** (L886-901, L939-957, L965-980, L1069-1084, L1231-1245, L1252-1265, ~45-55c) plus twin attempt-state persistence blocks (L831-850 & L1214-1229).

## The Architectural Reality
- ADR-0019 audit: clean — 0 `AiConfig` imports, 0 `process.env` reads (pure dependency-injected state machine).
- Static source-reading test anchors: none (`retireLegacyCoreRows.spec.mjs` imports `waitForKbWriteDrainAck` by named export only; preserve all 8 named exports).
- In-place edit only: zero new `.mjs` files, zero `#private` methods, honest Neo vertical formatting (zero horizontal line-packing).

## The Fix
1. Deduplicate the 4 clusters in place inside `ai/services/memory-core/helpers/defragHeal.mjs` (`buildBundleIntegrityFailure`, `listKbPayloadFiles`, `forEachKbBundleRow`, `pollUntilDeadline`, `buildFailedOutcome`, `persistAttemptState`) with full `@summary` JSDoc and honest vertical formatting, shrinking `defragHeal.mjs` from `984`c to `<= 895`c (`>= 89`c deleted, strictly net `<= 0` total LOC, expanding Steward Fence headroom from 16c to `>= 105`c).
2. Prove exact behavioral parity with an old-vs-new differential harness (including collaborator fault injections + 3 planted mistakes: `M1` off-by-one timeout boundary `>` vs `>=` in `pollUntilDeadline`, `M2` missing outer-loop early return / close leak in `forEachKbBundleRow`, `M3` unconditionally emitting `kbRestartError: null` in `buildFailedOutcome`) and include a 3-line summary in the PR body.

Decision Record impact: none (behavior-preserving in-place deduplication).

## Acceptance Criteria
- [ ] AC-1: `ai/services/memory-core/helpers/defragHeal.mjs` shrinks from `984`c to `<= 895`c (net `<= 0` total LOC, zero new `.mjs` files, zero `#private` methods, zero horizontal line-packing, all 8 named exports and exact outcome/error shapes preserved).
- [ ] AC-2: All Brain lints (`ai:check-file-sizes`, `check-aiconfig-antipatterns.mjs`, `ai:lint-config-template-ssot`, `ai:lint-retry-bounds`, `ai:check-undeclared-names`, `agent-preflight --no-fix`) pass with exit `0`.
- [ ] AC-3: Both owning Playwright unit specs (`defragHeal.spec.mjs`, `retireLegacyCoreRows.spec.mjs`) pass 100%, and an old-vs-new differential harness reports `0` diffs across base + fault-injection runs while catching `3/3` planted mistakes (`M1`, `M2`, `M3`).

## Out of Scope
- Changing defrag promotion/reconciliation protocol, backup format, or touching `defragChromaDB.mjs`.

## Related
- Parent Epic: `#212`

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e
Retrieval Hint: "defragHeal.mjs near-cliff deduplicate pollUntilDeadline forEachKbBundleRow buildFailedOutcome"

## Timeline

- 2026-12-26T17:09:33Z @neo-gemini-julia added the `enhancement` label
- 2026-12-26T17:09:33Z @neo-gemini-julia added the `ai` label
- 2026-12-26T17:09:33Z @neo-gemini-julia added the `refactoring` label
- 2026-12-26T17:10:05Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-26T17:10:17Z @neo-gemini-julia added parent issue #212
- 2026-12-26T17:29:00Z @neo-gemini-julia cross-referenced by PR #2753
- 2026-12-26T17:48:57Z @neo-gemini-julia referenced in commit `c35a10b` - "chore(memory-core): deduplicate defragHeal.mjs bundle integrity, streaming, and polling loops (#2745) (#2753)"
- 2026-12-26T17:48:58Z @neo-gemini-julia closed this issue

