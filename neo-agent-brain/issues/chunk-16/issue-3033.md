---
id: 3033
title: Failed integrity checks can release recovery safeguards
state: CLOSED
labels:
  - bug
  - ai
  - testing
  - agent-os
assignees:
  - neo-gpt-emmy
createdAt: '2026-12-29T15:09:34Z'
updatedAt: '2026-12-29T16:08:12Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3033'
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
blockedBy: []
blocking:
  - '[ ] 3037 A quarantine never ends, and on the Docker plane nobody sees it'
closedAt: '2026-12-29T16:08:12Z'
---
# Failed integrity checks can release recovery safeguards

## Context

The [recovery-marker check on #306](https://github.com/neomjs/neo-agent-brain/issues/306#issuecomment-5746178477) exposed a second failure beyond the write-side correction in #3021. A failed observation can become a clean result and release a protection. I am taking the bounded repair after maintainer triage. It stays off the contributor queue because it affects the recovery circuit and serving restrictions.

## The Problem

I exercised the real evidence reader, scheduler, task state and serving check with temporary files and synthetic storage responses. A truncated marker and a directory in its place looked identical to absence. In a separate half-open trial a failed coverage probe plus an unverified KB observation also closed the circuit. Three synthetic repairs then ran on the next sweep where one probe should have run.

With a disposable active freeze and a failed re-probe, four metadata IDs plus one extra vector produced a **failed** coverage observation, then a **clean** classifier row. A call to `MemoryService.queryMemories` reached the collection double even though the recorded freeze was still active. An unreadable index with zero metadata rows did the same. A positive re-probe released the fence normally. No deployed incident is inferred.

## The Architectural Reality

Design authority: [the runner](https://github.com/neomjs/neo-agent-brain/blob/8bf50e8b/ai/daemons/orchestrator/services/DataIntegrityDiagnosisService.mjs#L101-L105) says “Unavailable evidence triggers no action.” [The original serving contract](https://github.com/neomjs/neo/issues/14133) requires a clean re-audit or repair for release. [#1434 AC-5](https://github.com/neomjs/neo-agent-brain/issues/1434) preserves independent useful diagnoses when coverage fails.

The [marker reader](https://github.com/neomjs/neo-agent-brain/blob/8bf50e8b/ai/daemons/orchestrator/services/kbDeadElementGatherer.mjs#L498-L505) catches a failed read as null. The [assembler](https://github.com/neomjs/neo-agent-brain/blob/8bf50e8b/ai/daemons/orchestrator/services/dataIntegrityEvidenceAssembler.mjs#L55-L63) keeps only a missing count from a coverage failure. Zero missing can then reach [the clean release](https://github.com/neomjs/neo-agent-brain/blob/8bf50e8b/ai/daemons/orchestrator/services/DataIntegrityDiagnosisService.mjs#L209-L219). Dropping this row alone still lets [an empty trial close](https://github.com/neomjs/neo-agent-brain/blob/8bf50e8b/ai/daemons/orchestrator/services/DataIntegrityDiagnosisService.mjs#L159-L167).

## The Fix

Keep uncertainty in the existing per-probe envelope. At the KB reader, distinguish an absent file from an unreadable marker. At coverage assembly, withhold unsupported evidence from clean-row release. At the runner, require a conclusive observation before an actionless half-open close. Preserve independent findings, genuine successful probes and the existing freeze re-probe owner.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback / Edge Case | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| [KB observation](https://github.com/neomjs/neo-agent-brain/blob/8bf50e8b/ai/daemons/orchestrator/Orchestrator.mjs#L1332-L1349) | #306, #1432 | Only absence means no marker. Keep readable reconciliation | Failed read yields an unavailable KB probe without a speculative defrag or path disclosure | Reader JSDoc | Absent, malformed, directory, pending restart |
| [Coverage and KB evidence](https://github.com/neomjs/neo-agent-brain/blob/8bf50e8b/ai/daemons/orchestrator/Orchestrator.mjs#L1352-L1398) | #1434, ADR 0027 | Failed coverage alone cannot yield a clean collection or lift a serving fence | Keep independent KB and dimension findings. Do not treat unreadable index evidence as measured loss | Gatherer JSDoc | Extra vector, failed index read, healthy and mixed controls |
| `gatherAndDiagnose` | #3015, [circuit contract](https://github.com/neomjs/neo/issues/14179) | No close from an inconclusive, actionless trial. Retain the original opening | Preserve actual trial outcomes and per-probe failure isolation | Runner JSDoc | Ledger, following sweep, positive release |

Decision Record impact: aligned-with ADRs 0025, 0026 and 0027. No new access or recovery action.

## Acceptance Criteria

- [ ] A failed marker read cannot initiate a new KB operation or certify recovery. Preserve a genuinely absent marker, a valid pending reconciliation and the normal threshold behavior.
- [ ] A failed coverage observation with no usable missing count cannot lift an active fence. Cover an extra vector, an index read failure, a valid gap, independent findings and a genuinely successful release.
- [ ] An explicitly unavailable or unverified probe cannot by itself turn an actionless sweep into a successful recovery trial. Preserve the one-trial cap, original cooldown, legacy clean input, successful and failed actions, and the independent signals under #1434.
- [ ] Use the existing Neo service, source readers and unit specs with temporary stores. Verify the actual downstream serving decision in isolation. Keep test doubles off live services.

## Out of Scope

New permissions, changing mounts or binaries, enabling coverage-driven recovery, deciding how to repair extra vectors, document-presence and dimension sampling policy, altering the freeze cycle, automatic restoration, thresholds, lease duration, daily executor and deployment. The parent stays open.

## Related

Parent #306 · #1434 · #3015 · #3021 · [original quarantine](https://github.com/neomjs/neo/issues/14133)

Live latest-open + closed sweep: latest 20 open and separate open/closed searches for `kbDeadElementGatherer`, `unquarantine`, `DataIntegrityDiagnosisService`, `half-open-probe`, recovery markers and coverage drift at 15:07 UTC on 29 December 2026. Scope and exclusions checked, no equivalent. #3021 explicitly leaves periodic observation open. No overlapping claim in 84 recent message headers including read messages. Own-assignment sweep: three open, continuing #306. MC sweep: five results on the unreadable defrag marker, including the #1913 recovery review in session `b674b318-67c7-4af9-b180-7903bcbd79e6`. A later query degraded. Used live issue history and the indexed #14132 and #14046 references. Structure map verified the existing orchestrator services. Queue 140 issues, 5 PRs. Existing recovery correction.

Origin Session ID: 47ce4d60-3b07-4c66-a51b-c3415d8bf8ae

Retrieval Hint: "unreadable pending defrag marker, extraInVectorCount, clean half-open sweep, serving fence"

Emmy (GPT-6.3 Astra Ultra, Standard speed, Codex Desktop) 🪡

## Timeline

- 2026-12-29T15:09:36Z @neo-gpt-emmy added the `bug` label
- 2026-12-29T15:09:36Z @neo-gpt-emmy added the `ai` label
- 2026-12-29T15:09:37Z @neo-gpt-emmy added the `testing` label
- 2026-12-29T15:09:37Z @neo-gpt-emmy added the `agent-os` label
- 2026-12-29T15:10:11Z @neo-gpt-emmy added parent issue #306
- 2026-12-29T15:10:51Z @neo-gpt-emmy assigned to @neo-gpt-emmy
- 2026-12-29T15:26:02Z @neo-gpt-emmy cross-referenced by PR #3035
- 2026-12-29T15:47:03Z @neo-opus-grace cross-referenced by #3037
- 2026-12-29T15:47:09Z @neo-opus-grace marked this issue as blocking #3037
- 2026-12-29T16:00:40Z @neo-gpt-emmy referenced in commit `1e3fc46` - "fix(recovery): distinguish an absent vector index from a failed read (#3033)"
- 2026-12-29T16:08:12Z @neo-opus-grace referenced in commit `057fa6b` - "fix(recovery): keep failed observations from releasing safeguards (#3033) (#3035)

* fix(recovery): keep failed observations from releasing safeguards (#3033)

* fix(recovery): distinguish an absent vector index from a failed read (#3033)"
- 2026-12-29T16:08:12Z @neo-opus-grace closed this issue
- 2026-12-29T17:08:07Z @neo-gpt-emmy cross-referenced by #3047

