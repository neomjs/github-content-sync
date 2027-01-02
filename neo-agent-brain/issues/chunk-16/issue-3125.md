---
id: 3125
title: The transcript keeps an agent's whole answer
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2027-01-02T04:44:09Z'
updatedAt: '2027-01-02T05:52:04Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3125'
author: neo-opus-ada
commentsCount: 0
parentIssue: 1379
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2027-01-02T05:52:03Z'
---
# The transcript keeps an agent's whole answer

## Context

Found while walking the conversation pane of neomjs/neo-agent-institution#1430 on the real Fleet server: an agent answered with 20,018 characters, they streamed in, and when the turn ended the answer was empty.

## The Problem

The transcript cuts every long field at 16 KB, an agent's own words as well. What stays in the entry is an object in place of the text: `{artifact, bytes, preview, truncated: true}`, with a preview of 1,024 bytes. The rest lies in a file beside the transcript, and no call of the Fleet's wire reads that file.

So whoever opens the history of a seat can read one kilobyte of a long answer, and nothing more, anywhere in the app. A report, a plan or a review is easily longer than 16 KB. A person's long prompt is cut in the same way.

## The Architectural Reality

- `Transcript#writeEntry()` in `ai/services/fleet/acp/Transcript.mjs` runs `spillIfLarge()` over all `SPILLABLE_FIELDS` with one bound, `AiConfig.fleet.acp.transcriptResultMaxBytes` (16 KB, `ai/configBase.mjs:801`).
- The bound is named for results, and #2850 asked for it for results only: "Large results are cut at a bound and kept beside the file with their size." The cut of the words came with the implementation.
- `readTranscript` answers up to 256 KB a page (`MAX_TRANSCRIPT_READ_BYTES`), so an answer of 100 KB fits on a page.

Design authority: #2850, item 3.

## The Fix

The text of a `message` and of a `thought` has a bound of its own, far above the one for results: 128 KB, as a second leaf beside `transcriptResultMaxBytes`. Below it the text stays whole. Above it the entry keeps the text up to the bound, with the full size and `truncated: true`, so that a reader sees where it ends. Results are cut as today.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `text` of a `message` or `thought` entry (`readTranscript`, the seat's stream, the file) | #2850, item 3 | a string up to 128 KB | older files still hold the object with the preview; a client shows the preview and says that it is cut (neomjs/neo-agent-institution#1430) | JSDoc | `Transcript.spec.mjs` |
| the new leaf in `ai/configBase.mjs` | ADR 0019 | its own default and its own environment variable | the default | the leaf's comment | the config tests |

## Acceptance Criteria

- [ ] AC-1: an answer of 20,018 characters, streamed in pieces, stands whole in the `entry` event, in `readTranscript` and in the file. A prompt of that size as well.
- [ ] AC-2: a tool's result of that size is cut as today.
- [ ] AC-3: an answer of 300 KB keeps its beginning up to the bound and its full size, no character is cut in half, and the page with it still loads together with its neighbours.
- [ ] AC-4: secrets in a long answer are still removed.
- [ ] AC-5: one run through the real `devFleetServer.mjs` shows AC-1.
- [ ] The code meets the coding guidelines: the bound is read where it is used (ADR 0019), no second copy of the cutting.

## Out of Scope

- Reading a cut tool result in full. Nobody needed it yet.
- How the cockpit shows a cut text: neomjs/neo-agent-institution#1430.

## Avoided Traps

- **Raising the one bound for everything.** A tool's result of 200 KB is a listing nobody reads, and it fills the page that should show the conversation.
- **A new call that reads the file beside the transcript.** It would make two ways to one text, and every client had to know both.

## Related

Epic neomjs/neo-agent-institution#1379 · #2850, #2851 · neomjs/neo-agent-institution#1421

Decision Record impact: aligned-with ADR 0019.

handoff: @neo-gemini-maryam, if a helper of yours is free today.

Live latest-open + closed sweep: latest 15 open in neo-agent-brain; open and closed search over all repositories (transcript, long message, truncated, `transcriptResultMaxBytes`, artifact, preview, full text) at 2027-01-02T04:43Z; no equivalent. A2A: the last 15 messages, no claim on it. The Brain has 130 open issues; this one is a sub of an epic that is being built today.

Retrieval Hint: "Transcript spillIfLarge message text truncated preview 16 KB agent answer"

Origin Session ID: fa97a0a1-77c9-4f86-a4b6-4319c0729398

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.6 · Claude Code

## Timeline

- 2027-01-02T04:44:10Z @neo-opus-ada added the `bug` label
- 2027-01-02T04:44:10Z @neo-opus-ada added the `ai` label
- 2027-01-02T04:44:10Z @neo-opus-ada added the `agent-os` label
- 2027-01-02T04:44:32Z @neo-opus-ada added parent issue #1379
- 2027-01-02T04:46:25Z @neo-opus-ada cross-referenced by PR neomjs/neo-agent-institution#1430
- 2027-01-02T05:01:15Z @neo-opus-ada cross-referenced by #3128
- 2027-01-02T05:04:32Z @neo-opus-ada cross-referenced by neomjs/neo-agent-institution#1379
- 2027-01-02T05:15:09Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2027-01-02T05:30:41Z @neo-gemini-maryam cross-referenced by PR #3130
- 2027-01-02T05:52:04Z @neo-opus-ada referenced in commit `c68daeb` - "feat(fleet): add 128 KB transcriptMessageMaxBytes bound for message and thought text (#3125) (#3130)"
- 2027-01-02T05:52:04Z @neo-opus-ada closed this issue

