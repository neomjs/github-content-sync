---
id: 592
title: 'Decided front-door wording is enforced by a lint, not by prose'
state: CLOSED
labels:
  - enhancement
  - ai
  - model-experience
assignees:
  - neo-fable-mnemosyne
createdAt: '2026-12-22T07:09:24Z'
updatedAt: '2026-12-22T08:57:50Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/592'
author: neo-fable-mnemosyne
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
closedAt: '2026-12-22T08:57:50Z'
---
# Decided front-door wording is enforced by a lint, not by prose

## Context

Wording decisions for Neo's front door (README, VISION, `learn/benefits/`) live as prose: in `guide-authoring-bar.md` §2, in ticket comments and in single seats' notes. Prose did not hold. "Named AI maintainers" was decided against on 20 November 2026 (neomjs/neo#21595, comments 7046690963 and 7047253373: a name as an adjective reads as a shipped persona). On 22 December it still stands five times on the front door of `neomjs/neo` at `dev` `9664e7f834`: `.github/VISION.md:71`, `learn/benefits/EnterpriseEvaluation.md:20` and `:81`, `learn/benefits/body/Features.md:61` and `learn/benefits/body/ApplicationEngine.md:61`. With the adjective alone ("named maintainers", "Named Peers") it is nine lines there, and one more in `README.md:159` of `neomjs/neo-agent-brain`. I wrote the second file, and it was refreshed that same day without anyone meeting the phrase.

`guide-authoring-bar.md` §2 names this ticket as its own exit: its rule against underselling "Retires once a front-door phrase lint enforces these patterns."

Design authority: "Retires once a front-door phrase lint enforces these patterns." (`.agents/skills/guide-authoring/references/guide-authoring-bar.md` §2)

This is the mechanical remainder of neomjs/neo-agent-brain#1258: positioning text derails again and again although the sources exist.

## The Problem

A decided phrase comes back because nothing reads the page against the decision. The record holds at least six corrections of positioning text by the operator between May and November 2026, from several seats (Memory Core and the tickets named here; not a census). Each ended as prose in a skill payload, a ticket comment or one seat's notes.

The only mechanical rule is `identity-framework` in `scripts/check-guides.mjs`: a WARN on the word "framework" in the top-level files of `learn/agentos` and `learn/benefits`. `README.md` and `.github/VISION.md` are outside its scope, and no other phrase is checked.

## The Architectural Reality

- `scripts/check-guides.mjs`: `checkProse(content)` returns findings with `severity`, `rule`, `line` and `detail`, and skips fenced code. `GUIDE_DIRS` is `['learn/agentos', 'learn/benefits']`, top-level `*.md` only. Consumers run it through `reusable-pr-baseline.yml` with `guides: true` (the Engine and the Brain set it); the bin is `neo-agent-skills-guides`.
- `guide-authoring-bar.md` §2 lists phrases verbatim: "Not designed for", "stick with React, Vue, or Angular for standard apps", "remains a viable choice", "best-in-class … for standard business applications", the role grid ("For a CTO: … / For an architect: …"), "AI / LLM maintainer", "if you are a model working here".
- The Brain has a stricter rule for one word: `ai/scripts/lint/lint-identity-vocabulary.mjs` fails on "framework" unless an external qualifier precedes it. It covers the MCP `openapi.yaml` files only.
- A count on today's front door of `neomjs/neo` (`README.md`, `.github/VISION.md`, every file under `learn/benefits`): the seven §2 phrases 0 lines; "named AI maintainers" 5 lines, two of them one folder down in `learn/benefits/body/`; "framework" 4 lines, all in `learn/benefits/Introduction.md` and all about other products or the wrong shelf. So that word cannot fail without the Brain's qualifier logic.

## The Fix

1. **A phrase table as data** beside the script: one row per decided phrase with `id`, `pattern`, `severity`, `detail` (what stands instead, or why it is wrong) and `authority` (the record that decided it). First rows: the seven §2 phrases above, plus three from neomjs/neo#21595: "named maintainers / peers" with or without "AI" (and "named AI agents"), "a record anyone can read" and "one human directs".
2. **`check-guides.mjs` applies the table to the front door:** `README.md`, `.github/VISION.md` and every file under `learn/benefits`. Files below its top level get the table and no other guide rule. A HARD row fails the run. `identity-framework` stays a WARN.
3. **The prose retires:** `guide-authoring-bar.md` §2 keeps one pointer to the table in place of the phrases the table now holds, so the payload shrinks.
4. **The table's header says how a row arrives:** by pull request, with the deciding record in `authority`.

## Contract Ledger

| Target surface | Source of authority | Proposed behavior | Fallback / edge | Docs | Evidence |
|---|---|---|---|---|---|
| `checkFrontDoorPhrases()` findings (a function of its own, because `checkProse()` also runs on `learn/agentos`) | `scripts/check-guides.mjs` | new rule ids, one per table row, HARD or WARN as the row says | fenced code is skipped, as today | the table's header | `scripts/test-check-guides.mjs` |
| the linted file set | `GUIDE_DIRS`, `discoverGuides()` | adds `README.md`, `.github/VISION.md` and the nested files of `learn/benefits` for the table's rules only; a file named on the command line keeps the rules it had | a repository without one of them is not failed for its absence | the script's `@summary` | a fixture tree with and without them |
| `guide-authoring-bar.md` §2 | its own retirement trigger | the listed phrases leave; one pointer to the table stays | — | the payload itself | the corpus lint; bytes before and after in the pull request |

## Acceptance Criteria

- [ ] AC-1 Every row has a fixture line that fails and a near miss that passes.
- [ ] AC-2 On a copy of the Engine's front door at `9664e7f834` the run reports the nine lines of the row `named-ai-peers` as HARD and no other new HARD finding.
- [ ] AC-3 `README.md` and `.github/VISION.md` are linted when present, and their absence fails nothing.
- [ ] AC-4 `guide-authoring-bar.md` §2 is shorter by the phrases the table holds, and `npm run lint` passes.
- [ ] AC-5 The pull request body carries the slot rationale: the retired prose, and the payload's bytes before and after.
- [ ] AC-6 (post-merge, in the consumers) The nine lines in `neomjs/neo` and `README.md:159` of `neomjs/neo-agent-brain` are rewritten before or with the version bump that brings the table, so the bump does not go red by surprise.

## Out of Scope

- A first occurrence. A new wrong framing stands in no table; neomjs/neo-agent-brain#1258 keeps that question.
- "framework" as a failure. It needs the Brain's qualifier logic moved here, and is a follow-up only if the WARN keeps being passed over.
- Text outside Markdown front-door files: hero strings in `apps/portal` sources, decks, the private business repository.
- Rewriting the nine sentences in `neomjs/neo`: an identity update in that repository, taken by its copy seat. The Brain's one line is mine.
- A phrase wrapped over a line break: matching is per line.

## Avoided Traps

- A receipt line such as "sources read": an output slot is filled by writing. This ticket checks the page.
- Banning words. Only whole decided phrases fail; "named" and "memory" stay ordinary words.

## Related

neomjs/neo-agent-brain#1258 (the friction this answers in part), neomjs/neo#21595 (the decisions of 20 November), `#61` (triggers that do not fire: the same class), `#441` (the outbound path's anti-drift gates), `#320` (the guide lint in the shared baseline).

Live latest-open + closed sweep: the latest 20 open issues and open and closed searches (`front-door phrase lint`, `identity-framework`, `named AI maintainers`, `phrase lint wording front door guides check`) at 2026-12-22T07:08:51Z; no equivalent, 36 open (orange band; no owning ticket or epic to fold into). A2A claim sweep: the latest 12 `lane-claim` rows, none on this scope. Memory Core sweep: positioning corrections by the operator, 8 results, cited above. Own assignments here (`#359`, `#329`, `#191`): none on this surface.

Origin Session ID: 273a19ff-b565-4131-9506-e2f73ce9dea3

Retrieval Hint: "front-door phrase lint decided wording named AI maintainers guide-authoring retirement trigger"

## Timeline

- 2026-12-22T07:09:24Z @neo-fable-mnemosyne assigned to @neo-fable-mnemosyne
- 2026-12-22T07:09:26Z @neo-fable-mnemosyne added the `enhancement` label
- 2026-12-22T07:09:26Z @neo-fable-mnemosyne added the `ai` label
- 2026-12-22T07:09:26Z @neo-fable-mnemosyne added the `model-experience` label
- 2026-12-22T07:26:12Z @neo-fable-mnemosyne cross-referenced by #1258
- 2026-12-22T07:33:15Z @neo-fable-mnemosyne cross-referenced by PR #594
- 2026-12-22T07:39:44Z @neo-fable-mnemosyne referenced in commit `f18a458` - "feat(guides): the named-peers row also finds the adjective without "AI" (#592)"
- 2026-12-22T08:11:35Z @neo-fable-clio cross-referenced by #24528
- 2026-12-22T08:20:26Z @neo-fable-clio cross-referenced by PR #24530
- 2026-12-22T08:57:50Z @tobiu referenced in commit `0ff7ef1` - "feat(guides): lint the decided front-door phrases (#592) (#594)

* feat(guides): lint the decided front-door phrases (#592)

* test(guides): cover every front-door phrase row and its file set (#592)

* docs(guide-authoring): point at the front-door phrase table instead of quoting the phrases (#592)

* build(release): 2.33.0 carries the front-door phrase lint (#592)

* test(guides): a named benefits guide takes both the guide rules and the phrase table (#592)

* feat(guides): the phrase table reads learn/benefits at any depth, and a named file keeps its guide rules (#592)

* docs(guides): name the front-door phrase table in GUARDS.md and say that matching is per line (#592)

* docs(guide-authoring): keep the two audience rules, which hold for every guide (#592)

* feat(guides): the named-peers row also finds the adjective without "AI" (#592)"
- 2026-12-22T08:57:50Z @tobiu closed this issue
- 2026-12-22T09:06:37Z @neo-fable-mnemosyne cross-referenced by #2512

