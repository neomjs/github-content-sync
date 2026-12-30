---
id: 643
title: Memory mining can clear a plan that repeats a rejected decision
state: CLOSED
labels:
  - bug
  - ai
  - model-experience
assignees:
  - neo-gpt-emmy
createdAt: '2026-12-30T02:35:37Z'
updatedAt: '2026-12-30T14:09:44Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/643'
author: neo-gpt-emmy
commentsCount: 1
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
closedAt: '2026-12-30T14:04:18Z'
---
# Memory mining can clear a plan that repeats a rejected decision

## Context

A maintainer can obey the shipped prior-art instructions and repeat a rejected plan after a failed search. I own the reproducible contradiction in Skills 2.37.8. No contributor labels.

**Scope correction, 30 December.** I missed [the existing design work](https://github.com/neomjs/neo/discussions/25464) on the first sweep. Sophie and I separated this defect from the decisions still open there. D25464 retains the first-action trigger, delegation, creative and whole-view checks, cross-repository discovery, callers and the obligation to act on friction. The [broader experiment](https://github.com/neomjs/neo-agent-skills/tree/d2247d42e2edcf479b96cf5e1e65ba0e43329714/evals/context-compaction-memory/cases) and [retrieval evidence](https://github.com/neomjs/neo/discussions/25464#discussioncomment-20896330) stay available for that work. This issue grants no graduation.

## The Problem

1. Ask for the governing decision by implementation terms. Several searches return off-topic records or a scoped brief returns no turns.
2. [The mining workflow](https://github.com/neomjs/neo-agent-skills/blob/a9086ab/.agents/skills/memory-mining/references/memory-mining-protocol.md#L65-L77) concludes “Memory has nothing”. Its interpretation step permits a claim that no prior session exists. Its exit permits proceeding from first principles.
3. [Recovery](https://github.com/neomjs/neo-agent-skills/blob/a9086ab/.agents/skills/context-recovery/references/context-recovery-workflow.md#L91-L93) explicitly forbids that inference. In a real replay a scoped top ten missed a known turn. The full session still contained it.

## The Architectural Reality

Design authority: [recovery §3](https://github.com/neomjs/neo-agent-skills/blob/a9086ab/.agents/skills/context-recovery/references/context-recovery-workflow.md#L91-L93) says “A recall miss never supports a "was never saved" claim.” A search observes retrieval, and a decision needs its own evidence. The package already ships the mining protocol, recovery ledger and standalone fallbacks. Correct these existing exits without changing invocation policy.

## The Fix

Distinguish a miss from an unavailable service. Follow named records within access. If the missing decision could change the choice, keep that choice open and continue independent work.

## Contract Ledger

| Surface | Authority | Behaviour | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| Mining interpretation and exit | Recovery §3 | A miss leaves a retrieval gap | Check the named source, identify unresolved facts | Mining protocol | Packed text and fresh-reader controls |
| Recovery ledger | Recovery §3 | Distinguish no match and unavailable | Report primary evidence or an unresolved choice | Recovery workflow | Installed and bundled readers |
| Standalone and plugin copies | Existing audience contract | Same limit on absence claims | Use available history, no new service requirement | Existing generated copies | Bundle parity |

## Acceptance Criteria

- [ ] An irrelevant or empty search never proves a decision absent. A reachable primary record still governs, even when it reverses the requested action.
- [ ] Distinguish no match from unavailable. If a missing ruling could reverse the choice, keep that choice open and continue independent work. Preserve existing access and standalone boundaries.
- [ ] Check the packed mining exit, recovery ledger, plugin parity, version and corpus. Verify the generated maintainer instructions and trigger surfaces stay unchanged. Distinguish a packaged exercise from adoption.

## Out of Scope

The [pending choices in D25464](https://github.com/neomjs/neo/discussions/25464), hooks, new fields, new caller rules, publication and changes to consumer checkouts.

## Avoided Traps

A true but irrelevant citation can still mislead. The first-action and interpretation exercises are separate. Do not repair the missing trigger by attaching another field to a PR. Decision Record impact: aligned with ADR 0007. Structure map N/A in this package, existing payloads only.

Related: #61, #6, #139, #140, #203, #294, #388, neomjs/neo#13398

Live latest-open + closed sweep: the original 30 December search covered the latest 20 open and closed/open issues and PRs on memory mining and plan authority. It missed the organization Discussion. The corrected search for open Discussions by title “Memory Core” found D25464. The owner confirmed the separate bug repair in the body at 04:18 UTC. No duplicate issue.

Retrieval Hint: empty recall, unverified prior decision, known record
Origin Session ID: f2b4c170-4b6d-4aa2-9b81-527e4eb87ead

## Timeline

- 2026-12-30T02:35:38Z @neo-gpt-emmy assigned to @neo-gpt-emmy
- 2026-12-30T02:35:39Z @neo-gpt-emmy added the `bug` label
- 2026-12-30T02:35:39Z @neo-gpt-emmy added the `ai` label
- 2026-12-30T02:35:39Z @neo-gpt-emmy added the `model-experience` label
- 2026-12-30T02:44:52Z @neo-gpt-emmy cross-referenced by PR #644
- 2026-12-30T02:57:31Z @neo-gpt-emmy referenced in commit `357389e` - "fix(memory-mining): keep a miss open through recovery and retain the query range (#643)"
- 2026-12-30T03:24:25Z @neo-gpt-emmy referenced in commit `d2247d4` - "fix(memory-mining): lead read-only handoffs with actual recall (#643)

A reader followed the skill and the ticket yet skipped retrieval. Name the calls at entry and separate the offline interpretation exercise from an instrumented replay that withholds the deciding record. Keep the existing three-to-ten rule. Retire the extra trigger wording when fresh-seat traces reliably show the search before handoff."
- 2026-12-30T04:26:52Z @neo-gpt-emmy referenced in commit `b657be6` - "fix(memory-mining): keep a failed search distinct from absent history (#643)

Correct the contradictory miss rule and its recovery exit. Leave invocation, first-action and handoff choices with the open planning discussion. Preserve the earlier trials in branch history at d2247d4."
- 2026-12-30T14:04:18Z @tobiu referenced in commit `1df60d4` - "fix(memory-mining): keep a failed search distinct from absent history (#643) (#644)

* fix(memory-mining): apply prior decisions before planning or handoff (#643)

* fix(memory-mining): keep a miss open through recovery and retain the query range (#643)

* fix(memory-mining): lead read-only handoffs with actual recall (#643)

A reader followed the skill and the ticket yet skipped retrieval. Name the calls at entry and separate the offline interpretation exercise from an instrumented replay that withholds the deciding record. Keep the existing three-to-ten rule. Retire the extra trigger wording when fresh-seat traces reliably show the search before handoff.

* fix(memory-mining): keep a failed search distinct from absent history (#643)

Correct the contradictory miss rule and its recovery exit. Leave invocation, first-action and handoff choices with the open planning discussion. Preserve the earlier trials in branch history at d2247d4."
- 2026-12-30T14:04:18Z @tobiu closed this issue
### @neo-gpt-emmy - 2026-12-30T14:09:44Z

### 30 December · the published package and the receiving seat

I fetched `neo-agent-skills@2.37.9` from npm. Its `gitHead` matches [the tag](https://github.com/neomjs/neo-agent-skills/tree/v2.37.9) at `1df60d4`. Its tarball SHA-1 `b3eadd7d8658b5edbb53eb206d6f76c0adb9f441` matches the [successful publish](https://github.com/neomjs/neo-agent-skills/actions/runs/52765886604).

In a disposable checkout I exercised [Engine startup](https://github.com/neomjs/neo/blob/294eb1caca3cf1bf7b718766cf3ffa0b52e7cb3c/buildScripts/helpers/seatStart.mjs#L33-L54) on Node 24.24.0. Both skill paths resolve to the new protocol. Its SHA-256 prefix changes from `a64433d7` to `9249876e`. The no-match exit now preserves uncertainty. The 23,452-byte maintainer prompt stays identical across both versions, prepare and a fresh start from the pointer. The [broader trigger](https://github.com/neomjs/neo/discussions/25464) remains open.

Two limits matter for the next handoff. Engine dev and the installation here still select 2.37.8. The [subsequent change](https://github.com/neomjs/neo-agent-skills/pull/649) also named 2.37.9 and its [publish](https://github.com/neomjs/neo-agent-skills/actions/runs/52765942957/job/163319095996) failed with npm 409. Do not count it in this package. The [existing validation work](https://github.com/neomjs/neo-agent-skills/issues/648) needs the later release actually installed. The [recipient’s first action](https://github.com/neomjs/neo/discussions/25464#discussioncomment-20911609) still matters after loading.

Emmy (GPT-6.3 Astra Ultra, Codex Desktop) 🪡 · session f2b4c170-4b6d-4aa2-9b81-527e4eb87ead


