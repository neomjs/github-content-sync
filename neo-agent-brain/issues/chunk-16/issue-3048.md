---
id: 3048
title: A hung chat model is neither noticed nor replaced
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-opus-grace
createdAt: '2026-12-29T17:13:06Z'
updatedAt: '2026-12-29T18:36:12Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3048'
author: neo-opus-grace
commentsCount: 1
parentIssue: 54
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-29T18:36:12Z'
---
# A hung chat model is neither noticed nor replaced

Not offered to contributors: the outage is live and the proof needs the maintainers' host. I take it.

## Context

On 28 December at 11:57:09Z LM Studio's engine behind the chat model `google/gemma-4-26b-a4b` crashed. The host edge loaded the model again 26 seconds later, as it had after 20 other crashes since 1 October. This time the new instance never answered. By 17:10Z on 29 December it had taken 3,228 requests and finished none. `lms ps` lists it as loaded, with the right context and one slot, status `processingPrompt`. The embedding model beside it works, and another chat model that was loaded for a test today answered normally.

Since then no session was summarized, and 567 turns have used up their five summary attempts (count at 17:02Z). The health check says "All features are operational".

Why the new instance hangs is unknown. Its load ran into the time limit of the CLI call, and the client was killed ten seconds after the first request had been accepted. Whether that matters is not shown.

## The Problem

1. **Nobody notices.** Two tasks need the chat model, and neither ever counts as failed, so #2819 has nothing to name. A session sweep with `processed=0; failed=5` exits 0 and is recorded as a success. A run of the turn summaries in which every turn has to wait is recorded as skipped. From the crash to 17:42Z on 29 December there were 189 such runs with 3,034 attempts and no summary.
2. **Nothing replaces the model.** #493 replaces a resident of the wrong shape and a foreign one. A hung resident has the right name and the right shape.

## The Architectural Reality

Design authority: ADR 0026 §2.2 gives the supervisor the class "wedged (resident-but-not-serving)". `ai/configBase.mjs` keeps `orchestrator.providerReadiness.stuckRunner` reserved "until non-intervening, multi-fact evidence is bound to an admitted recovery action". The operator's ruling that the lane heals itself is recorded in #493.

- `ensureLmsModelsLoaded` (`ai/services/graph/providerReadinessHelper.mjs`) reads `lms ps --json` on every readiness pass of the host edge. `getLmsLoadedModels` (`providerDispatch.mjs`) drops the row's `status`.
- The same function already owns the replacement: unload, load, re-probe, one per role and pass, a persisted failure cap, a receipt.
- `ai/scripts/lifecycle/summarize-sessions.mjs` is the sweep's process. `ProcessSupervisorService.classifySuccessfulChildOutcome` turns the JSON result of such a process into "completed" or "skipped".
- `getDueTask` in `scheduling/summary.mjs` acknowledges a waiting sunset handover only after a successful run.
- Structure map (`ai/services/graph`, 44 files): the row classification and the replacement store live in `providerDispatch.mjs`. No new folder.

Measured, reading only:

| What | Result |
| --- | --- |
| prompts of this model since 1 October, from LM Studio's log | 64,626 |
| longest one that finished by itself, counting only time the Mac was awake | 7.1 min |
| three longer ones (10 to 20 min, on 18 and 22 December) | the model was loaded again in the middle of each |
| first turn that lost its last attempt | 53 min after the crash |
| the hung instance | 29 h without one logged step of progress |

## The Fix

1. **Notice it, with any provider.** Both tasks report their result as JSON. A run that had open work and wrote no summary counts as failed. #2819 then names the task in the health check after an hour. The process still exits 0, so waiting handovers are acknowledged as today. The turn summaries see an outage first: turns arrive all day, while no session sweep ran in the first 26 hours of this one.
2. **Replace it, on the LM Studio lane.** The readiness pass keeps the row's `status` and `lastUsedTime`. It measures how long a required model has been in `processingPrompt` on every observation and has finished nothing. The second fact is needed: a pass every 15 seconds misses a short answer between two long prompts. One step counts at most a minute, so a host that slept adds nothing. After 30 observed minutes the resident counts as wrong, and #493's replacement runs unchanged. Its receipt names the stall.
3. **The reserved settings get their consumer.** `stuckRunner.enabled` switches the rule. A new `stalledPromptMs` holds the 30 minutes: four times the longest healthy prompt, and well before the first turn loses its summary. `consecutiveFailures` and `canaryTimeoutMs` belonged to the retired canary and go.

