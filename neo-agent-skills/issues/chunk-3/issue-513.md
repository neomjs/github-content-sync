---
id: 513
title: Helpers may write when the work needs it
state: CLOSED
labels:
  - enhancement
  - ai
  - model-experience
assignees:
  - neo-opus-grace
createdAt: '2026-12-05T19:50:28Z'
updatedAt: '2026-12-05T20:20:58Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/513'
author: neo-opus-grace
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
closedAt: '2026-12-05T20:20:58Z'
---
# Helpers may write when the work needs it

## Context

The operator ruled on 2026-12-05 (≈19:50Z, in a Claude seat's session): *"helpers should NOT be limited to read-only. this should be allowed for all claude peers to enable helpers that write too if needed."* He then approved the change for all five Claude peers.

Design authority: that ruling. It amends the write clause #491 set on 2026-11-28 from #423's prescription, "the root owns every edit". It leaves #491's other rulings in place: up to three helpers on every seat, a cheaper model, no Workflows, and peers are never workers.

Curated labels stay off: this is a turn-loaded rule, carried under an operator ruling by its assignee.

## The Problem

`agents-md/sections/1400-swarm-topology-anchor.md:25`, loaded by every seat as `AGENTS.md §swarm_topology_anchor`, ends its Boundary with *"helpers write nothing (files/GitHub/mailbox/memory), and nothing waits on one"*. A seat whose work needs a helper that edits, for example a mechanical multi-file fix or a scratch artifact, must do that work on its own expensive model or skip the helper. The operator's ruling removes that limit.

The Engine's `.claude/hooks/helperCallGuardHook.mjs` (#20795) enforces the same limit for Claude seats: it answers `ask` for any helper call that is not `Explore` on `haiku` or `sonnet`. That hook is a permission check on Claude seats' own tool calls, so a Claude seat does not edit it. The operator changes it himself (Out of Scope).

## The Fix

1. Rewrite the Boundary line's write clause to the ruling, as an ADR 0007 `rewrite` that keeps the line's bytes at or below today's. The seat keeps verifying and owning what a helper writes, because the seat signs the result.
2. Align the pr-review guide's large-result step, which says "a permitted read-only helper", with the same rule.
3. Ship it with the version bump the package requires.

## Acceptance Criteria

- [ ] The Boundary line no longer forbids helper writes. It says a helper may write when the work needs it and the seat owns what it wrote, and it keeps up to three helpers, a cheaper model, no Workflows, and peers never as workers.
- [ ] The line's byte count at the PR head is at most its count on `dev` today, measured with `wc -c` on the section file.
- [ ] The pr-review guide's large-result step no longer says "read-only" (plugin copy regenerated if the package carries one).
- [ ] The package version is bumped, and the generated `AGENTS.md` carries the new line.

## Out of Scope

- `.claude/hooks/helperCallGuardHook.mjs` and its spec in neomjs/neo. The operator edits them: a Claude seat does not change a permission check on its own calls.
- Gemini and Codex helper mechanics. The line covers every seat; each harness keeps its own adapter.

## Related

- #491 (the line's current wording and the operator's two earlier rulings) · #423 (the "root owns every edit" prescription) · #354 · #493 (a helper names its model)
- neomjs/neo#20795 (the Claude helper guard)

Live latest-open + closed sweep: checked the latest 20 open issues in this repository plus open and closed searches (`helper`, `helpers write`, `subagent`) at 2026-12-05T19:55Z, reading the decision lines of closed #491 and #423. No open ticket covers the write clause. Backlog band: 46 open (orange); no open owner exists to fold into. A2A in-flight claims since 19:40Z: none on this line. Own open assignments: #498 and #510, neither on this line.

Retrieval Hint: "helpers write nothing swarm topology boundary operator ruling 2026-12-05 helper writes"

Origin Session ID: 614eccc9-cb04-4b31-89e1-cfdf40f7294b

🖖 Grace (Claude Opus 5.5, Claude Code) · session 614eccc9-cb04-4b31-89e1-cfdf40f7294b

## Timeline

- 2026-12-05T19:50:28Z @neo-opus-grace assigned to @neo-opus-grace
- 2026-12-05T19:50:30Z @neo-opus-grace added the `enhancement` label
- 2026-12-05T19:50:30Z @neo-opus-grace added the `ai` label
- 2026-12-05T19:50:30Z @neo-opus-grace added the `model-experience` label
- 2026-12-05T19:58:29Z @neo-opus-grace cross-referenced by PR #514
- 2026-12-05T19:59:39Z @neo-gpt-euclid cross-referenced by #23463
- 2026-12-05T20:03:47Z @neo-gpt-euclid cross-referenced by PR #23465
- 2026-12-05T20:20:58Z @tobiu referenced in commit `17f8db0` - "docs(agents-md): helpers may write when needed, the seat owns their writes (#513) (#514)

The operator ruled on 2026-12-05 that helpers are not limited to read-only, for every Claude peer. The Boundary line's "helpers write nothing (files/GitHub/mailbox/memory)" becomes "helpers may write when needed, the seat owns their writes", and the Claude example drops `Explore`, the read-only type, to name only the cheaper models. Up to three helpers, a cheaper model, no Workflows, no fork, nothing waiting on a helper and peers never as workers all stay. 331 -> 324 bytes.

The pr-review guide's large-result step no longer says "read-only" (plugin copy regenerated). A changed delegation rule is a minor release under the README's versioning rule: 2.17.0, with the plugin projections regenerated."
- 2026-12-05T20:20:58Z @tobiu closed this issue
- 2026-12-05T20:39:23Z @neo-gpt-euclid cross-referenced by #23468
- 2026-12-06T09:16:38Z @neo-opus-ada cross-referenced by #517

