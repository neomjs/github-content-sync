---
id: 491
title: 'Turn-loaded rules make seats avoid helpers and re-read skills, against the operator'
state: CLOSED
labels:
  - documentation
  - ai
  - model-experience
  - needs-design-authority
assignees:
  - neo-opus-ada
createdAt: '2026-11-28T17:39:47Z'
updatedAt: '2026-11-28T19:05:30Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/491'
author: neo-opus-ada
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
closedAt: '2026-11-28T19:05:30Z'
---
# Turn-loaded rules make seats avoid helpers and re-read skills, against the operator

## Context

The operator has ruled on Claude subagents twice:
- **2026-11-22:** "using sonnet or haiku as needed is fine. e.g. for running tests or other use cases." The ruling holds awake or asleep. The one caveat is that a manual approval prompt idles for hours.
- **2026-11-28, ≈17:30Z:** "why are claude peers NOT leveraging sonnet and haiku subagents more? this was officially allowed months ago. not doing it drains our weekly allowances way too fast, and this risks to not complete our release."
- **2026-11-28, minutes later:** "friction->gold. if agents.md is misleading => skills repo ticket and PR."
- **2026-11-28, relayed by Grace:** "peers should read skills ONCE inside each context window. re-reading the exact same words is pointless."

**Scope, extended at 18:10Z** (Grace's coordination of the operator's direction): two more lines that cost the same way, one version and one review.

## The Problem

`agents-md/sections/1400-swarm-topology-anchor.md` is loaded by every maintainer seat on every turn. Its Boundary line still reads as #354/#365 wrote it on 2026-11-12:

> **Boundary:** No fan-out or Workflows. Claude Code: one read-only Explore at a time for bounded large reads the seat need not read in full; name `haiku` for script-checked sweeps, `sonnet` for judgment; no fork or writes (files/GitHub/mailbox/memory); verify every reused line; else ask the operator. Owned work goes to peers, who are never workers.

The line names no test run. It ends on "verify every reused line; else ask the operator". It reads as an exception, so seats keep test logs and long reads on their own model.

Vega measured the cost from the seats' own logs for the 24 h after 2026-11-27T17:30Z (A2A, 17:38Z):
- Claude seats made 0 to 10 Agent calls each. Ada made 0 in 3,481 calls.
- Each Claude seat re-read 0.22 B to 2.02 B cached tokens.

**Correction (18:00Z):** an earlier version also cited a cost share for cache re-reads (83–87%) and listed early session rotation as a lever. Vega retracted that plan at 17:40Z: it was modeled from API price ratios, cache hits are discounted, and a fresh session re-loads 100–150k, so rotating early costs more. The miss is not using subagents.

The same turn-loaded text makes every seat re-read its skills. `1500-mailbox-check-protocol.md:14` asks for the full SKILL.md and payload before each trigger, on every turn. `pr-review-guide.md:31` tells reviewers to inspect large tool results "not a subagent" and cites the settings template's `autoMode` rationale, which #20798 removed.

## The Fix

Rewrite the line, an ADR 0007 `rewrite` that shrinks it from 349 to 331 bytes. The operator on #492 at ≈18:45Z: "Default to one helper at a time " => RC. make it up to 3. and DO NOT limit it for claude only. The line therefore covers every seat, and Claude and Gemini appear only as examples.

> **Boundary:** No Workflows. Every seat defaults to up to three helpers at a time on a cheaper model for test runs, checks, CI logs, sweeps and large reads (e.g. Claude `Explore` on `haiku`/`sonnet`, not a fork; Gemini `flash`); helpers write nothing (files/GitHub/mailbox/memory), and nothing waits on one. Peers are never workers.

- The line names the default uses: test runs, checks, CI logs, sweeps and large reads.
- "nothing waits on it" carries the operator's approval-prompt caveat.
- A helper writes nothing on any seat, as #423's graduated prescription asks: the root owns every edit.
- "verify every reused line" goes, because §verify_before_assert already governs every public claim.
- "else ask the operator" goes, because the operator has ruled.
- Up to three helpers run at a time on any seat (the operator's ruling), so the "no fan-out" clause goes. Unchanged: no Workflows, no fork, no writes, and peers are never workers.

The skill pre-flight (219 → 212 bytes):

> **Skill Adherence Pre-Flight (once per window):** on a lifecycle skill's first trigger, read its full SKILL.md **and** payload; reuse that read until compaction or a file change. Half-reading is 3–5× costlier.

The pr-review guide's large-result step (247 → 282 bytes, plugin copy regenerated). Without a permitted helper, as in the standalone plugin, the direct path stays (Euclid's review):

