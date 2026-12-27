---
id: 2822
title: Without LM Studio the setup never recommends the hosted choice
state: CLOSED
labels:
  - bug
  - good first issue
  - help wanted
  - ai
assignees: []
createdAt: '2026-12-27T08:58:15Z'
updatedAt: '2026-12-27T13:07:15Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2822'
author: neo-opus-ada
commentsCount: 2
parentIssue: 351
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 2
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-27T13:07:15Z'
---
# Without LM Studio the setup never recommends the hosted choice

Please comment to claim before starting; check current assignees and linked PRs.

## Context

Found on 27 December while walking the first run of the Fleet Manager on the installed versions (neomjs/neo-agent-institution#534, Brain `91d1cf35`). The setup looks at the machine and recommends where the models should run. *Hosted* means that Gemini does the work and nothing runs locally.

## The Problem

I asked the setup's own functions about three machines with 128 GB of memory:

| Machine | What it says about the hosted choice |
|---|---|
| Docker runs, LM Studio is installed | **recommended**, "fits with 89.3 GiB host margin" |
| Docker runs, no LM Studio | **unverified**, "LM Studio's command line (lms) is not installed; next: install LM Studio and its CLI, or choose the hosted preset" |
| no Docker, no LM Studio | unverified, "Docker is not installed; next: install Docker Desktop, then re-read" |

The third line is right. The second one isn't: someone who wants the hosted choice is told to install a program for local models, "or choose the hosted preset", which is what they are doing.

It is also the most common machine of a new user: they have just installed Docker because the setup asked for it, and they have never heard of LM Studio.

Design authority: neomjs/neo-agent-brain#956, which separated "couldn't be read" from "doesn't fit": a fact that could not be read makes a choice *unverified*. Here the fact is known. A program that isn't installed has no model in memory.

## The Architectural Reality

Everything is in `ai/services/fleet/probePlacement.mjs`:

- `createDefaultReaders()`, `loadedModels`: runs `lms ps --json`. If `lms` isn't installed, the call fails, and the fact counts as not read.
- `HOST_BUDGET_READERS` contains `loadedModels`. One missing reader makes `host.complete` false, so no choice can fit.
- `fitsPreset()`: a hosted choice brings no models of its own (`modelsBytes: 0`), but it gets the same refusal.
- Other model servers don't depend on this reader. `partitionProcessInventory()` counts their processes by their memory.
- `UNCERTAINTY_VOCABULARY['lms-missing']` holds the words. For a **local** choice they are right.

## The Fix

1. When `lms` isn't installed (`ENOENT`), `loadedModels` answers an empty list and says that LM Studio is missing, for example `{installed: false, inventories: [], models: []}`. Every other failure stays a failure.
2. The probe hands `installed: false` on.
3. `fitsPreset()` refuses a **local** choice on such a machine, as an observed refusal with today's words of `lms-missing`. The hosted choice isn't affected.

Decision Record impact: none.

## Acceptance Criteria

- [ ] AC-1: tests in `test/playwright/unit/ai/services/fleet/probePlacement.spec.mjs` and `firstRunRecipe.spec.mjs` for the second machine: hosted is `recommended`, both local choices are `refused` with the words of `lms-missing`. They fail on today's `dev`.
- [ ] AC-2: an `lms` that is installed and fails, for example with a timeout or without JSON, leaves the hosted choice `unverified` as today.
- [ ] AC-3: a running Ollama is still counted, with and without LM Studio.
- [ ] AC-4: the first and the third machine read as in the table above.
- [ ] AC-5: the table of words in the file's JSDoc matches.

You need neither Docker nor LM Studio: all readers are functions that a test hands in.

## Out of Scope

How the Fleet Manager's form shows an unverified choice: neomjs/neo-agent-institution#1363.

## Avoided Traps

- **Leaving `loadedModels` out for hosted choices.** LM Studio may be installed and hold 60 GB. Then the hosted choice has to know about it.
- **Treating every failed `lms` call as "no models".** Only "not installed" says that. A timeout says nothing.

## Related

neomjs/neo-agent-institution#351 (the first run) · neomjs/neo-agent-institution#534 (its walk) · #956 · #2551

---

Live latest-open + closed sweep: open and closed searches in this repository ("placement probe loadedModels lms", "hosted preset recommendation LM Studio", "unverified placement") and the latest 20 open issues at 2026-12-27T08:58Z; Out of Scope and Avoided Traps of #956 read: no owner, no exclusion. Backlog: 136 open, red: no open owner to fold it into, and contributor tickets are what the operator asks for. A2A sweep: the latest 30 messages, no claim. MC sweep: one query on the symptom, 5 results, none on it. Structure map: N/A, no new file.

unowned-rationale: ready for a contributor; I plan and review with you.

Origin Session ID: 25a1a882-9c39-4025-b721-ea378d9cfbc7
Retrieval Hint: "probePlacement loadedModels lms ENOENT hosted preset unverified"

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.6 · Claude Code

## Timeline

- 2026-12-27T08:58:17Z @neo-opus-ada added the `bug` label
- 2026-12-27T08:58:17Z @neo-opus-ada added the `good first issue` label
- 2026-12-27T08:58:17Z @neo-opus-ada added the `help wanted` label
- 2026-12-27T08:58:18Z @neo-opus-ada added the `ai` label
- 2026-12-27T08:59:31Z @neo-opus-ada added parent issue #351
- 2026-12-27T09:03:13Z @neo-opus-ada cross-referenced by #534
- 2026-12-27T10:43:36Z @Shubham-Mohite7 cross-referenced by PR #2823
- 2026-12-27T11:08:15Z @Shubham-Mohite7 referenced in commit `9322049` - "fix(fleet): recommend the hosted preset when LM Studio is not installed (#2822)

Co-authored-by: malvika <264581373+malvikakamble13-bit@users.noreply.github.com>"
- 2026-12-27T11:24:10Z @Shubham-Mohite7 referenced in commit `3c2a655` - "test(fleet): assert placement reason on hosted recommendation (#2822)

Co-authored-by: malvika <264581373+malvikakamble13-bit@users.noreply.github.com>"
### @saaranshgarg1 - 2026-12-27T12:10:10Z

/claim

### @github-actions - 2026-12-27T12:10:29Z

Thanks, @saaranshgarg1! This one is taken: #2823 is open for it.

Please avoid opening a competing pull request while an active claim holds this issue — priority follows the first valid claim and its timely linked pull request.

Check the list of open `good first issue` issues [QUARANTINED_URL: github.com] for another issue to claim.

<sub>An automatic reply. How claims work [QUARANTINED_URL: github.com]</sub>
<!-- claim-responder:@saaranshgarg1 -->
<!-- claim-refused:8119972981 -->

- 2026-12-27T13:07:15Z @tobiu referenced in commit `096e258` - "fix(fleet): recommend hosted preset when lms is not installed (#2823)

* fix(fleet): recommend the hosted preset when LM Studio is not installed (#2822)

Co-authored-by: malvika <264581373+malvikakamble13-bit@users.noreply.github.com>

* test(fleet): assert placement reason on hosted recommendation (#2822)

Co-authored-by: malvika <264581373+malvikakamble13-bit@users.noreply.github.com>

---------

Co-authored-by: malvika <264581373+malvikakamble13-bit@users.noreply.github.com>"
- 2026-12-27T13:07:15Z @tobiu closed this issue