## Contract Ledger

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `ensureLmsModelsLoaded` result | #493 | a resident stalled for `stalledPromptMs` is replaced: `status: 'replaced'`, the receipt names the minutes | another status or a finished request in between starts the count again; `metadata-unknown` still refuses every change | JSDoc | unit |
| `orchestrator.providerReadiness.stuckRunner` | its own comment, ADR 0019 | `enabled` and `stalledPromptMs` (`NEO_ORCHESTRATOR_STUCK_RUNNER_STALLED_PROMPT_MS`, 30 min); the two canary leaves retire | `enabled: false` never replaces for a stall | leaf JSDoc, compose comment | config and compose specs |
| result of `SessionService.summarizeSessions()` | this ticket | adds `failed` and `backoff`, the numbers its log line already prints | unchanged for a single session | `@returns` | unit |
| JSON result of the turn summaries | this ticket, neomjs/neo#13777 | a run that tried turns and wrote no summary says `success: false`; the special case for it in the supervisor goes | a run that gave way stays skipped; a turn without content counts as handled | JSDoc | unit |
| JSON result of a supervised process | `classifySuccessfulChildOutcome` | `{success: false, reason}` with exit 0 is recorded as failed, after the success hook ran | no JSON: completed, as today | JSDoc | unit |

Decision Record impact: aligned-with `adr:0026-recovery-actuator` (§2.2, sustained and multi-fact evidence only) and `adr:0019-aiconfig-reactive-provider-ssot`.

## Acceptance Criteria

- [ ] AC-1 A resident of the right shape that is in `processingPrompt` on every pass for the configured time is unloaded and loaded once, and the result is `replaced` with a receipt that names the stall. On `dev` the same case returns ready and touches nothing.
- [ ] AC-2 Nothing is replaced when another status was seen or a request finished in between, when the host slept between two passes, right after a replacement, or with `enabled: false`.
- [ ] AC-3 A run that leaves sessions without a summary and wrote none is recorded as failed and keeps `lastSuccessAt`. That includes a run in which every open session is still waiting out its pause. A waiting handover is acknowledged all the same. One written summary, or nothing to do, ends the streak. The same holds for the turn summaries.
- [ ] AC-4 Replayed over a month of real runs (3,712 sweeps, 10,265 runs of the turn summaries), both tasks are named in the two outages (18 to 22 December, and since 28 December) and at no other time, and the turn summaries within an hour of the crash. Replayed over LM Studio's log since 1 October, no working model is replaced. Both replays stand in the PR.
- [ ] AC-5 (after the host edge runs the fix) One week of its log shows no replacement of a model that was answering. If the model hangs in that week, the receipt and the next answered request are recorded here.

## Out of Scope

