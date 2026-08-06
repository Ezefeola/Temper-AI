---
name: elicitation-log
description: >
  Durable format for the functional elicitation conversation. Load when temper-analyst
  writes gaps (Phase 1) or ambiguities (Phase 3), when it resumes a phase that already
  has open questions, or when the orchestrator reads pending questions and transcribes
  user answers. Defines the two log files, their format, and the batch cycle.
---

# Elicitation Log

## Scope

The elicitation conversation — what was asked, what the user answered, what was decided and what was
discarded — is functional knowledge. It does not live in orchestrator state and it does not live only
in a session's context. It lives in a file.

This skill defines that file for both loops that ask the user functional questions:

| Loop | File | Item IDs |
|---|---|---|
| Phase 1 — PRD elicitation | `Docs/Functional-Analysis/elicitation.md` (one per project) | `GAP-XXX` |
| Phase 3 — spec ambiguities | `AMBIGUITIES.md` next to the story's `STORY.md` (one per story) | `AMB-XXX` |

Two agents use this skill and they do different things with it:

- **`temper-analyst` writes the questions and the analysis.** It owns every field except `Answer:`.
- **The orchestrator reads the open questions and transcribes the user's answers verbatim.** It owns
  `Answer:` and the status flip to `answered`, and nothing else.

The log **survives** the artifact it produced. A PRD that exists does not close its elicitation log;
the next round appends to it.

---

## Why the answer is written by the orchestrator

The user answers in the orchestrator's turn. If the answer travels back through a delegation prompt
before it reaches a file, it lives only in context until the analyst's next turn — and that is the
exact loss this log exists to prevent.

Transcribing is not specialist work: it is copying the user's words into the field that holds them.
The orchestrator does not interpret, resolve, or classify — the analyst does all of that on its next
turn, reading the file.

---

## File format

Both files use the same structure. Only the item prefix and the heading differ.

```markdown
# Elicitation log — <project or story name>

> Durable record of the functional elicitation. Questions and analysis are written by
> `temper-analyst`. Answers are transcribed verbatim as the user gave them.

## Round 1 — 2026-08-01

### Category A: Purpose and actors

#### GAP-001 [BLOCKING] · resolved

**Question:** What specific problem does this system solve, and who is affected by it?
**Why it matters:** Without a clear problem statement, scope cannot be validated or bounded.
**Answer:** Warehouse staff lose track of stock between shifts. Affects the shift supervisor
and the two operators per shift.

#### GAP-002 [BLOCKING] · open

**Question:** Who are all the people or systems that will interact with this application?
**Why it matters:** Capabilities cannot be defined without knowing their actors.
**Answer:** —
```

Rules for the format:

- **One `####` block per item**, keyed by its ID. The ID is unique within the file.
- Categories are `###` headings. Phase 1 uses the same categories A–E as the gap report.
  Phase 3 has no categories — items go directly under the round.
- Rounds are `##` headings with the date. A follow-up round appends; it never rewrites a past round.
- `**Answer:**` is a single field holding the user's words. `—` means unanswered.
- A multi-part question keeps the user's answer as one block. Do not split it to match sub-questions.

### Item status

| Status | Meaning | Who sets it |
|---|---|---|
| `open` | Written by the analyst. The user has not answered. | analyst |
| `answered` | The user's answer is transcribed. The analyst has not processed it yet. | orchestrator |
| `resolved` | The analyst processed the answer and closed the item. | analyst |
| `follow-up` | The answer was partial. A new item in a later round continues it. | analyst |

A `follow-up` item names its successor: `#### GAP-004 [BLOCKING] · follow-up → GAP-011`.

**`answered` versus `resolved` is what makes the log resumable.** On a fresh session the analyst
reads the file and knows exactly what to process: every `answered` item, and nothing else.

---

## The batch cycle

```text
analyst writes all open items to the log and reports which file it wrote
   ↓
orchestrator reads the file  →  asks the next batch of open items
   ↓
user answers the batch  →  orchestrator transcribes all of them into the file
   ↓
open items left?  →  yes: next batch
   ↓ no
orchestrator tells the analyst the log is fully answered
   ↓
analyst reads the answers, resolves items, and either continues or opens a new round
```

### Batch rules

- **Up to 10 items per batch.** Not one at a time, not the whole report at once. This is the only
  place that number lives — every other skill points here for it.
- **The batch is the unit of writing, not the tool call.** If the CLI's question tool accepts fewer
  questions per call than a full batch, make as many calls as the batch needs and write after the
  batch is complete. The batch size must not depend on which CLI is running.
- **Write the whole batch before asking the next one.** Nothing carries across batches in context.
- If the user answers only part of a batch, transcribe what they answered and re-ask the rest in the
  next batch. Do not leave a partial batch unwritten.
- The orchestrator sends **one** message to the analyst when zero `open` items remain — never per
  batch, never per item.

### What the orchestrator persists

Only the pointer needed to resume: the phase, the active cycle, and the path of the log file.
**Never the questions, never the answers.** They are in the file, which is the durable copy.

---

## Absolute rules

- **NEVER put a user's answer in orchestrator state.** The file is the only home.
- **NEVER let the orchestrator write, edit, reword, or delete a question, a `Why it matters:`, a
  status other than `answered`, or any analysis in the log.**
- **NEVER let the orchestrator summarize, normalize, shorten, or relabel an answer.** It is
  transcribed as the user wrote it.
- **NEVER delete or overwrite a past round.** The log is append-only across rounds.
- **NEVER delete the log when the PRD or the story is generated.** It survives.
- **NEVER ask a question that is not in the file.** If the orchestrator believes a question is
  missing, it goes back to the analyst — it does not invent one.
- **ALWAYS write the analyst's questions to the file before surfacing any of them to the user.**
- **ALWAYS re-read the log at the start of an analyst turn in a phase that already has one.**

---

## Resuming

The log makes the loop recoverable without orchestrator state:

| What the file shows | What it means |
|---|---|
| Items `open`, none `answered` | The batch cycle has not started, or the last batch was fully processed. Ask the next batch. |
| Some `answered`, some `open` | A batch cycle is in progress. Continue with the remaining `open` items. |
| All `answered`, none `open` | The round is complete. Hand off to the analyst. |
| All `resolved` | The round is closed. The analyst decides whether a new round is needed. |

If orchestrator state and the log disagree, **the log wins** — it is written at the moment the user
answers, and state is written after.

---

## Phase 3 placement

The Phase 3 log belongs to the story that cannot be written because of it. `temper-analyst` writes
one story at a time, so the file is always the current story's.

If the story's folder does not exist yet when the ambiguity is detected, create the folder and write
`AMBIGUITIES.md` in it. The story slug is already decided at that point — the folder is its home
whether or not `STORY.md` exists yet.
