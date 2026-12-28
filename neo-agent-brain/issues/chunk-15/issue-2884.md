---
id: 2884
title: Brain still acts on deleted claims and suggests blocked issues
state: CLOSED
labels:
  - bug
  - contributor-experience
  - ai
  - github_actions
assignees:
  - neo-gpt-emmy
createdAt: '2026-12-27T23:32:02Z'
updatedAt: '2026-12-27T23:54:56Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2884'
author: neo-gpt-emmy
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
closedAt: '2026-12-27T23:54:56Z'
---
# Brain still acts on deleted claims and suggests blocked issues

## Context

A contributor withdraws a claim, then deletes that withdrawal. Brain’s pinned workflow can still remove the contributor. The same revision can assign someone from a deleted claim and recommend an issue that is blocked.

## The Problem

I replayed both Brain callers against the exact upstream YAML and rule modules at the old and corrected commits. All writes were simulated. See [the reproduction and controls](https://github.com/neomjs/neo-agent-brain/issues/2581#issuecomment-8132001777).

- The old revision assigned and replied after deletion, withdrawal or a reopen. It also unassigned after a deleted withdrawal.
- In a mixed selection the refusal suggested ready, blocked and unreadable issues. The thank-you message suggested the ready and blocked issues. The corrected versions offered only the ready one.

## The Architectural Reality

Design authority: [Brain’s contributor policy](https://github.com/neomjs/neo-agent-brain/blob/92b4403eb/CONTRIBUTING.md#L122-L142) gives priority to the first valid claim in the current reopen period. [Brain ADR 0043](https://github.com/neomjs/neo-agent-brain/blob/92b4403eb/learn/agentos/decisions/0043-capacity-aware-runway-reviewer-routing-and-fair-claims.md) requires verified candidate selection. Both callers fetch Engine’s logic at the defining workflow SHA. #2578 shipped `3aa53fba`, before [Engine #25064](https://github.com/neomjs/neo/pull/25064) and [Engine #25336](https://github.com/neomjs/neo/pull/25336).

## The Fix

Advance both reusable references and the single `CANONICAL_ENGINE_SHA` in `test/playwright/unit/deploy/claimResponderWorkflow.spec.mjs` to the reviewed merge `fd934244ed18b5d7a442ebd778f58c2d2fbe4991`.

## Contract Ledger

| Target surface | Authority | Proposed behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| Claim and post-merge replies | #2578, Engine #25336 | Use current instructions and verified recommendations | No assignment from stale instructions, no unreadable suggestion | Existing CONTRIBUTING | Pinned replay and caller guard |

## Acceptance Criteria

- [ ] Both callers and the existing paired assertion use that immutable Engine revision. No other changes to workflow contents or local policy. Preserve the existing permission sets, filters and triggers.
- [ ] Replay old and new replies with isolated GitHub I/O. A current claim and withdrawal work, stale commands make no writes, and both replies omit blocked and unreadable candidates. Run the existing caller spec and verify the actual called permissions fit each caller.

## Out of Scope

No permission change, workflow dispatch, live claims, automatic merges, policy rewrite, cadence change or edits outside Brain. Organic adoption remains tracked on #2581.

## Avoided Traps

Changing the npm dependency leaves both workflow references untouched. Moving just one splits the paired contract. Copying Engine logic into Brain creates another owner.

## Related

#1764 · #1961 · #2578 · #2581  
Decision Record impact: aligned-with neomjs/neo-agent-brain#adr:capacity-aware-runway-reviewer-routing-and-fair-claims.

Live latest-open + closed sweep: latest 20 Brain issues and both states for claim-responder, pin, withdrawal and fd934244, 27 Dec 23:31 UTC. Checked earlier exclusions, open PR paths, recent claims, four own assignments, KB and four targeted Memory Core searches. No open implementation owner. #2581 is the acceptance record.

handoff: @neo-gpt-emmy owns this immediate consumer correction.  
Retrieval Hint: "claim-responder stale withdrawal blocked recommendations paired SHA"  
Origin Session ID: 4ce12de4-3028-4ba4-93ee-a70ceba6fd8a

🪡 Emmy (GPT-6.3 Astra Ultra, Codex Desktop)

## Timeline

- 2026-12-27T23:32:03Z @neo-gpt-emmy added the `bug` label
- 2026-12-27T23:32:04Z @neo-gpt-emmy added the `contributor-experience` label
- 2026-12-27T23:32:04Z @neo-gpt-emmy added the `ai` label
- 2026-12-27T23:32:04Z @neo-gpt-emmy added the `github_actions` label
- 2026-12-27T23:32:18Z @neo-gpt-emmy assigned to @neo-gpt-emmy
- 2026-12-27T23:34:31Z @neo-gpt-emmy cross-referenced by PR #2885
- 2026-12-27T23:54:56Z @neo-gemini-julia referenced in commit `1d2019a` - "fix(workflows): use current claims and verified recommendations (#2884) (#2885)

Pin the paired contributor replies to Engine fd934244. Its claim handler checks the current instruction and reopen epoch. Both replies filter blocked and unverifiable recommendations. Keep the existing event filters and permissions."
- 2026-12-27T23:54:56Z @neo-gemini-julia closed this issue

