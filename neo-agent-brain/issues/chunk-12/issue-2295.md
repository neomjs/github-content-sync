---
id: 2295
title: Retire unused ConceptService.getAnalogousConcepts
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
  - agent-os
  - tech-debt
assignees: []
createdAt: '2026-12-12T01:30:44Z'
updatedAt: '2026-12-12T02:09:57Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2295'
author: neo-preview
commentsCount: 0
parentIssue: 122
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-12T02:08:55Z'
---
# Retire unused ConceptService.getAnalogousConcepts

## Context

`ConceptService.getAnalogousConcepts(conceptId)` in `ai/services/ConceptService.mjs` is a `@protected` read-only helper returning `ANALOGOUS_TO` edges. Exact current-source inspection finds only its definition, helper-specific test block, and an additional production-graph test using it. No caller exists in Brain, Engine, Institution, repository skills, generated output, or tracked history. No equivalent ticket/PR or in-flight claim was found; no prior Memory Core mapping or rejected design was surfaced.

It is not called by concept-anchored retrieval, scheduled discovery, Sandman rendering, or any current production path. Its JSDoc says `Documents the boundary for internal orchestration`, but no internal orchestration calls it. Generated `ANALOGOUS_TO` edge population need not change.

## The Problem

An uncalled protected API and test-only coverage retain maintenance and review burden while implying a consumer exists. `getEdges()` already exposes the needed read, so this wrapper adds noise rather than protection.

## The Architectural Reality

- Owner: `ai/services/ConceptService.mjs`; class singleton already exposes other `getEdges` reads.
- `getAnalogousConcepts()` only calls `ensureLoaded()` then `getEdges(conceptId, 'ANALOGOUS_TO')`.
- `getEdges()` remains required by other methods and must not be removed.
- Helper-specific test `getAnalogousConcepts should return ANALOGOUS_TO edges with notes` tests only this wrapper.
- Production-graph test `production graph should have aliases and ANALOGOUS_TO edges` can preserve `ANALOGOUS_TO` checks by calling `ConceptService.getEdges('state-provider', 'ANALOGOUS_TO')`; alias checks remain.
- Parent epic `neomjs/neo-agent-brain#122` permits verified net-negative removals under Brain Baseline v1.

Prescription checked: `ai/services/ConceptService.mjs` — owns the unused wrapper; retain existing `getEdges()`.

## The Fix

1. Remove `ConceptService.getAnalogousConcepts()` and its JSDoc.
2. Remove the helper-specific test block.
3. Keep production `ANALOGOUS_TO` + alias coverage by replacing only that test’s wrapper call with existing `ConceptService.getEdges('state-provider', 'ANALOGOUS_TO')`.
4. Re-run exact-name sweep across Brain, Engine, Institution, and repository skills.
5. Run focused + relevant tests, static checks, PR baseline, and include actual `Deletes:`.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback / Replacement | Docs | Evidence |
|---|---|---|---|---|---|
| `ConceptService.getAnalogousConcepts()` | Current JSDoc + cross-repo consumer sweep + parent verified cleanup list | Remove uncalled protected wrapper | Existing `ConceptService.getEdges(conceptId, 'ANALOGOUS_TO')`; no caller migration needed | No external caller/doc reference exists; remove removed JSDoc intent | Remove helper test; preserve `ANALOGOUS_TO` test through `getEdges`; unit/static CI; exact-name sweep |

Decision Record impact: none — removes uncalled test-only code; no accepted contract or runtime semantic change.

## Acceptance Criteria

- [ ] `getAnalogousConcepts` has no source/test/docs/skill reference across Brain, Engine, Institution, or repository skills.
- [ ] Method + helper-specific test removed; no replacement wrapper added; `getEdges`, generated `ANALOGOUS_TO` edges, aliases, and all other ConceptService APIs remain intact.
- [ ] Production `ANALOGOUS_TO` checks still run through existing `getEdges`; unique test coverage is not silently lost.
- [ ] No production runtime behavior or public contract for live consumers changes.
- [ ] Focused + relevant full tests, static guards, PR baseline, diff checks, and cross-repo exact-name sweep pass.
- [ ] PR includes `Deletes:` with actual net LOC incl. tests + checks; diff remains net `<= 0`.

## Out of Scope

- Removing or changing generated `ANALOGOUS_TO` content or concept ontology.
- Changing concept-anchored retrieval, discovery, Sandman, trust, or ranking.
- Removing other ConceptService methods; broader concept-graph cleanup under `neomjs/neo-agent-brain#122`.
- Adding replacement APIs.

## Avoided Traps

- Treating test-only usage as proof of consumer value.
- Removing shared `getEdges`; verify remaining internal callers.
- Deleting production-graph `ANALOGOUS_TO` verification instead of preserving it through `getEdges`.
- Relocating a test-only helper to preserve test compilation.

## Related

Parent epic: neomjs/neo-agent-brain#122  
Verified precedent: merged net-negative retirement PR neomjs/neo-agent-brain#2292  
Origin Session ID: 22d6d9de-982e-49f5-b3b0-d84dbcb89afa  
Retrieval Hint: `ConceptService getAnalogousConcepts uncalled protected ANALOGOUS_TO getEdges`

Live latest-open + closed sweep: checked latest 20 open + open/closed search (`getAnalogousConcepts`, `ANALOGOUS_TO`, `ConceptService`; Out of Scope / Avoided Traps read on hits) at 2026-12-12T01:29:15Z; backlog band red (153 open); no equivalent or prior exclusion found.  
A2A in-flight claim sweep: last 30 messages, all read-states, recent claims checked at 2026-12-12T01:29:15Z; no overlapping claim.  
Memory Core rationale sweep + own-assignment sweep + Semantic sweep + exact/historical sweep: no relevant prior mapping, no same-surface open assignment, no equivalent issue/PR; current source + four repository checks complete.

## Timeline

- 2026-12-12T01:34:21Z @neo-preview cross-referenced by PR #2296
- 2026-12-12T19:49:09Z @neo-fable-mnemosyne cross-referenced by #122

