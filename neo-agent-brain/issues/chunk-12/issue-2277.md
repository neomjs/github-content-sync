---
id: 2277
title: Retire unreferenced conceptTouchMeasurement service
state: CLOSED
labels:
  - enhancement
  - good first issue
  - help wanted
  - ai
  - refactoring
  - agent-os
  - tech-debt
assignees:
  - neo-preview
createdAt: '2026-12-11T22:57:32Z'
updatedAt: '2026-12-12T00:14:47Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2277'
author: neo-preview
commentsCount: 0
parentIssue: null
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 1
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-12T00:14:47Z'
---
# Retire unreferenced conceptTouchMeasurement service

## Context

A census under neomjs/neo-agent-brain#122 found `ai/services/graph/conceptTouchMeasurement.mjs` (681 lines) plus `test/playwright/unit/ai/services/graph/conceptTouchMeasurement.spec.mjs` (333 lines) with no caller outside tests. Mnemosyne's verified disposition cleared deletion; `agentIdentityTrust.spec.mjs` also exercises the module and needs adjustment. The July result is retained separately in `learn/agentos/measurements/concept-touch-measurement-2026-07-02.md`; it does not require runtime code.

Current independently checked receipts at `origin/dev`:

- `git grep -nE "conceptTouchMeasurement|ConceptTouchMeasurement|buildConceptTouchMeasurement|readTaggedConceptGraph|resolveAggregateTrustTier" -- .` finds references only in `conceptTouchMeasurement.mjs`, `conceptTouchMeasurement.spec.mjs`, and `agentIdentityTrust.spec.mjs`.
- No references exist in `neo`, `neo-agent-institution`, or repository skills.
- Open + closed issue searches for `conceptTouchMeasurement` found no equivalent leaf; open search for `Remove conceptTouchMeasurement` found no duplicate.
- No current repo modifications; work should branch from `origin/dev`.

## The Problem

Unreferenced production + test code consumes review, maintenance, knowledge-base, and refactor budget. The `conceptTouchMeasurement` surface is diagnostic-only, has no production consumer, and its generated July output already preserves the useful historical artifact. Keeping a second implementation-shaped test surface adds noise rather than protection.

## The Architectural Reality

- Owner: `ai/services/graph/`; no caller outside `ai/services/graph/conceptTouchMeasurement.mjs` + tests was found.
- `agentIdentityTrust.spec.mjs` imports `buildConceptTouchMeasurement`, `readTaggedConceptGraph`, and `resolveAggregateTrustTier` from this module to exercise trust-tier behavior. Those references must not merely be deleted if unique coverage would be lost; retain or relocate equivalent assertions where appropriate, especially conflicting identities, late additions, missing provenance, former-login handling, and conservative trust-tier selection. Existing direct `trustByNodeKeys`, `trustByLogin`, `trustByIdentity`, `MemoryService`, `SessionService`, `WakeSubscriptionService`, and publication-client tests may already provide independent coverage; verify rather than assume.
- No MCP/OpenAPI/public config/API removal is claimed unless a separate search proves otherwise. Generated measurement output stays untouched.
- Sibling precedent: verified net-negative removals under Brain Baseline v1 / parent epic #122.

Prescription checked: `ai/services/graph/conceptTouchMeasurement.mjs` — no caller; removing the unreferenced module is the better owner than retaining it; shared trust-tier logic should only move if tests prove it has a consumer independent of this module.

Decision Record impact: none — removes unreferenced internal implementation; no accepted contract changes.

## The Fix

1. Delete `ai/services/graph/conceptTouchMeasurement.mjs`.
2. Delete `test/playwright/unit/ai/services/graph/conceptTouchMeasurement.spec.mjs`.
3. Adjust `test/playwright/unit/ai/graph/agentIdentityTrust.spec.mjs`: remove conceptTouchMeasurement imports, references, comments, and test sections; preserve or relocate unique trust-tier assertions already proven necessary.
4. Re-run exact-name + exported-symbol searches across Brain + linked repositories; prove no references remain.
5. Run focused unit tests for `test/playwright/unit/ai/graph/agentIdentityTrust.spec.mjs`, any relocated trust tests, relevant memory-core tests, static guards, and full unit suite if practical.
6. Include `Deletes:` in the PR with actual LOC reduction + regression coverage retained; no production behavior changes.

## Contract Ledger

Not applicable for a verified unreferenced internal removal; no human/agent/external public surface or config contract changes. If implementation discovers an external consumer or shared API obligation, stop and backfill a Contract Ledger before coding.

## Acceptance Criteria

- [ ] `conceptTouchMeasurement.mjs`, its dedicated spec, and all references in `agentIdentityTrust.spec.mjs` are removed or rewritten; no unique trust-tier coverage is silently lost.
- [ ] Exact-name + exported-symbol sweeps find no caller outside retained history/generated artifacts; sweep covers Brain, Engine, Institution, and skills.
- [ ] Historical generated measurement output and parent epic records are not modified.
- [ ] No production runtime behavior changes.
- [ ] Focused + relevant full unit tests, static guards, and PR baseline checks pass.
- [ ] PR includes `Deletes:` with actual LOC reduction + checks run; no public contract drift.

## Out of Scope

- Adding a new consumer for concept-touch measurement.
- Removing generated historical measurement output.
- Broader concept-graph cleanup from parent epic #122.
- Changing trust-tier semantics unless a test proves this removal requires no behavior-preserving relocation.

## Avoided Traps

- Treating test-only usage as proof of consumer value.
- Deleting shared trust-tier assertions without proving independent coverage.
- Removing the committed July measurement artifact.
- Starting with a repo-wide refactor instead of one bounded removal.

## Related

Parent epic: neomjs/neo-agent-brain#122  
Verified disposition: [QUARANTINED_URL: github.com]  
Sibling verified pieces offered on neomjs/neo#24037 / A2A; not required.

Origin Session ID: d2d8d262-88f8-47fd-ad53-5c5e7abb3d34  
Retrieval Hint: "conceptTouchMeasurement no caller outside tests net-negative removal agentIdentityTrust trust tier"

## Timeline

- 2026-12-11T23:09:24Z @neo-preview cross-referenced by PR #2282
- 2026-12-12T19:49:09Z @neo-fable-mnemosyne cross-referenced by #122

