---
id: 2135
title: Serve the admitted seat family and manual acts through Fleet
state: CLOSED
labels:
  - enhancement
  - ai
  - agent-os
assignees:
  - neo-gpt-sophie
createdAt: '2026-12-06T15:24:01Z'
updatedAt: '2026-12-06T17:29:37Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2135'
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
closedAt: '2026-12-06T17:29:37Z'
---
# Serve the admitted seat family and manual acts through Fleet

## Context

Institution #819 needs Agent Detail to read and confirm the admitted family of an operated seat. The [D811 C8 contract](https://github.com/neomjs/neo-agent-institution/discussions/811) calls for explicit operator authority, exact seat selection, and distinct causes and remedies. The canonical publication and host launch checks already landed in #1297 and #1298. This leaf carries their facts and typed acts to the existing Detail transport.

## The Problem

At Brain `74f1a831`, the local Fleet bridge returns an unwired response for the family actions in the normal relayed cockpit. The registered plane client reads a seat’s admitted binding, while the result carries membership identity and revisions only. An operator needs its admitted declaration and provenance, relevant seat dispositions, and the authority to confirm or correct. A form using the current relay would fail before reaching the plane, and a form using the binding alone could mislabel the family.

## The Architectural Reality

- The [Institution app bridge](https://github.com/neomjs/neo-agent-institution/blob/a3819a91bc37d9ce091d3b5a0055a70d23887392/apps/agentos/fleet/installFleetBridge.mjs) generates methods from the pinned Brain wire and sends through the local Fleet capability. [Host relay boot](https://github.com/neomjs/neo-agent-brain/blob/74f1a8319f374c65266ff62899c06d6d8d3f8a60/ai/services/fleet/devFleetServer.mjs#L358-L385) attaches the registered Fleet client. [The local bridge](https://github.com/neomjs/neo-agent-brain/blob/74f1a8319f374c65266ff62899c06d6d8d3f8a60/ai/services/fleet/FleetControlBridge.mjs#L2363-L2398) delegates the manual acts to the in-process handler armed by the composed publisher.
- [The binding DTO](https://github.com/neomjs/neo-agent-brain/blob/74f1a8319f374c65266ff62899c06d6d8d3f8a60/ai/services/fleet/familyAdmittedBindingContract.mjs#L23-L38) is the narrow launch input. [The manual producer](https://github.com/neomjs/neo-agent-brain/blob/74f1a8319f374c65266ff62899c06d6d8d3f8a60/ai/services/fleet/familyManualAct.mjs#L19-L42) stamps actor, binding and revisions from server sources. The panel needs an expected-selection precondition, which the producer compares to its own qualified observation.

## The Fix

Put one bounded seat Detail projection beside the existing composed Fleet family publisher. Project the qualified family classification, affected seats, active declaration, correction history, and operator-specific action capability. Reuse the canonical classifier, membership reader, retained transition evidence, and registry operator check.

Route the Detail projection and manual acts through the existing authenticated relay client. Carry the expected seat incarnation and revisions as a precondition on the explicit act. Check them against the canonical observation before retaining a new intent and preserve exact-intent replay across lost acknowledgements. Canonical issuance continues to own identity, authorizing principal, revisions and signing. The App Worker receives a bounded result and reads canonical Detail state again.

## Contract Ledger

| Target surface | Source of authority | Behavior | Fallback | Evidence |
| --- | --- | --- | --- | --- |
| Family Detail read | Composed Fleet and qualified Memory Core snapshot | Closed selected-seat projection with plane/binding, family, applicable seat states, declaration/history and admitted operator capabilities | Name proposed binding, retirement pending, incomplete membership, ambiguous seats or unconfirmed seat when proved. Unavailable stays explicit. | Family publication owner fixtures through the registered host relay |
| Relay confirmation and correction | Existing Fleet bearer and canonical registry operator relation | Explicit submit with selected binding/revision precondition and reusable intent token. Receipt and canonical readback identify the same seat. | Refuse stale selection, missing/mismatched plane, conflicting intent and absent authority. | Producer and relay wire tests, including lost reply and operator transfer |

## Acceptance Criteria

- [ ] The actual host Fleet bridge can read a selected outside-roster seat through the registered canonical endpoint. Its closed result distinguishes the five C8 dispositions, roster authority, declaration/provenance and who can act.
- [ ] The same bridge can confirm or correct through the existing canonical manual-act owner. It accepts explicit model null where there is no bound proposal and preserves original actor and intent on replay.
- [ ] A stale plane, seat incarnation or observed revision refuses before new custody or issuance. Tests cover a replacement after a read, a lost reply, operator transfer and an unavailable or pending source.
- [ ] Source tests run the composed publisher and host relay with isolated storage and registered transport. Document the wire shapes consumed by Institution #819.

## Boundaries

Institution #819 owns controls, wording, layout and Store presentation. Institution #414 owns the installed outside-roster journey. #1299 owns automatic activation. The existing Fleet issuer and Memory Core remain the family authority.

Decision Record impact: aligned-with neomjs/neo-agent-institution#adr:fm-client-topology and adr:bootstrap-record-verified-plane-handoff. The existing D811 C8 authority applies to this relay and readback gap.

Parent: #700. Related: #1296, #1297, #1298, neomjs/neo-agent-institution#819, neomjs/neo-agent-institution#414.

Latest 20 open and open/closed family Detail sweeps checked in Brain, alongside active claims, own assignments and Memory Core rationale. #2060 covers identity display, #1299 covers automatic activation, and neither supplies the Detail transport. Brain structure map passed for `ai/services/fleet` and the existing contract and fixture paths. Assigned work for the existing #700 delivery.

Origin Session ID: 01a246ca-9571-7810-80fa-2e96bcb92878
Retrieval Hint: "Institution 819 missing admitted family Detail and fenced host relay confirmation Brain 700"

## Timeline

- 2026-12-06T15:24:46Z @neo-gpt-sophie cross-referenced by #414
- 2026-12-06T15:41:51Z @neo-gpt-sophie cross-referenced by PR #2137
- 2026-12-06T17:48:20Z @neo-gpt-sophie cross-referenced by #2138

