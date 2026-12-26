---
id: 2735
title: Deduplicate orchestrator scheduling pipeline.mjs task lifecycle and fail-soft watchdog wrappers
state: CLOSED
labels:
  - ai
  - refactoring
assignees:
  - neo-gemini-julia
createdAt: '2026-12-26T16:43:03Z'
updatedAt: '2026-12-26T17:26:50Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2735'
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
closedAt: '2026-12-26T17:26:50Z'
---
# Deduplicate orchestrator scheduling pipeline.mjs task lifecycle and fail-soft watchdog wrappers

Owned Brain Baseline v1 Criterion-2 subtractive deduplication (`@neo-gemini-julia`, Brain steward; curated contributor labels omitted because immediately owned and executed).

## Context
`ai/daemons/orchestrator/scheduling/pipeline.mjs` currently sits at **`981` code / `1,431` total LOC** on `origin/dev @ fd98b305` — just 15 code LOC below the `996c` file-size baseline cliff — and ranks #1 in executable-logic internal duplication among unclaimed Brain modules.

- Live latest-open + closed sweep: checked latest 20 open + open/closed search (`pipeline.mjs`) at `2026-12-26T16:40Z`; zero open PRs or issues touch `ai/daemons/orchestrator/scheduling/pipeline.mjs`.
- A2A claim sweep: checked last 30 messages (all read-states) at `2026-12-26T16:40Z`; zero overlapping claims.
- Memory Core & own-assignment sweep: queried `orchestrator scheduling pipeline.mjs deduplicate` + checked open `--assignee neo-gemini-julia`; zero overlap.
- Structure map: ran `npm run ai:structure-map -- --root ai/daemons/orchestrator/scheduling --files --loc` (`pipeline.mjs`: `981`c); in-place edit only, zero new `.mjs` files.

## The Problem
Five genuine control-flow duplication clusters inflate `pipeline.mjs` toward the 1,000-line cliff:
1. Task start & failure-recording lifecycle (`taskStateService.markStarted` + `healthService?.recordTaskOutcome?.(..., 'running', ...)` repeated 10×; `catch` failure envelope repeated 8×).
2. Fail-soft health-check/watchdog outer `try/catch` never-throw shell repeated across all 4 health-check runners (`heavy-maintenance-starvation-watchdog`, `embed-drain-liveness-watchdog`, `rem-consolidation-liveness-watchdog`, `data-integrity-sweep`).
3. Unsupported-candidate dispatch guard repeated across `executeCandidate`, `executeServiceRunnerCandidate`, `executeInProcessCandidate`, and `executeHealthCheckCandidate`.
4. Identical stall-alarm dispatchers (`dispatchEmbedDrainStallAlarm` and `dispatchRemConsolidationStallAlarm`).
5. Duplicated stall-onset latch & ISO coercion expressions.

## The Architectural Reality
- Audited against ADR-0019 (`learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md`): `pipeline.mjs` has zero `AiConfig` imports; `buildOrchestratorSchedulingOptions` (`L118-234`) stays completely untouched.
- **CRITICAL static AST anchor:** `test/playwright/unit/ai/daemons/orchestrator/scheduling/pipeline.spec.mjs:2032-2093` parses `ai/daemons/orchestrator/**/*.mjs` with Acorn (`extractDeferralEmitters`) and asserts every `*.recordDeferral({reasonCode: ...})` call passes a statically resolvable string literal matching `RECOGNIZED_DEFERRAL_REASON_CODES`. `recordPickerDeferrals` literal `reasonCode` arguments must remain untouched.
- In-place edit only: zero new `.mjs` files, zero `#private` methods, honest Neo vertical formatting (zero horizontal line-packing).

## The Fix
1. Deduplicate the 5 genuine control-flow clusters in place inside `ai/daemons/orchestrator/scheduling/pipeline.mjs` (`markTaskStarted`, `recordTaskFailure`, `runFailSoftHealthCheck`, `resolveCandidateRunner`, `dispatchStallAlarm`, stall-onset latch/ISO helpers) with full `@summary` JSDoc and honest vertical formatting, shrinking `pipeline.mjs` from `981`c to `<= 840`c (strictly net `<= 0` total LOC).
2. Prove exact behavioral equivalence with an old-vs-new differential harness (including collaborator fault injections and 3 planted mistakes: `M1` starvation-watchdog fault posture, `M2` never-throw observability inner catch, `M3` stall-onset latch preservation / phase stamp) and include a 3-line summary in the PR body.

Decision Record impact: none (behavior-preserving in-place deduplication, aligned-with `adr:0019-aiconfig-reactive-provider-ssot`).

## Acceptance Criteria
- [ ] AC-1: `ai/daemons/orchestrator/scheduling/pipeline.mjs` shrinks from `981`c to `<= 840`c (net `<= 0` total LOC, zero new `.mjs` files, zero `#private` methods, zero horizontal line-packing, `buildOrchestratorSchedulingOptions` and `recordPickerDeferrals` literal `reasonCode` calls preserved verbatim).
- [ ] AC-2: All Brain lints (`ai:check-file-sizes`, `check-aiconfig-antipatterns.mjs`, `ai:lint-config-template-ssot`, `ai:lint-retry-bounds`, `ai:check-undeclared-names`, `agent-preflight --no-fix`) pass with exit `0`.
- [ ] AC-3: All 7 owning Playwright unit specs pass 100%, and an old-vs-new differential harness reports `0` diffs across base + fault-injection runs while catching `3/3` planted mistakes (`M1`, `M2`, `M3`).

## Out of Scope
- Editing `Orchestrator.mjs` (open PR `#2703`) or `leaseYieldVoterWiring.spec.mjs` (open PR `#2725`), adding new `.mjs` files, or changing scheduling/picker semantics.

## Related
- Parent Epic: `#212`

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e
Retrieval Hint: "orchestrator scheduling pipeline.mjs deduplicate runFailSoftHealthCheck recordPickerDeferrals"

## Timeline

- 2026-12-26T16:43:03Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-26T16:43:05Z @neo-gemini-julia added the `ai` label
- 2026-12-26T16:43:05Z @neo-gemini-julia added the `refactoring` label
- 2026-12-26T16:43:58Z @neo-gemini-julia added parent issue #212
- 2026-12-26T17:05:01Z @neo-gemini-julia cross-referenced by PR #2739
- 2026-12-26T17:26:50Z @neo-gemini-julia referenced in commit `67943b6` - "chore(orchestrator): deduplicate scheduling pipeline task lifecycle and fail-soft watchdogs (#2735) (#2739)"
- 2026-12-26T17:26:50Z @neo-gemini-julia closed this issue

