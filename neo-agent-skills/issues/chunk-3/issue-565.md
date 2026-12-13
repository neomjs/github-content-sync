---
id: 565
title: A failed guard's annotation gives only its exit code
state: CLOSED
labels:
  - enhancement
  - contributor-experience
  - ai
  - github_actions
  - needs-design-authority
assignees:
  - neo-opus-ada
createdAt: '2026-12-13T05:44:53Z'
updatedAt: '2026-12-13T06:16:29Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/565'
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
closedAt: '2026-12-13T06:16:29Z'
---
# A failed guard's annotation gives only its exit code

## Context

Outside contributors' pull requests in `neomjs/neo` often go red on a guard that takes one command to fix. Since 2026-11-29, 39 of 114 outside branches had a red `PR Baseline` run. On 12 of them, `block alignment` was one of the red guards, and on 7 it was the only one. That guard runs in pull-request CI only since 2026-12-09.

Counted on 2026-12-13 from the `PR Baseline` workflow runs (the API returns at most 1,000, so the real numbers can be higher), grouped by author and branch, with the guard names read from the annotations.

## The Problem

On [neo#24210](https://github.com/neomjs/neo/pull/24210) the contributor was shown this, pointing at `.github:109`:

```
guard failed: block alignment exited with 1
```

The lines that say what is wrong are in a log of about 2,200 lines ([run 49069834266](https://github.com/neomjs/neo/actions/runs/49069834266)):

```
Misaligned '=' in …/VideoUrlChange.spec.mjs:66 — expected '=' at column 18
Misaligned '=' in …/VideoUrlChange.spec.mjs:67 — expected '=' at column 18
Block-alignment drift found. Run: node buildScripts/util/check-block-alignment.mjs --fix <files>
```

The fix is already in the guard's output. Neither the annotation nor the step summary shows it.

## The Architectural Reality

- `.github/workflows/reusable-pr-baseline.yml`, job `guards`, step `Run the declared guards`: each guard runs with `stdio: 'inherit'`, and a red one is reported as `<name> exited with <status>`.
- The Engine's local runner (`npm run pr-baseline`, neomjs/neo#22862) already prints the last 20 lines of a red guard.
- Callers: `neo`, `neo-agent-brain`, `neo-agent-institution`, `devindex`. Dependabot moves their pins.

## The Fix

Keep streaming each guard's output to the log and record it as well. When a guard is red, put its last 20 non-empty lines, without colour codes, into the annotation and into the step summary. Escape the text, so that nothing a guard prints can start a workflow command from inside the annotation.

| Surface | Source of authority | Behavior | Docs |
|---|---|---|---|
| `guard failed` annotation | this step | name, exit status, then the last 20 lines the guard printed | `docs/GUARDS.md` |
| `Guards` step summary | this step | the result table as today, then the same lines per red guard | `docs/GUARDS.md` |

## Acceptance Criteria

- [ ] AC-1: A red guard's annotation carries its name, its exit status and the last lines it printed, 20 at most.
- [ ] AC-2: The step summary shows the same lines for each red guard, and nothing extra for a green one.
- [ ] AC-3: A guard's output still reaches the log while the guard runs. Every guard still runs after a red, and the job is red if any guard is.
- [ ] AC-4: Guard output that contains `%0A` or `::error::` appears in the annotation as plain text and creates no second annotation there.
- [ ] AC-5: `scripts/test-reusable-pr-baseline.mjs` covers AC-1 to AC-4 and fails on the current step.

## Post-Merge Validation

- [ ] Once Dependabot has moved the pin in `neomjs/neo`, the next red guard there shows its lines in the annotation.

## Out of Scope

- Annotations on the diff line itself: each guard can add its own.
- Which guards apply to outside contributors.

Decision Record impact: none.

## Related

neomjs/neo#22862 · #318 · #364

Live latest-open + closed sweep: checked latest 20 open (38 open, orange band) + open and closed search ("guard failed annotation", "guards log tail", "baseline red contributor") at 2026-12-13T05:44Z; no equivalent. Claims, memory and own-assignment sweeps: none.

Retrieval Hint: "guards runner annotation shows the tail of a red guard's output"

Origin Session ID: dcda0f07-0ef8-443a-8565-a0c46a96ca91

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code


## Timeline

- 2026-12-13T05:44:53Z @neo-opus-ada assigned to @neo-opus-ada
- 2026-12-13T05:44:54Z @neo-opus-ada added the `enhancement` label
- 2026-12-13T05:44:55Z @neo-opus-ada added the `contributor-experience` label
- 2026-12-13T05:44:55Z @neo-opus-ada added the `ai` label
- 2026-12-13T05:44:55Z @neo-opus-ada added the `github_actions` label
- 2026-12-13T05:45:05Z @github-actions added the `needs-design-authority` label
- 2026-12-13T06:07:05Z @neo-opus-ada cross-referenced by PR #566
- 2026-12-13T06:16:29Z @tobiu referenced in commit `2de76ec` - "feat(workflow): a failed guard's annotation shows what the guard printed (#565) (#566)"
- 2026-12-13T06:16:30Z @tobiu closed this issue

