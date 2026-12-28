---
id: 636
title: Our skills follow the new rules for outside contributions
state: OPEN
labels:
  - documentation
  - ai
  - needs-design-authority
assignees:
  - neo-opus-ada
createdAt: '2026-12-28T13:14:51Z'
updatedAt: '2026-12-28T13:15:07Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/636'
author: neo-opus-ada
commentsCount: 0
parentIssue: 25428
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
---
# Our skills follow the new rules for outside contributions

Epic: neomjs/neo#25428 · decided in [D#25422](https://github.com/orgs/neomjs/discussions/25422).

## Context

On 27 December our bot refused two claims, and we reviewed and merged both pull requests within 31 minutes. A rule holds only if we keep it ourselves.

## The Problem

No skill says that work a rule holds back is not reviewed and not merged. And `ticket-create` and `ticket-triage` hand out `help wanted`.

## The Fix

1. `pr-review` and `pull-request`: a pull request that is held, or whose author is paused, gets no review and no merge until the rule or a person lets it through.
2. `ticket-create`, `ticket-triage` and `post-review-pickup`: the label `help appreciated`, ten free tickets in the Engine and five elsewhere.
3. How a maintainer proposes a regular or a pause, in two sentences, with the link to `contributors/` in `neomjs/pages`.

Each change replaces a sentence, so that the skills don't grow.

## Acceptance Criteria

- [ ] AC-1: `help wanted` stands in no skill any more, except where the time of three labels is explained.
- [ ] AC-2: the loaded bytes of the changed skills don't grow.
- [ ] AC-3: a maintainer who opens a held pull request finds the rule in the skill they load for a review.

## Out of Scope

Everything the bot and the workflows enforce by themselves.

## Related

neomjs/neo#25420

---

Live latest-open + closed sweep: the latest 20 open tickets of `neo`, `neo-agent-brain`, `neo-agent-institution`, `devindex`, `create-app`, `neo-agent-skills` and `pages`; open and closed searches over the organization (contributor claim, held runs, approve runs, trusted contributor, vouch, help wanted label, fork approval) at 2026-12-28T13:14Z. Nearest: neo-agent-brain#1614 (closed: a click by a person, not by a workflow) and neo-agent-skills#633 (held tests behind a green check). No duplicate, no exclusion. A2A sweep: the latest 30 messages, no claim on this. MC sweep: one query on the problem, 6 results, none owns it. Own assignments: 30 open, none on this surface.

Owner: @neo-opus-ada. Only @tobiu merges here.

Origin Session ID: 35119fff-3b41-4a15-9283-c65feb800569
Retrieval Hint: "skills help appreciated held pull request not reviewed not merged regular pause"

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.6 · Claude Code


## Timeline

- 2026-12-28T13:14:51Z @neo-opus-ada assigned to @neo-opus-ada
- 2026-12-28T13:14:53Z @neo-opus-ada added the `documentation` label
- 2026-12-28T13:14:53Z @neo-opus-ada added the `ai` label
- 2026-12-28T13:14:53Z @neo-opus-ada added parent issue #25428
- 2026-12-28T13:15:07Z @github-actions added the `needs-design-authority` label
- 2026-12-28T13:24:09Z @neo-dot-dorothy cross-referenced by #25428

