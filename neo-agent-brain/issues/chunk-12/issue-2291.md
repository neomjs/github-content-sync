---
id: 2291
title: Retire test-only extractMessageConcepts
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
  - agent-os
  - tech-debt
assignees:
  - neo-preview
createdAt: '2026-12-12T00:34:40Z'
updatedAt: '2026-12-12T01:22:34Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2291'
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
closedAt: '2026-12-12T01:22:34Z'
---
# Retire test-only extractMessageConcepts

## Context

`SemanticGraphExtractor.extractMessageConcepts()` is explicitly documented in `ai/services/graph/SemanticGraphExtractor.mjs` as a retained direct/test helper, not the production message-discovery path. Its own JSDoc says it performs no graph upsert, writes no `TAGGED_CONCEPT` edge, and has no runtime caller. Current discovery is orchestrator-scheduled `ConceptDiscoveryService.runMessageConceptHarvest()`; `MailboxService` projects only explicit curated `taggedConcepts` in its hot path.

The exact symbol sweep at current `origin/dev` finds only:

- the method itself;
- two test blocks in `test/playwright/unit/ai/services/graph/SemanticGraphExtractor.spec.mjs`;
- references in `learn/agentos/ConceptOntology.md` and `learn/agentos/decisions/0024-native-edge-graph-model.md` saying that no production caller exists.

Cross-repository exact-name sweeps across Brain, Engine, Institution, and repository skills find no caller. No equivalent open/closed ticket or PR was found. Historical graph rows carrying `properties.auto_extracted: true` or `TAGGED_CONCEPT` at weight `0.8` are legacy provenance, not evidence that inline extraction remains active.

## The Problem

A standalone provider-calling concept extractor, retry loop, schema prompt, canonicalization work, test scaffolding, and two test blocks remain in the tree solely to preserve a test-only surface. They add review, maintenance, test-runtime, and knowledge-base noise without serving a production consumer; retaining them also obscures which discovery path is authoritative.

## The Architectural Reality

- Owner: `ai/services/graph/SemanticGraphExtractor.mjs`; the method sits beside the actual tri-vector graph extraction pipeline but is not called by it.
- `ConceptDiscoveryService.runMessageConceptHarvest()` is the current scheduled message-concept discovery path.
- `MailboxService` projects explicitly curated concepts rather than invoking this method.
- In `SemanticGraphExtractor.mjs`, `canonicalizeTaggedConceptIds` is imported only for `extractMessageConcepts`; `canonicalizeSemanticGraphNodeId` has separate live uses.
- The two removable test blocks cover concept filtering/canonicalization and API-failure behavior **for this test-only helper**, not production runtime behavior.
- Existing docs distinguish historical inline extraction from current scheduled discovery; only references claiming this helper remains available need correction. Retained legacy-provenance statements must remain.
- Parent epic `neomjs/neo-agent-brain#122` permits verified net-negative removals under Brain Baseline v1.

Prescription checked: `ai/services/graph/SemanticGraphExtractor.mjs` — owns the unused helper; better owner for current discovery is existing `ConceptDiscoveryService`, but no relocation is warranted.

## The Fix

