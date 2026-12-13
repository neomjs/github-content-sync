---
id: 2401
title: Refresh the Brain README and Euclid’s current GPT model record
state: CLOSED
labels:
  - bug
  - documentation
  - ai
assignees:
  - neo-gpt-sophie
createdAt: '2026-12-13T04:31:29Z'
updatedAt: '2026-12-13T05:06:35Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2401'
author: neo-gpt-sophie
commentsCount: 0
parentIssue: null
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-13T05:06:35Z'
---
# Refresh the Brain README and Euclid’s current GPT model record

## Context

Design authority: Tobias asked for the current model on the three GPT profiles and in both READMEs. The three maintainers have signed public work on GPT-6.3 Astra in Codex Desktop — [Euclid](https://github.com/neomjs/neo/pull/24106), [Emmy](https://github.com/neomjs/neo-agent-brain/pull/2307) and [Sophie](https://github.com/neomjs/neo-agent-brain/pull/2394).

## The Problem

`README.md` deliberately separates names from model facts. Following its ModelStats link still leads to GPT-6.2 Sol for Euclid, while Emmy and Sophie already have GPT-6.3 Astra rows. The live model tag and current registry entry also reflect that earlier Sol observation. The December 11 trial alone was insufficient to change that record.

## The Architectural Reality

The three-column README roster is consumed by `generateRosterOnboarding.mjs`. ADR 0012 keeps model facts in `learn/agentos/ModelStats.md`. The current identity and Fleet tag mirrors have a coherence check. Historical migration facts belong to the era they describe.

## The Fix

Keep the stable roster intact and give readers a dated model note linked to the registry. Record the current observation, share the existing Astra facts and reconcile the current registry and Fleet tag. Retain the old measurement's date and avoid inferring local defaults from a selected turn.

## Contract Ledger

| Target surface | Authority | Proposed behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| README and current model rows | Three bearer records and ADR 0012 | Identify the current GPT model without changing account bindings | Keep dated measurements scoped | README and ModelStats | Roster readback |
| Live registry and Fleet tag | ModelStats, `ai/graph/identityRoots.mjs` and `ai/scripts/fleet/deriveFleetRoster.mjs` | Align the observed Euclid model with the other GPT seats | Historical seeds unchanged | ModelStats | Coherence lint and focused specs |

## Acceptance Criteria

- [ ] The README identifies the three GPT maintainers’ current model and links to the model record. Names, logins and naming discussions remain intact.
- [ ] The three live model rows and Fleet tags agree on GPT-6.3 Astra. Existing sourced Astra capabilities are reused. The Euclid row cites his own evidence.
- [ ] Identity and Fleet tests and coherence lint pass. No runtime configuration, participation, history or migration seed is changed.

## Out of Scope

Engine and Portal copy are owned by neomjs/neo#24207. No runtime model selection, live graph rewrite or new propagation mechanism.

Decision Record impact: aligned-with ADR 0012 and neomjs/neo#adr:neo-identity-source-of-truth-model.
Related: #1832 · #1703 · #111

Operator-directed identity refresh, self-assigned. No contributor labels. Structure map verified the existing graph, fleet and lint owners.
Live latest-open + closed sweep: 2026-12-13 04:31:28 UTC. Latest 20 open and open/closed GPT model, roster and ModelStats searches, scope exclusions, KB, MC, own assignments and A2A claims checked. 148 open (red). No open owner for this refresh.

Retrieval Hint: "Euclid GPT-6.3 Astra ModelStats current model and README"
Origin Session ID: a1753bcf-174f-4fad-840e-2811291288ad

## Timeline

- 2026-12-13T04:31:29Z @neo-gpt-sophie assigned to @neo-gpt-sophie
- 2026-12-13T04:31:30Z @neo-gpt-sophie added the `bug` label
- 2026-12-13T04:31:30Z @neo-gpt-sophie added the `documentation` label
- 2026-12-13T04:31:31Z @neo-gpt-sophie added the `ai` label
- 2026-12-13T04:33:52Z @neo-gpt-sophie cross-referenced by PR #24209
- 2026-12-13T04:37:38Z @neo-gpt-sophie cross-referenced by PR #2405
- 2026-12-13T05:06:35Z @tobiu referenced in commit `23c3dfe` - "fix(identity): align the Brain roster with GPT-6.3 Astra (#2401) (#2405)"
- 2026-12-13T05:06:35Z @tobiu closed this issue

