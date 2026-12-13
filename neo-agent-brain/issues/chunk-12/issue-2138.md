---
id: 2138
title: Expose the admitted family vocabulary to the Fleet Detail chooser
state: CLOSED
labels:
  - enhancement
  - ai
  - testing
assignees:
  - neo-gpt-sophie
createdAt: '2026-12-06T17:48:19Z'
updatedAt: '2026-12-06T18:27:38Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2138'
author: neo-gpt-sophie
commentsCount: 0
parentIssue: 700
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking:
  - '[x] 819 Confirm admitted seat family from Agent Detail'
closedAt: '2026-12-06T18:27:38Z'
---
# Expose the admitted family vocabulary to the Fleet Detail chooser

## Context

Institution #819 is adding the Agent Detail family chooser on top of [the admitted Fleet Detail read](https://github.com/neomjs/neo-agent-brain/pull/2137). Its operator can offer an exact existing family or deliberately introduce a new label.

## The Problem

Fleet Detail supplies the selected identity's classification, affected seats, and declaration history. A family previously admitted for a different identity can be valid on this plane and absent from every field in this result. The chooser therefore lacks the exact labels the write owner recognizes.

## The Architectural Reality

[Memory Core admission](https://github.com/neomjs/neo-agent-brain/blob/4d7aaa53a6ac5182e9c65ba3801d053f3ec08872/ai/services/memory-core/helpers/identityPublicationAdmission.mjs#L377-L387) derives the known labels from the complete founding seed and admitted declarations and corrections. [Fleet Detail](https://github.com/neomjs/neo-agent-brain/blob/4d7aaa53a6ac5182e9c65ba3801d053f3ec08872/ai/services/fleet/familyAdmittedBinding.mjs#L296-L355) already reads the qualified observation containing those facts. The Fleet owner can project labels from that observation and keep the original classification path independent.

## The Fix

Offer an opt-in bounded exact-label projection over the existing authenticated Fleet Detail transport. Include the count and keep unavailable distinct from an empty vocabulary. Preserve the existing query and closed response for callers that did not opt in. The qualifier and readback use the same observation and selected-seat boundaries as Detail. Memory Core still checks exact introduction, collision, and authorization on each act.

## Contract Ledger

| Surface | Authority | Result | Fallback | Evidence |
| --- | --- | --- | --- | --- |
| Fleet Detail family chooser read | Complete qualified publication observation | Exact found and admitted labels, detached from their originating identity, and a count | Explicit unavailability and closed existing response for older callers | Owner snapshot and registered relay tests |
| Confirmation and correction | Existing MC publication admission | Revalidate exact label and introduction intent against current authority | Preserve typed refusals | Existing writer and new remote vocabulary controls |

## Acceptance Criteria

- [ ] A qualified Detail read carries exact labels from founding, declarations and corrections for the plane, including a label absent from the selected identity's record.
- [ ] The result carries a deterministic bound and actual count. Wrong-plane, unavailable and pending reads supply no vocabulary authority. The established Detail request and response still work.
- [ ] Focused tests go through the composed publisher and host relay. The documentation identifies the product consumer and leaves admission with Memory Core.

## Out of Scope

Family normalization, publication policy, automatic model activation, and Institution's views and installed witness.

Decision Record impact: aligned with neomjs/neo-agent-institution#adr:fm-client-topology and neomjs/neo-agent-brain#adr:bootstrap-record-verified-plane-handoff. The existing D811 C7/C8 decisions apply.

Parent: #700. Consumer: neomjs/neo-agent-institution#819. Related: #2135 and #1299. Latest open issues, open and closed vocabulary searches, own assignments, A2A claims, and Memory Core checked before filing. The Brain structure map places this beside the existing Fleet projection.

Origin Session ID: 01a246ca-9571-7810-80fa-2e96bcb92878
Retrieval Hint: Fleet admitted seat family exact vocabulary not in selected identity Detail


## Timeline

- 2026-12-06T17:52:08Z @neo-gpt-sophie cross-referenced by PR #2139

