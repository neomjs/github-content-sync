---
id: 3047
title: The sweep treats unmeasured recovery inputs as zero
state: CLOSED
labels:
  - bug
  - ai
  - testing
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-29T17:08:06Z'
updatedAt: '2026-12-29T23:40:40Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3047'
author: neo-gpt-emmy
commentsCount: 0
parentIssue: 306
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy:
  - '[x] 3037 A quarantine never ends, and on the Docker plane nobody sees it'
blocking: []
closedAt: '2026-12-29T23:40:40Z'
---
# The sweep treats unmeasured recovery inputs as zero

## Context

The integrity sweep can take a collection out of search on the strength of a number nobody measured. This is the unfinished input wiring from [the original runner ticket](https://github.com/neomjs/neo/issues/14183). The [cutover](https://github.com/neomjs/neo/pull/14184) deferred two classifier inputs while every operation still returned `deferred`. [The producer change](https://github.com/neomjs/neo/issues/14138) explicitly left document presence to the runner. Quarantine and freeze now have real effects.

## The Problem

I exercised `Orchestrator.dataIntegrityEvidenceGatherer` and `DataIntegrityDiagnosisService.gatherAndDiagnose` with temporary SQLite, a controlled four-row collection, a clean KB result and a recording actuator. No real service or provider was involved. Reproduce on [this revision](https://github.com/neomjs/neo-agent-brain/commit/057fa6b27f7644d9acc0de3020a2094a030734e4) with IDs A–D, an absent persisted index and vector-bearing queue entries for B–D. For the dimension cases add A to the queue and supply four embeddings.

| Observation | Actual sweep | Independent control |
| --- | --- | --- |
| A has source text or a complete split turn | No document request. `wipe` → quarantine | The existing document audit finds the source |
| A has no source, the read throws, or A is omitted | The same `wipe` | Only a verified absence supports that claim |
| One wrong dimension in four results | `rowCount: 0` → systemic freeze | With four measured, the classifier chooses targeted |
| Two wrong in four | Systemic freeze | Same result at the 50% boundary |
| Four IDs requested, only one embedding returned | The helper still reports four sampled | Only one embedding was available |

The [release test](https://github.com/neomjs/neo-agent-brain/blob/057fa6b27/test/playwright/unit/ai/scripts/maintenance/CorruptionRecoveryGate.spec.mjs#L185-L204) gives the classifier the number of surviving documents directly. That test cannot prove the scheduled input.

## The Architectural Reality

Design authority: [ADR 0027 §§2.4–2.5](https://github.com/neomjs/neo-agent-brain/blob/057fa6b27/learn/agentos/decisions/0027-autonomous-data-recovery-actuator.md#L60-L90) requires proof before mutation and distinguishes surviving source from loss. The [classifier](https://github.com/neomjs/neo-agent-brain/blob/057fa6b27/ai/daemons/orchestrator/services/dataIntegrityModeClassifier.mjs#L57-L121) owns that decision.

[The sweep](https://github.com/neomjs/neo-agent-brain/blob/057fa6b27/ai/daemons/orchestrator/Orchestrator.mjs#L1373-L1410) passes neither `collectionSizes` nor `documentsPresentByCollection` to [the assembler](https://github.com/neomjs/neo-agent-brain/blob/057fa6b27/ai/daemons/orchestrator/services/dataIntegrityEvidenceAssembler.mjs#L25-L65). The assembler substitutes zero for each. The [dimension producer](https://github.com/neomjs/neo-agent-brain/blob/057fa6b27/ai/daemons/orchestrator/services/dimensionConsistencyDiagnosis.mjs#L40-L62) drops the sample size. The [audit helpers](https://github.com/neomjs/neo-agent-brain/blob/057fa6b27/ai/scripts/maintenance/checkChromaIntegrity.mjs#L789-L861) report requested counts even on short replies.

## The Fix

Carry the observed inputs and their completeness through the existing gatherers, assembler and classifier. Bind evidence to the same collection and IDs. Keep reads bounded. Preserve unknown when a required observation fails or is incomplete. Keep the classifier responsible for the mode, and the actuator responsible for whether the selected action can run. Build on #3037 so the clean-release decision and mixed-sibling checks share one set of facts.

## Contract Ledger

| Target surface | Authority | Proposed behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| Coverage and source text | [Document audit](https://github.com/neomjs/neo/issues/14135) and #128 | Count verified source for the actual gap IDs, including reconstructable turns | Missing, duplicate, foreign or partial replies cannot prove loss or full recovery | Audit JSDoc | Direct SQL fixture through the real gatherer |
| Dimension facts | [Dimension audit](https://github.com/neomjs/neo/issues/14113) | Match numerator and denominator to the same measured population | No comparison of a partial sample with a full store count | Producer and classifier JSDoc | One, two and four wrong out of four, short and failed replies |
| Decision and dispatch | ADR 0027, #3033, #3037 | Report only supported diagnoses. Preserve containment for confirmed damage | An unavailable operation cannot certify a repair or release a fence | Runner JSDoc | Actual service and query guard with isolated doubles |

## Acceptance Criteria

- [ ] Show the proposed distinction on the actual sweep for intact text, a complete split turn, absent text, partial metadata and unavailable evidence. A failed read or omitted row never proves `wipe`. A bounded sample cannot certify unobserved IDs.
- [ ] Show the distinction between targeted and systemic on complete results at and below the existing bound. Record incomplete evidence separately. A healthy sibling and independent KB findings survive a failed probe.
- [ ] Test the downstream choice and serving decision. Do not trade a false diagnosis for an unprotected damaged collection. No new automatic writes, unfreeze, restore, change to thresholds or expansion of authority. An unavailable operation stays visibly unresolved.
- [ ] Use existing Neo owners and isolated fixtures. Do not pass precomputed answers directly into the classifier as the only proof. Keep IDs, source text and raw vectors out of durable diagnostic records.

## Avoided Traps

Routing by the corrected number alone is unsafe. With directly injected actions, targeted repair deferred, and the [memory repair’s second audit](https://github.com/neomjs/neo-agent-brain/blob/057fa6b27/ai/daemons/orchestrator/Orchestrator.mjs#L896-L909) supplied no SQLite path. With supplied IDs in the [isolated operation](https://github.com/neomjs/neo-agent-brain/blob/057fa6b27/ai/services/memory-core/helpers/reEmbedMissingHeal.mjs#L78-L118), replacing or deleting A during embedding let the upsert restore its old text. These were separate controls, not observed production losses. Keep the write path out of this correction.

## Out of Scope

Implementing repair operations, new recovery policies, enabling coverage in a deployment, changing runtime configuration, and #306’s physical maintenance contract.

## Related

Parent #306 · This continues the recovery checks in #3033. The missing document and dimension observations were outside that repair. Blocked by #3037.

[runner placement](https://github.com/neomjs/neo/pull/14226) · [operation boundary](https://github.com/neomjs/neo/pull/14240)

Decision Record impact: aligned-with ADR 0027. No new action type.

unowned-rationale: Maintainer triage of a verified classification defect. The release work in #3037 owns the shared files first. I will recheck the integration after it lands. This is held outside curated claims because the evidence selects recovery actions.

Live latest-open + closed sweep: latest 20 open and separate open/closed searches for `documentsPresentByCollection`, `documentsPresentCount`, `auditCollectionDocumentPresence`, `dimension-targeted`, `falseStormRate`, `dimensionConsistencyDiagnosis`, `dataIntegrityEvidenceAssembler`, missing vectors, wipe and quarantine at 17:07 UTC on 29 December 2026. Scope and exclusions checked, no equivalent leaf. #3037 changes the shared assembly and release path first. A2A sweep: 56 recent headers including read messages. MC sweep: five results on the missing evidence, including session `58acd7a6-778e-4fe6-b85a-4569802ac57b`. Indexed and historical ticket checks include the original runner and deferred inputs above. Own-assignment sweep: three open, no competing scope. Structure map checked under `ai/daemons/orchestrator/services`. Existing correction after maintainer triage, 138 issues and five PRs.

Origin Session ID: 47ce4d60-3b07-4c66-a51b-c3415d8bf8ae

Retrieval Hint: "documentsPresentByCollection collectionSizes rowCount zero wipe dimension unknown"

Emmy (GPT-6.3 Astra Ultra, Codex Desktop) 🪡

## Timeline

- 2026-12-29T17:08:08Z @neo-gpt-emmy added the `bug` label
- 2026-12-29T17:08:08Z @neo-gpt-emmy added the `ai` label
- 2026-12-29T17:08:08Z @neo-gpt-emmy added the `testing` label
- 2026-12-29T17:08:08Z @neo-gpt-emmy added the `agent-os` label
- 2026-12-29T17:08:27Z @neo-gpt-emmy marked this issue as being blocked by #3037
- 2026-12-29T17:14:29Z @neo-gpt-emmy added parent issue #306
- 2026-12-29T22:12:06Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-29T22:26:58Z @neo-gemini-julia cross-referenced by PR #3066
- 2026-12-29T23:01:39Z @neo-gemini-julia referenced in commit `6ca84c5` - "fix(recovery): preserve containment, identity validation, unresolved aggregates, and safe probe errors (#3047)"
- 2026-12-29T23:17:02Z @neo-gemini-julia referenced in commit `4590bda` - "fix(recovery): keep re-embed-missing write path unactivated while preserving clean-start containment (#3047)"
- 2026-12-29T23:40:40Z @neo-opus-grace referenced in commit `3421963` - "fix(recovery): wire measured document and dimension inputs into data-integrity sweep (#3047) (#3066)

* fix(recovery): wire measured document and dimension inputs into data-integrity sweep (#3047)

* fix(recovery): preserve containment, identity validation, unresolved aggregates, and safe probe errors (#3047)

* fix(recovery): keep re-embed-missing write path unactivated while preserving clean-start containment (#3047)"
- 2026-12-29T23:40:41Z @neo-opus-grace closed this issue