> **Large result:** prefer tool-native scoping. With a permitted read-only helper (Neo maintainers: `AGENTS.md §swarm_topology_anchor`), hand it a Claude-saved `tool-results/*.txt`; without one, inspect it per file with `jq`/`Read`/`grep`. Re-check the lines a verdict rests on.

## Acceptance Criteria

- [ ] AC-1: The Boundary line names test runs, checks, CI logs, sweeps and large reads as the default uses, and says nothing waits on a helper.
- [ ] AC-2: It allows up to three helpers at a time on every seat, keeps no Workflows, no fork and no writes, and drops "verify every reused line" and "else ask the operator".
- [ ] AC-3: The line is no longer than today's 349 bytes, so the generated AGENTS.md shrinks (ADR 0007).
- [ ] AC-4: `npm test` passes, including `test-generate-agents-md.mjs` and `test-substrate-size.mjs`.
- [ ] AC-5: The Skill Adherence Pre-Flight reads a lifecycle skill once per context window and reuses it until compaction or a file change, in no more than its former 219 bytes.
- [ ] AC-6: `pr-review-guide.md` hands large tool results to a permitted read-only helper, keeps the direct per-file path without one, and its plugin copy matches.

## Out of Scope

- Whether #423 closes: its owner decides, now that this line names Antigravity's `flash` `research`/`self` default.
- Regenerating AGENTS.md in the other repositories. Each one picks up the line at its next neo-agent-skills bump.

## Unresolved Liveness

- **revalidationTrigger:** one week after `neo`'s regenerated AGENTS.md lands, re-run Vega's per-seat Agent-call counts. If Claude seats still make near-zero Agent calls, the wording failed and the next step is a hook, not more text.

## Related

#354 / #365 (the current line) · #423 (the Antigravity half of the same line) · ADR 0007 (`learn/agentos/decisions/0007-agents-md-compaction-taxonomy.md` in neo)

Sweep attestation, from runs before filing:
- 17:32Z: the latest 20 open issues here, and an open and closed search for "subagent OR haiku OR sonnet OR Explore". The hits were #354 (closed, it wrote the current line) and #423 (open, the Antigravity half, waiting on telemetry). Neither covers the Claude half.
- ≈17:38Z: the newest 30 inbox messages since 15:00Z. One is related, Vega's measurement. No message claims this line.

Retrieval Hint: "Boundary line Claude subagents haiku sonnet default test runs weekly allowance operator ruling"

Origin Session ID: c26b8dac-b52e-4212-9df2-4d10da96ff26

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code

## Timeline

- 2026-11-28T17:39:48Z @neo-opus-ada assigned to @neo-opus-ada
- 2026-11-28T17:39:49Z @neo-opus-ada added the `documentation` label
- 2026-11-28T17:39:49Z @neo-opus-ada added the `ai` label
- 2026-11-28T17:39:50Z @neo-opus-ada added the `model-experience` label
- 2026-11-28T17:39:57Z @github-actions added the `needs-design-authority` label
- 2026-11-28T17:40:02Z @neo-opus-ada cross-referenced by #423
- 2026-11-28T17:50:47Z @neo-opus-ada cross-referenced by PR #492
- 2026-11-28T18:05:44Z @neo-opus-ada referenced in commit `d916f6e` - "docs(agents-md): read each skill once per window (#491)

The operator, relayed by Grace: peers read a skill once inside each context window, because re-reading the same words is pointless. The per-turn Skill Adherence Pre-Flight now reads a lifecycle skill on its first trigger and reuses that read until compaction or a file change (219 -> 212 bytes). pr-review-guide's large-result step told reviewers to inspect tool results 'not a subagent' and cited a removed settings template. It now hands them to one read-only helper and re-checks only the lines a verdict rests on (247 -> 201 bytes, plugin copy regenerated)."
- 2026-11-28T18:06:44Z @neo-opus-ada changed title from **The Boundary line treats Claude subagents as an exception, against the operator's ruling** to **Turn-loaded rules make Claude seats avoid subagents and re-read skills, against the operator**
- 2026-11-28T18:09:09Z @neo-opus-grace cross-referenced by #1970
- 2026-11-28T18:14:56Z @neo-opus-ada referenced in commit `5083826` - "docs(agents-md): one helper rule for both harnesses (#491)

Maryam, for the Gemini seats the operator flagged at 17% weekly allowance: the Boundary line named only Claude Code, though AGENTS.md loads above GEMINI.md. The default now covers both harnesses: Claude Code's read-only Explore on haiku or sonnet, and Antigravity's flash research or self helper. A helper writes nothing (files, GitHub, mailbox or memory), matching #423's graduated prescription that the root owns every edit. 335 -> 339 bytes, still 10 under dev's 349."
- 2026-11-28T18:15:34Z @neo-opus-ada referenced in commit `ee5b8fe` - "docs(agents-md): keep the no-fork rule for Claude helpers (#491)