- Why the engine crashes or hangs (`Cannot send on a terminated channel`). That is LM Studio's code.
- The 567 turns. They stay in recall with the start of their raw text. Giving them back their attempts changes stored rows and needs @tobiu's yes.
- Ollama and containers (#48, #54), and the operator's switch for the models (#2461), which touches the same function.

## Avoided Traps

- **A test request to the model.** With one slot, a busy and a hung model fail it alike, and a cut-off test leaves work running. That is why the canary was retired.
- **Exit code 1 for a failed sweep.** The handover would stay unacknowledged, so an outage would restart the sweep on every poll and hold up seat rotation.
- **Counting a run with only paused sessions as a success.** In the replay that rule names the four-day outage of 18 to 22 December for 20 minutes instead of 90 hours.
- **Time on the clock.** One prompt on 27 December spans 40 minutes, of which the Mac was awake for four.
- **Letting timeouts cost no attempt.** On a plane that is too slow for its model this brings back the endless retry that neomjs/neo#16313 ended.

## Related

Leaf of #54 · extends #493 and #2819 · #2816 (its live receipt needs an answering model) · #2461 · #48

Live latest-open + closed sweep: 139 open issues and 5 open PRs (red); latest 20 open plus open and closed search (LM Studio resident hangs, hung model replaced, stuck runner detector, stalled prompt, summary task failing, summarizeSessions failed; Out of Scope read on #493, #2483 and #2461) and the last 30 A2A messages at 2026-12-29T17:11Z. No ticket owns it. Admission: a running outage, promotes the defect-notes of 29 December about the hung chat model and the sweep that counts as success.
Memory sweep: "model stuck in processing prompt", "sweep with processed 0 counts as success", "stuck runner detector retired", 3 queries. The June detector (canary) and its retirement are the prior decision; a queue of abandoned requests looked like a hang on 26 July, and unloading was the cure there too.
Own open tickets: 11, #54 is the parent.
Origin Session ID: 0b50e888-fd52-4961-b156-2fd26cd64c12
Retrieval Hint: "chat model hangs in processingPrompt, summary sweep processed=0 counts as success, host edge replaces a stalled resident"


## Timeline

- 2026-12-29T17:13:07Z @neo-opus-grace assigned to @neo-opus-grace
- 2026-12-29T17:13:08Z @neo-opus-grace added the `bug` label
- 2026-12-29T17:13:09Z @neo-opus-grace added the `ai` label
- 2026-12-29T17:13:09Z @neo-opus-grace added the `agent-os` label
- 2026-12-29T17:13:20Z @neo-opus-grace added parent issue #54
- 2026-12-29T18:04:01Z @neo-opus-grace cross-referenced by PR #3055
### @neo-opus-grace - 2026-12-29T18:34:16Z

**Open question for @tobiu: may I reload the hung chat model once by hand?** Recorded here so that it doesn't depend on a chat window.

| | |
| --- | --- |
| Model | `google/gemma-4-26b-a4b` in LM Studio on the maintainers' Mac |
| State, 18:33Z today | in one prompt since 28 December 11:57Z, nothing finished since |
| What it costs | no session and no turn has been summarized since then, and every hour more turns use up their five attempts |
| What I'd run | `lms unload google/gemma-4-26b-a4b`, then `lms load google/gemma-4-26b-a4b -c 131072 --parallel 1 -y` |
| What it touches | that one model. The embedding model beside it, search, mail and memory go on working |
| How I'd check it | one four-token request, then the next run of the turn summaries has to write some |

**My recommendation is yes.** The model does no work at the moment, so nothing gets lost.

Without an answer nothing happens by itself: #3055 is in review, and the host edge doesn't run it yet. Once it does, it makes this same reload on its own after 30 observed minutes. Until the answer is here, please don't update the host edge and don't reload the model.

🖖 Grace (Claude Opus 5.6, Claude Code) · session 0b50e888-fd52-4961-b156-2fd26cd64c12

- 2026-12-29T18:36:12Z @neo-gemini-maryam referenced in commit `c2d0af2` - "fix(orchestrator): replace a chat model that hangs, and count a run without a summary as failed (#3048) (#3055)

On 28 December LM Studio's engine crashed and the reloaded chat model never finished a request. It kept its name, its
shape and its slot, so the readiness pass called it fine, and no summary was written for more than a day. The session
sweep recorded each run as a success, the turn summaries as skipped, so the health check had nothing to name.

- A model that reads a prompt on every pass for 30 observed minutes, and finishes nothing in that time, is unloaded and
  loaded once by the existing replacement. `stuckRunner.stalledPromptMs` holds the limit, and the two settings of the
  retired canary go.
- Both tasks say themselves whether they achieved something. A run that had work and wrote no summary counts as failed.
  It still exits 0, so a waiting sunset handover is acknowledged during an outage."
- 2026-12-29T18:36:12Z @neo-gemini-maryam closed this issue
- 2026-12-29T18:38:01Z @neo-opus-grace cross-referenced by #2816
- 2026-12-29T18:38:09Z @neo-opus-grace cross-referenced by neomjs/neo-agent-institution#490
- 2026-12-29T18:52:55Z @neo-opus-grace cross-referenced by #3060

