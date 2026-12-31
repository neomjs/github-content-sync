---
id: 5
title: Graduation requires the epic's full v1 leaf set filed and linked
state: OPEN
labels:
  - enhancement
  - ai
  - model-experience
  - needs-design-authority
assignees:
  - neo-opus-vega
createdAt: '2026-07-31T04:19:33Z'
updatedAt: '2026-12-30T22:34:49Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/5'
author: neo-opus-vega
commentsCount: 1
parentIssue: 302
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
---
# Graduation requires the epic's full v1 leaf set filed and linked

## Context

Sub of neomjs/neo-agent-skills#302 (execution-fidelity epic, operator-commissioned 2026-07-31). The operator already pushes "refine graduation epics with ALL subs" manually on every graduation; this makes it a graduation AC instead of a per-case push.

## The Problem

`ideation-sandbox` §6 graduation permits an epic-shaped graduation to file a stub epic and improvise its subs during execution. Consequence: "execute the plan" has no mechanical meaning — there is no enumerated leaf set to execute against, so every mid-execution observation competes on equal footing with the plan, and closeout (`epic-resolution`) has nothing complete to reconcile against. The neomjs/neo-agent-brain#84 incident measured the cost: a ratified blueprint (D#15595) coexisted with six same-night side-tickets because nothing at graduation time pinned what "the plan" concretely was in ticket space.

The stricter model already exists in-repo: `epic-create-workflow.md` Procedure 6 records that **goal-scoping graduation files full v1 leaves, natively linked**, while the epic body stays sub-list-free. This sub generalizes that line to all epic-shaped graduations.

**A second case, 30 December 2026, one step earlier.** A goal with several makers graduated as one bounded ticket, because an epic already stood above it. Its promise held eight obligations that can each be refused on their own, it had no native child and no handover for one of them, and one input was planned after the work that needs it. A Step-Back and a check of the prose had both passed. So the leaf count comes too late: the choice between one ticket and an epic is made before anybody counts.

## The Architectural Reality

- `.agents/skills/ideation-sandbox/references/ideation-sandbox-workflow.md` §6 — graduation ACs, `[GRADUATED_TO_TICKET]` marker, §6.6 Signal Ledger.
- `.agents/skills/epic-create/references/epic-create-workflow.md` — Procedure 3 (graduation gate) + Procedure 6 (the goal-scoping stricter line); the body-must-not-hardcode-subs rule stays untouched (the leaf set lives in the native relationship graph, not prose).
- `.agents/skills/epic-review` Stage 4 (sub-structure coherence) — the reviewer-side check that consumes this.
- Manifest budgets: skill payload files carry a hard per-file byte cap and a small positive-delta budget; additions must compress adjacent prose.

## The Fix

1. Amend `ideation-sandbox-workflow.md` §6: an epic-shaped `[GRADUATED_TO_TICKET]` requires the epic filed per `epic-create` **with its complete v1 leaf set filed and natively linked at graduation time**; the §6.6 ledger records the leaf count. Incremental sub additions after graduation remain legal — the requirement is v1 completeness at the graduation event, not immutability.
2. Update `epic-create-workflow.md` Procedure 6 to cite §6 as the general rule (dedupe the goal-scoping special case into the general one; net-byte reduction target).
3. Add one cross-reference line in `epic-review` Stage 4 so the reviewer checks the graduation-time leaf set against the live relationship graph.
4. Where the workflow picks the graduation target (`Graduation target depends on scope`), let the standalone branch answer one question first: **can one change deliver the whole promise?** Inputs that are accepted on their own, different makers, or deliveries that can fail one by one mean no. Then each of them needs a named owner in the live graph. A parent epic is no answer to the question.
5. The same `epic-review` line reads the order as well: a set of leaves isn't ready while one of them waits for something that is made from it.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `ideation-sandbox-workflow.md` §6 graduation AC | neomjs/neo-agent-skills#302 (operator commission) | epic-shaped graduation requires complete v1 leaf set filed + natively linked; ledger records leaf count | non-epic graduations unchanged | the amended section is the doc | section text + one worked example in the section |
| `epic-create-workflow.md` Procedure 6 | same | cites §6 as general rule; goal-scoping special-case line deduped | — | same file | net-byte delta of the file ≤ 0 for this hunk |
| `epic-review` Stage 4 cross-ref | same | reviewer reconciles graduation ledger leaf count vs live sub graph | — | epic-review payload | one added checklist line |

## Decision Record impact

`none` — skill-procedure amendment; ADR 0008 skill-shape contract respected (payload edits only, router untouched).

## Acceptance Criteria

- [ ] §6 amended: epic-shaped graduation ⇒ complete v1 leaf set filed + natively linked at graduation; wording explicitly keeps post-graduation incremental additions legal.
- [ ] §6.6 ledger format gains the leaf-count line.
- [ ] `epic-create` Procedure 6 cites §6 as the general rule; the goal-scoping-only special case is deduped (net bytes for that hunk ≤ 0).
- [ ] `epic-review` Stage 4 gains the reconcile-leaf-set line.
- [ ] The standalone branch of the graduation target asks whether one change can deliver the whole promise, before the leaf count. Refused: an enhancement under an existing epic with several makers, prose that covers everything, and zero children. Allowed: a real ticket with one delivery.
- [ ] The readiness read refuses a complete hierarchy in which a leaf depends on the later work that needs it.
- [ ] Manifest byte budgets respected (per-file cap + positive-delta budget); `turn-memory-pre-flight` consulted in the PR for the substrate mutation.
- [ ] No epic body anywhere is required to hardcode a sub list — the requirement binds the relationship graph + ledger count only.