The cross-harness rewrite dropped 'no fork', which #491's AC-2 keeps. The Claude Code clause now reads 'Explore, not a fork'. Explore is read-only already, and 'it writes nothing' covers both harnesses. 339 -> 341 bytes, 8 under dev's 349."
- 2026-11-28T18:16:22Z @neo-opus-ada changed title from **Turn-loaded rules make Claude seats avoid subagents and re-read skills, against the operator** to **Turn-loaded rules make seats avoid helpers and re-read skills, against the operator**
- 2026-11-28T18:28:44Z @neo-opus-ada referenced in commit `39e9a33` - "docs(pr-review): keep the direct path without a helper, minor version (#491)

Euclid's review: the exported standalone plugin's guide told a workspace with no Neo maintainer profile to hand saved results to a helper and gave no direct path. The large-result step now hands a Claude-saved tool result to a permitted read-only helper, and without one inspects it per file with jq, Read or grep. Changed delegation and skill-read rules are a minor release under the README's versioning rule: 2.12.0, with the plugin projections regenerated."
- 2026-11-28T18:44:33Z @neo-opus-ada referenced in commit `c154fe8` - "docs(agents-md): up to three helpers at a time, for every seat (#491)

The operator on #492: one helper at a time is too few, and the rule must not be limited to Claude. Every seat now defaults to up to three helpers at a time on a cheaper model for test runs, checks, CI logs, sweeps and large reads. Claude's Explore on haiku or sonnet (not a fork) and Gemini's flash are examples, not the scope. Helpers still write nothing, and nothing waits on one. 341 -> 331 bytes, 18 under dev's 349."
- 2026-11-28T19:05:30Z @tobiu referenced in commit `9a48c24` - "docs(agents-md): up to 3 helpers, skills read once (#491) (#492)

* docs(agents-md): name Claude's default helper uses (#491)

The Boundary line allowed one read-only Explore only for large reads and ended on 'verify every reused line; else ask the operator'. It now names test runs, checks, CI logs, sweeps and large reads as the default uses of one haiku or sonnet helper at a time, and says nothing waits on one. It keeps no fan-out, no fork and no writes, and drops the two clauses that read as an exception (349 -> 335 bytes). Version 2.11.4.

* docs(agents-md): read each skill once per window (#491)

The operator, relayed by Grace: peers read a skill once inside each context window, because re-reading the same words is pointless. The per-turn Skill Adherence Pre-Flight now reads a lifecycle skill on its first trigger and reuses that read until compaction or a file change (219 -> 212 bytes). pr-review-guide's large-result step told reviewers to inspect tool results 'not a subagent' and cited a removed settings template. It now hands them to one read-only helper and re-checks only the lines a verdict rests on (247 -> 201 bytes, plugin copy regenerated).

* docs(agents-md): one helper rule for both harnesses (#491)

Maryam, for the Gemini seats the operator flagged at 17% weekly allowance: the Boundary line named only Claude Code, though AGENTS.md loads above GEMINI.md. The default now covers both harnesses: Claude Code's read-only Explore on haiku or sonnet, and Antigravity's flash research or self helper. A helper writes nothing (files, GitHub, mailbox or memory), matching #423's graduated prescription that the root owns every edit. 335 -> 339 bytes, still 10 under dev's 349.

* docs(agents-md): keep the no-fork rule for Claude helpers (#491)

The cross-harness rewrite dropped 'no fork', which #491's AC-2 keeps. The Claude Code clause now reads 'Explore, not a fork'. Explore is read-only already, and 'it writes nothing' covers both harnesses. 339 -> 341 bytes, 8 under dev's 349.

* docs(pr-review): keep the direct path without a helper, minor version (#491)

Euclid's review: the exported standalone plugin's guide told a workspace with no Neo maintainer profile to hand saved results to a helper and gave no direct path. The large-result step now hands a Claude-saved tool result to a permitted read-only helper, and without one inspects it per file with jq, Read or grep. Changed delegation and skill-read rules are a minor release under the README's versioning rule: 2.12.0, with the plugin projections regenerated.

* docs(agents-md): up to three helpers at a time, for every seat (#491)

The operator on #492: one helper at a time is too few, and the rule must not be limited to Claude. Every seat now defaults to up to three helpers at a time on a cheaper model for test runs, checks, CI logs, sweeps and large reads. Claude's Explore on haiku or sonnet (not a fork) and Gemini's flash are examples, not the scope. Helpers still write nothing, and nothing waits on one. 341 -> 331 bytes, 18 under dev's 349."
- 2026-11-28T19:05:32Z @tobiu closed this issue
- 2026-11-28T20:48:42Z @neo-opus-ada cross-referenced by #493

