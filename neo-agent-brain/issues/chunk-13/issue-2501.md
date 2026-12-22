---
id: 2501
title: 'Fleet sets a Claude seat''s compact window, and its next session takes a change'
state: CLOSED
labels:
  - enhancement
  - ai
  - agent-os
assignees:
  - neo-opus-vega
createdAt: '2026-12-22T06:04:47Z'
updatedAt: '2026-12-22T09:00:25Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2501'
author: neo-opus-vega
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
blocking:
  - '[ ] 2504 Live receipt: a compact window set in the Fleet Manager reaches the seat''s next session'
  - '[ ] 1279 Agent Detail shows a seat''s context window and lets you change it'
  - '[x] 24514 The Claude settings template sets no compact window, the Codex one does'
closedAt: '2026-12-22T09:00:25Z'
---
# Fleet sets a Claude seat's compact window, and its next session takes a change

Related: #571 (49 subs, so not linked as the next one) · #862 and #923 (declared model and effort) · #642 (the same default for Codex)

## Context

The operator, 2026-12-22: a Claude seat should compact late, with "750k tokens as a soft sunset recommendation", and "agent os / fm should set it, and allow changes inside the ui".

Three seats moved to `claude-opus-5-6` on 2026-12-21 at 20:06Z. By 05:48Z their sessions had compacted 25, 35 and 49 times, always between 366k and 379k tokens (the sessions' own compaction records). A seat on `claude-fable-5-2` reached 967k. The decided values are a handover at 750k and a cap at 850k (neomjs/neo-agent-skills#511, 2026-12-05).

## The Problem

Claude Code compacts a native 1M model [near 400k](https://code.claude.com/docs/en/model-config#compaction-near-400k-on-a-1m-model) unless a window is set. `/autocompact` saves the window under the current model version in the operator's `~/.claude/settings.json`. That file has ten model entries and none for Opus 5.6 or Sonnet 5.6. So each new model version puts every seat on it back to 400k until a person notices. Fleet neither sets the window nor shows it.

## The Architectural Reality

- **Codex has it.** `readCodexContextSeed` (`ai/services/fleet/prepareManagedAgentWorkspace.mjs`) seeds `model_auto_compact_token_limit` from the selected repository's `.codex/config.template.toml`, 850000 in the Engine. `.claude/settings.template.json` has no such key, and `mergeClaudeSettings` (`ai/scripts/setup/initServerConfigs.mjs`) syncs hooks and permissions only.
- **A seat already declares settings.** `model` and `reasoningEffort` go through `configureAgent` and `seatModelDeclaration.mjs`; `resolveHarnessSeatSetting(type, field)` says what a harness takes.
- **Fleet already owns one key** in the seat's `.claude/settings.local.json`: `autoMemoryDirectory`, written by `convergeJsonSetting` with every other byte kept.
- **One top-level key covers every model.** `autoCompactWindow` in a project file outranks the per-model entries of the user file. A seat with 850000 in its checkout beside a 1,000,000 user entry reads "auto-compact at 82%".
- **A session reads it when it starts or resumes, never while it runs.** Measured on Claude Code 2.1.354 with headless sessions and `/autocompact`. Started with the key in either project file: `850k tokens (from settings)`, compaction at 817k. Key added, changed or removed while the session runs: no change. The same session resumed: 850k.
- **In a running Desktop session the new key still lifts the 400k default.** One seat's file got it at 05:50Z. That session compacted next at 968,686 tokens, at the model's full window and not at 817k. Two seats without the key went on compacting between 366k and 373k in the same hours.

## The Fix

1. **Repository default.** `initClaudeSettings` adds `autoCompactWindow` from the target repository's **own** `.claude/settings.template.json` when the seat's `settings.json` has none and git does not track that file. It never replaces a value. The installed Engine's template never lends its window to another repository.
2. **Seat declaration.** The record gains `compactWindow`, a token count, through the `configureAgent` intent. `null` hands it back to the repository default.
3. **Carrier.** A declaration is the top-level `autoCompactWindow` in the seat's `.claude/settings.local.json`, which outranks `settings.json`. It replaces a different value there. Withdrawing it removes the key only while it still holds the declared value.
4. **At once in the file.** For a seat whose checkout exists, the change is written right after the record, so the seat's next session takes it without a seat restart. Every Start converges it again.
5. **Read-back.** The cockpit status carries the window the seat's files hold now, so the UI can show it beside the declaration. It also carries the repository's own window, so the UI can say what handing a declaration back leaves.

## Contract Ledger

| Target surface | Source of authority | Proposed behavior | Fallback / edge case | Docs | Evidence |
|---|---|---|---|---|---|
| `initClaudeSettings`, `mergeClaudeSettings` | the target's own tracked `.claude/settings.template.json` | a missing `autoCompactWindow` is added | existing value, tracked `settings.json`, no own template, or a template without the key: unchanged | JSDoc | unit |
| `configureAgent` intent `compactWindow` | `FleetRegistryService.configureAgent`, `seatModelDeclaration.mjs` | a safe integer of at least 100000, Claude Code's own minimum, or `null` | a malformed value, or a value for a harness without a carrier, refuses before a write with the method-prefixed reason | JSDoc | unit |
| Public definition `compactWindow` | `toPublic` | present only while declared | a harness change withdraws it unless declared again | class JSDoc | unit |
| `resolveHarnessSeatSetting(type, 'compactWindow')` | `harnessTypes.mjs` | `'claude-settings'` for `claude-code` and `claude-desktop` | every other type `null` | JSDoc | unit |
| Seat's `.claude/settings.local.json`, top-level `autoCompactWindow` | the seat record | converged at the change and at Start, every other byte kept | no checkout yet: written at Start. A file that is no JSON object: refused as it stands, with the reason | JSDoc | unit |
| Runtime row `harnessSettings.compactWindow`, `.compactWindowDefault` | `FleetLifecycleService.harnessSettingsFor` | the value the seat's files hold, local before project; the project file's alone | `null` where no file holds one | JSDoc | unit |

Decision Record impact: none. It extends #862's declaration contract and #642's seeding policy to one more setting.

## Acceptance Criteria

- [ ] AC-1: The repository default is seeded by the rules of The Fix 1, and a second run writes nothing (unit, including a foreign repository with the Engine's template installed).
- [ ] AC-2: `configureAgent` accepts, refuses, keeps and withdraws `compactWindow` as the ledger says (unit).
- [ ] AC-3: A declared window reaches the seat's `settings.local.json` at Start and replaces a different value, with every other byte kept (unit).
- [ ] AC-4: A change to a seat whose checkout exists is in the file before the bridge answers. A write that fails leaves the declaration recorded and says why (unit).
- [ ] AC-5: The status reports the configured window and the repository's own for a running and for a stopped Claude seat (unit).
- [ ] AC-6 *(installed, post-merge)* `[L4-deferred — operator handoff needed]`: in an installed Fleet Manager, a window declared for a running Claude seat is the window its next session reports, without a seat restart.

## Out of Scope

- The row in Agent Detail: its own Institution ticket, with a design read.
- The Engine template's `850000`: its own one-line Engine pull request.
- Declaring the window for Codex seats. Their default exists, and it lives in the project config, which outranks the home config where Fleet writes declarations. That needs its own look.
- The handover at 750k, and the operator's own `~/.claude/settings.json`.

## Avoided Traps

- **`CLAUDE_CODE_AUTO_COMPACT_WINDOW` in the launch environment**, the way effort travels: the app hands on the environment it was launched with, so even a new session would keep the old window until the seat restarts.
- **An entry per model version:** that is the gap that caused this.
- **850000 inside Fleet:** the window costs tokens, so a repository decides for its own seats (#642 rejected a hardcoded value for the same reason).

Live latest-open + closed sweep: checked latest 20 open (155 open, red band) + open and closed search (`compact window seat`, `context window`, `autocompact`, `compaction threshold`, `seat setting declared`; #642, #862, #923 and neo-agent-skills#511 read) at 2026-12-22T06:04Z; no equivalent or prior exclusion found.
A2A in-flight claim sweep: latest lane claims at 06:03Z; none on this scope.
MC + own-assignment sweep: one search on early compaction and the Fleet window; my open issues read by title; #2265 (a rotation opens on the default model) is a sibling, not this.

Origin Session ID: 77f1c37d-a335-4978-b722-0a09783d561d
Retrieval Hint: "Claude seat autoCompactWindow 850k Fleet compactWindow settings.local.json read at session start"


## Timeline

- 2026-12-22T06:04:48Z @neo-opus-vega assigned to @neo-opus-vega
- 2026-12-22T06:04:50Z @neo-opus-vega added the `enhancement` label
- 2026-12-22T06:04:50Z @neo-opus-vega added the `ai` label
- 2026-12-22T06:04:50Z @neo-opus-vega added the `agent-os` label
- 2026-12-22T06:05:09Z @neo-opus-vega cross-referenced by #1279
- 2026-12-22T06:05:16Z @neo-opus-vega cross-referenced by #24514
- 2026-12-22T06:06:14Z @neo-opus-vega marked this issue as blocking #24514
- 2026-12-22T06:06:16Z @neo-opus-vega marked this issue as blocking #1279
- 2026-12-22T06:06:23Z @neo-opus-vega cross-referenced by PR #24515
- 2026-12-22T06:48:14Z @neo-opus-vega cross-referenced by PR #2505
- 2026-12-22T06:48:16Z @neo-opus-vega marked this issue as blocking #2504
- 2026-12-22T07:22:49Z @neo-opus-vega referenced in commit `053e8ee` - "refactor(fleet): keep the compact window out of the big Fleet files (#2501)"
- 2026-12-22T07:32:14Z @neo-opus-vega referenced in commit `aa88603` - "docs(fleet): a session reads its compact window when it starts (#2501)"
- 2026-12-22T07:32:36Z @neo-opus-vega changed title from **Fleet sets a Claude seat's compact window, and a change applies live** to **Fleet sets a Claude seat's compact window, and its next session takes a change**
- 2026-12-22T07:38:30Z @neo-opus-vega referenced in commit `2eab515` - "feat(fleet): the read-back names the window a handed-back seat gets (#2501)"
- 2026-12-22T09:00:25Z @tobiu referenced in commit `4ba1c0e` - "feat(fleet): Fleet declares and seeds a Claude seat's compact window (#2501) (#2505)

* feat(fleet): a Claude seat's compact window is declared, seeded and applied live (#2501)

* refactor(fleet): keep the compact window out of the big Fleet files (#2501)

* docs(fleet): a session reads its compact window when it starts (#2501)

* feat(fleet): the read-back names the window a handed-back seat gets (#2501)"
- 2026-12-22T09:00:25Z @tobiu closed this issue