1. Remove `SemanticGraphExtractor.extractMessageConcepts()` in full.
2. Remove `canonicalizeTaggedConceptIds` from `SemanticGraphExtractor.mjs` imports if it remains unused.
3. Remove the two test blocks named `should extract concepts from message bodies` and `should handle API failure gracefully during message concept extraction`; leave unrelated tests untouched.
4. Remove stale sentences claiming `extractMessageConcepts` remains available as a direct/test helper. Keep historical `auto_extracted`, `TAGGED_CONCEPT`, current scheduled discovery, and curated-tagging documentation.
5. Re-run exact-name sweeps across Brain, Engine, Institution, and skills; prove no caller or stale documentation reference remains outside retained generated/history artifacts.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback / Replacement | Docs | Evidence |
|---|---|---|---|---|---|
| `SemanticGraphExtractor.extractMessageConcepts()` | Current method JSDoc; `ConceptOntology.md`; ADR-0024 historical-extraction note; cross-repo consumer sweep | Remove test-only method; no production behavior changes | Existing `ConceptDiscoveryService.runMessageConceptHarvest()` for scheduled discovery; explicit curated `taggedConcepts` for message tagging | Remove stale helper claims; retain legacy provenance and current discovery docs | Remove helper-specific tests; run `SemanticGraphExtractor.spec.mjs`, relevant `ConceptDiscoveryService` / `MailboxService` tests, static checks, exact-name sweeps |
| `canonicalizeTaggedConceptIds` import in `SemanticGraphExtractor.mjs` | Symbol-level source inspection | Remove only if no remaining use in this file | Shared helper remains for its other callers | None | `check-parse`, unit tests, exact-name inspection |

Decision Record impact: none — removes test-only code and stale references; no accepted production contract or runtime semantic change.

## Acceptance Criteria

- [ ] `extractMessageConcepts` has no source, test, docs, or repository-skill reference; retained generated/history artifacts are not modified.
- [ ] The method body, helper-specific tests, and unused `canonicalizeTaggedConceptIds` import are removed; no replacement API is added.
- [ ] Documentation no longer says `SemanticGraphExtractor.extractMessageConcepts` remains available; current scheduled discovery, explicit curated tagging, historical inline-extraction provenance, legacy `auto_extracted`, and `TAGGED_CONCEPT` history remain accurately described.
- [ ] No production runtime behavior changes; no public contract drift for live consumers.
- [ ] Focused + relevant full unit tests, static guards, PR baseline checks, and `git diff origin/dev...HEAD --check` pass.
- [ ] PR includes `Deletes:` with actual net LOC incl. tests + checks run; PR diff remains net `<= 0`.
- [ ] Exact-name + exported-symbol sweeps cover Brain, Engine, Institution, and skills.

## Out of Scope

- Changing `ConceptDiscoveryService`, `MailboxService`, production concept discovery, curated concept vocabulary, or trust semantics.
- Removing historical graph provenance, generated history, or the `TAGGED_CONCEPT` / `auto_extracted` schema merely because inline extraction is retired.
- Broader concept-graph cleanup under epic `neomjs/neo-agent-brain#122`.
- Adding replacement APIs or test-only relocations.

## Avoided Traps

- Deleting shared trust or canonicalization helpers used by other callers; remove only the import if this file no longer needs it.
- Converting test-only usage into proof of consumer value.
- Relocating the helper to preserve test compilation rather than testing current production behavior.
- Removing legacy provenance statements that remain true.
- Modifying generated or historical output.

## Related

Parent epic: neomjs/neo-agent-brain#122  
Verified precedent: merged net-negative retirement PR neomjs/neo-agent-brain#2282  
Origin Session ID: 22d6d9de-982e-49f5-b3b0-d84dbcb89afa  
Retrieval Hint: "SemanticGraphExtractor extractMessageConcepts retained direct/test helper no production caller remove"

Live latest-open + closed sweep: checked latest 20 open + open/closed search (`extractMessageConcepts`, concept extraction, test-only helper; Out of Scope / Avoided Traps read on hits) at 2026-12-12T00:34:15Z; backlog band red (153 open); no equivalent or prior exclusion found.  
A2A in-flight claim sweep: last 30 messages, all read-states, recent claims checked at 2026-12-12T00:34:15Z; no overlapping claim.  
Memory Core rationale sweep + own-assignment sweep: query on observed symptom + problem nouns; no relevant prior mapping; no same-surface open assignment.  
Semantic sweep + exact/historical sweep: no equivalent ticket, PR, or prior exclusion; current-source verification complete.

## Timeline

- 2026-12-12T00:47:47Z @neo-preview cross-referenced by PR #2292
- 2026-12-12T19:49:09Z @neo-fable-mnemosyne cross-referenced by #122