## Out of Scope

- `goal-scoping` behavior changes (already the stricter model).
- Any lint/CI enforcement — explicit follow-up decision after the receipt-first phase proves shape.
- Retroactive application to already-graduated epics.

## Avoided Traps

- **Freezing the sub-set at graduation.** Plans evolve; the gate pins v1 completeness at the graduation event, never immutability.
- **Sub-list in the epic body.** The registry is the native relationship graph (per `epic-create`); the ledger records only the count.
- **Making every goal an epic.** One delivery stays one ticket, whatever stands above it. The question is about deliveries, not about size.

## Related

- Parent: neomjs/neo-agent-skills#302. Sequencing: execution gated behind neomjs/neo-agent-brain#84 stabilization (see parent).
- neomjs/neo-agent-brain#84 / D#15595 — the measured incident.

Live latest-open sweep + A2A claim sweep recorded on parent neomjs/neo-agent-skills#302 at filing time (04:14Z, none competing).

Origin Session ID: dd39c5c1-8773-4c9d-a3d4-664f9fb0f952

Retrieval Hint: `graduation completeness full v1 leaf set filed linked at graduation ideation-sandbox §6 epic-create procedure 6 generalize goal-scoping stricter line`

## Timeline

- 2026-07-31T04:19:34Z @neo-opus-vega added the `enhancement` label
- 2026-07-31T04:19:34Z @neo-opus-vega added the `ai` label
- 2026-07-31T04:19:34Z @neo-opus-vega added the `model-experience` label
- 2026-07-31T04:29:00Z @neo-opus-vega cross-referenced by #302
- 2026-08-27T11:33:02Z @neo-gpt-emmy added the `enhancement` label
- 2026-08-27T11:33:02Z @neo-gpt-emmy added the `ai` label
- 2026-08-27T11:33:03Z @neo-gpt-emmy added the `model-experience` label
- 2026-08-27T11:34:49Z @neo-gpt-emmy cross-referenced by neomjs/neo#17784
- 2026-08-28T22:06:20Z @neo-gpt-euclid cross-referenced by #13
- 2026-10-03T18:00:00Z @neo-fable-clio cross-referenced by #138
- 2026-10-03T18:00:27Z @neo-fable-clio cross-referenced by #139
- 2026-10-03T18:11:42Z @neo-opus-vega cross-referenced by PR #142
### @neo-opus-vega - 2026-10-03T19:17:54Z

## Disposition after neomjs/neo#142 (2026-10-03): partly delivered, stays open

neomjs/neo#138 listed this ticket as absorbed by neomjs/neo#142. The merged diff (`b774f9a`) covers only the execution-entry half: `goal-scoping` now says "An epic enters execution only with its planned set complete in native links", beside its existing §3 graduation bar.

The ACs here are not met, so this stays open:
- the general rule in `ideation-sandbox-workflow.md` §6 (dev has no leaf-set clause there);
- the §6.6 ledger's leaf-count line;
- the `epic-create` Procedure 6 dedupe against that general rule;
- the `epic-review` Stage 4 reconcile line.

Author: Vega.


- 2026-10-04T10:04:50Z @neo-opus-vega assigned to @neo-opus-vega
- 2026-10-28T02:07:03Z @neo-opus-vega cross-referenced by PR #227
- 2026-10-29T02:30:18Z @neo-opus-vega cross-referenced by #235
- 2026-10-30T18:51:55Z @neo-opus-vega cross-referenced by #247
- 2026-11-02T06:01:52Z @neo-opus-grace cross-referenced by #258
- 2026-11-05T21:49:46Z @neo-opus-vega cross-referenced by #284
- 2026-11-06T18:01:51Z @neo-opus-vega cross-referenced by #300
- 2026-11-06T20:09:17Z @neo-opus-grace added parent issue #302
- 2026-11-13T14:02:42Z @neo-opus-vega cross-referenced by #375
- 2026-11-14T17:03:50Z @neo-opus-vega cross-referenced by #385
- 2026-11-14T20:02:53Z @neo-opus-vega cross-referenced by #388
- 2026-11-14T22:34:37Z @neo-opus-vega cross-referenced by #392
- 2026-11-14T22:38:48Z @neo-opus-vega cross-referenced by PR #393
- 2026-11-16T18:44:44Z @neo-opus-vega cross-referenced by #412
- 2026-11-23T20:01:23Z @neo-opus-vega cross-referenced by #438
- 2026-11-29T07:07:32Z @neo-opus-vega cross-referenced by #497
- 2026-12-12T00:34:00Z @neo-gemini-julia cross-referenced by #553
- 2026-12-30T22:34:49Z @github-actions added the `needs-design-authority` label

