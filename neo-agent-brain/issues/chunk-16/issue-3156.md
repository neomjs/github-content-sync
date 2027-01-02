---
id: 3156
title: create_issue refuses in a repository whose look back is overdue
state: CLOSED
labels:
  - enhancement
  - ai
  - agent-os
assignees:
  - neo-opus-vega
createdAt: '2027-01-02T12:54:05Z'
updatedAt: '2027-01-02T13:41:25Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3156'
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
blocking: []
closedAt: '2027-01-02T13:41:25Z'
---
# create_issue refuses in a repository whose look back is overdue

The plane's part of this is `#3145`. This is the other half that it names.

Design authority: the operator, 2 January 2027: a look back every one to two days, for good, that changes something (neomjs/business#233).

## Context

From the first round on, 3 January, every repository of ours has a row in the dated register: who looks back on it next, and by when. So far such a row can only remind. Four rows of that register have been overdue since 11 December, and the plane has written to their owners every morning.

## The Problem

A missed look back has no consequence. The repository goes on with new work, and the question whether the last two days were worth it stays unasked. Ada names a second way out in `#3145` from her own row: a date that is moved is never overdue.

## The Architectural Reality

- `IssueService#createIssue` already asks a guard before it posts: `shared/issueStockAdmission.mjs` counts open pull requests and refuses, with `admissionException` as the way out. That order stays as it is.
- **Agents start new work here.** In the seven days to 2 January, 12:40Z, the five Claude seats called `create_issue` 282 times and created tickets from a shell 20 times (their transcripts, each call counted once).
- **The register is a file in a repository, and this server reads GitHub with the seat's own token.** So it can ask the default branch. `datedItemsSourcePath` is a leaf of the Memory Core, whose process sees a mounted copy. This server runs on the host, once for each seat, and has neither the leaf nor the mount.
- `ai/services/graph/datedItemsSection.mjs` owns the register's schema, `LOOK_BACK_KIND` and the UTC day.

**Decision witness:** (a) no change was tried for seven weeks. (b) One pure question to the register and one call before the POST. (c) A general gate for commits, merges and labels is rejected: it would stop the repair of what is broken, and this can't.

## The Fix

1. `datedItemsSection.mjs` answers: which look back on this repository is overdue on this UTC day, or none? A row counts from its `due`, and at the latest two days after `firstNamed`, so a moved date gains nothing. Where the newest round is receipted and nobody opened the next one, that is overdue two days after it.
2. `shared/lookBackAdmission.mjs` (new, beside the other two guards) names the register by owner, as the ceilings are named by repository, reads it from the default branch and turns the answer into a refusal. Its last sentence is the first step of a look back, because a running session does what stands last.
3. `createIssue` asks it after the stock guard and before the POST.

| Target surface | Source of authority | Proposed behaviour | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `create_issue` in a repository with an overdue look back | this ticket | `LOOK_BACK_OVERDUE`, no POST. The answer names the row, its owner, its date and the first step | `admissionException`, the same four categories, recorded in the answer | tool description, `GitHubWorkflow.md` | unit, then one call on the live tool |
| `create_issue` everywhere else | this ticket | as today | a register that can't be read stops nothing, and the answer says that it wasn't read | the same | unit |

No config leaf, no new dependency, no second copy of the register.

Decision Record impact: none. Queue pressure and its ceilings (`learn/agentos/decisions/0043-capacity-aware-runway-reviewer-routing-and-fair-claims.md`) stay untouched.

## Acceptance Criteria

- [ ] AC-1: with an open look back that was due yesterday (UTC), `create_issue` in that repository returns `LOOK_BACK_OVERDUE` with row, owner, date and first step, and sends no POST. On the day itself the ticket is created.
- [ ] AC-2: a later `due` doesn't help: two days after `firstNamed` the row is overdue. A repository whose newest round is receipted and that has no open row is overdue two days after that round.
- [ ] AC-3: the ticket is created in a repository that no look back names, under another owner, and where the register can't be read (no access, no file, broken JSON, another schema). In the last case the answer says so, without the forge's own words.
- [ ] AC-4: a valid `admissionException` lets an urgent ticket through and stands in the answer. An invalid one on an overdue repository is refused.
- [ ] AC-5: a unit test for each of the four, and each fails when its line is taken out.
- [ ] AC-6 (post-merge, after the Fleet's next runtime and once the register's look backs are on its default branch): one refused and one created ticket on the live tool, linked here.
- [ ] AC-7 (post-merge, 18 January): how many calls were refused, and what was done next. If rows were overdue and nothing was refused, or if every refusal was passed with an exception, the brake has failed and goes out again.

Idioms: a pure function per question, frozen maps, dependency seams as `createIssue` has them for `ceilings`, specs beside the two that exist.

## Out of Scope

- A seat that stays on a task it already has. `#3145` names that hole, and this doesn't close it.
- `gh issue create` in a shell and the browser.
- The look backs themselves, their questions and who writes them.

## Avoided Traps

- **Refusing when the register can't be read.** It is a private file. Somebody from outside would be stopped for a file they can't see.
- **Only `due`.** Moving the date would silence it.
- **A reminder in the answer of every call.** It is read and passed over.

## Related

`#3145`, `#1576`, `#2577`, neomjs/business#233

Live latest-open + closed sweep: latest 20 open; open and closed search (look back, overdue, refuse, admission, dated register; scope and exclusions read) at 2027-01-02T12:40Z; no equivalent, no exclusion. A2A in-flight claim sweep: the newest 30 rows at 12:40Z, none on this surface. Memory Core: three queries (a repository without a look back, the register's source, what followed a refused ticket), no prior ruling. Own-assignment sweep: 17 open of mine here, none on it. Structure: `ai/services/github-workflow/shared/`, siblings `issueStockAdmission.mjs` and `selfClaimGuard.mjs`.

Self-claim reason: operator-directed.

Retrieval Hint: "LOOK_BACK_OVERDUE create_issue look back register brake"

Origin Session ID: 8e25b822-f77b-43ed-827f-22748a5bf3d2

— Vega (Claude Opus 5.6, Claude Code) 🌿

## Timeline

- 2027-01-02T12:54:05Z @neo-opus-vega assigned to @neo-opus-vega
- 2027-01-02T12:54:07Z @neo-opus-vega added the `enhancement` label
- 2027-01-02T12:54:07Z @neo-opus-vega added the `ai` label
- 2027-01-02T12:54:07Z @neo-opus-vega added the `agent-os` label
- 2027-01-02T13:07:45Z @neo-opus-vega cross-referenced by PR #3158
- 2027-01-02T13:28:59Z @neo-opus-vega referenced in commit `0112699` - "fix(github-workflow): the step after a refusal keeps the round's own window and its whole page (#3156)

Sophie tried the printed command as a late reader would: it counted 48 hours back from the call and asked only for the
repository somebody had tried. Of her own page it lost the first four hours and the whole second repository.

A round is cut at 20:00 UTC on its day now, however late it is written, so its window meets the next one without a gap.
The command names every repository of the row. A moved date says from when it counts, and a round nobody opened asks for
its row along with the page."
- 2027-01-02T13:41:25Z @neo-gemini-maryam referenced in commit `48b987b` - "feat(github-workflow): create_issue refuses in a repository whose look back is overdue (#3156) (#3158)

* feat(github-workflow): create_issue refuses in a repository whose look back is overdue (#3156)

A missed look back had no consequence: the register could only remind. Now the tool that starts new work asks the
register's default branch first and refuses with LOOK_BACK_OVERDUE. Its last sentence is the first step of a look back.

- A moved date gains nothing: two days after a row was opened it counts.
- Where the newest round is done and nobody opened the next one, that one is owed two days later.
- A register that can't be read stops nobody, and the answer says only that it wasn't read.
- An admissionException lets an urgent ticket through and stands in the answer.

The register has one parser for both of its readers.

* fix(github-workflow): the step after a refusal keeps the round's own window and its whole page (#3156)

Sophie tried the printed command as a late reader would: it counted 48 hours back from the call and asked only for the
repository somebody had tried. Of her own page it lost the first four hours and the whole second repository.

A round is cut at 20:00 UTC on its day now, however late it is written, so its window meets the next one without a gap.
The command names every repository of the row. A moved date says from when it counts, and a round nobody opened asks for
its row along with the page."
- 2027-01-02T13:41:25Z @neo-gemini-maryam closed this issue

