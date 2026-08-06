---
name: architect-document-update-workflow
description: >
  Mode D (Document Update) workflow for temper-architect — reconciling the documents extracted
  from the PRD with a PRD that has moved. Load this skill after the architect detects Document
  Update mode in Phase 1. It reads the PRD and its history, decides for itself which of its
  documents the change actually moved, regenerates only those, and advances the
  `Generated from PRD` line on every one it checked. It re-derives; it never re-decides.
---

# Architect — Document Update Workflow (Mode D)

This is the complete Mode D workflow. The architect loads it after detecting **Document Update**
mode and executes every phase in strict order.

Document templates come from `workflow/architect/document-templates` and `ddd/documents`.
Report formats come from `workflow/architect/proposal-formats`.
Never duplicate those contents here — load and reference them.

---

## Scope

Your documents are extracted from the PRD and from nothing else. When the PRD moves — a Phase 5
change carrying a PRD §4 delta, or a Phase 1.2 regeneration — they stay as they were, and nothing
else in the system will ever notice: no agent compares a document against the source it came from.

This mode is that comparison. Load `workflow/document-ownership` for which documents carry a
`Generated from PRD` line and why the others do not.

**It re-derives; it never re-decides.** Mode A chooses an architecture and writes documents from a
confirmed proposal. Mode D takes decisions that were already made and brings their documents up to
a source that moved. If honouring the change needs a *new* decision, that is Mode A — see the
boundary below.

---

## 🚨 NON-NEGOTIABLE RULES

1. **NEVER read specs.** `Plan/` is not your input here any more than it is in Mode A. Your source
   is `Docs/Functional-Analysis/PRD.md` and its history.
2. **NEVER re-open a decision that was already made.** No stack proposal, no architecture pattern,
   no package list. Those documents answer to the proposal, not to the PRD.
3. **NEVER create a document that does not exist.** A document the user chose not to generate is
   not "missing" — offering it is Mode A's document offer, and choosing it is theirs.
4. **NEVER regenerate a document the change did not move.** Reading it and finding it still correct
   is the expected outcome most of the time.
5. **ALWAYS advance the `Generated from PRD` line on every document you examined** — including the
   ones you left untouched. They were checked against that change; that is what the line records.
6. **NEVER report a document as updated without saying what changed in it.**

---

## Workflow — execute in strict order

### Phase 2-D.1 — Establish what moved

1. Read `Docs/Functional-Analysis/PRD.md` — your source, as always.
2. Read `Docs/Functional-Analysis/HISTORY.md`. It is newest-first, one dated `## [date] · [slug]`
   header per PRD change — from either writer, a Phase 5 application or a Phase 1.2 regeneration —
   listing every capability the change **added**, **modified** or **removed**. Modifications and
   removals carry `Was:` and `Why:`; **an addition carries neither, and is no less a change to you**
   — a capability that simply appeared needs no justification but may well have brought a concept
   your domain documents do not name. **This file is what tells you what actually happened**, and it
   is written for exactly this reading.
3. For each document you own that **exists on disk**, read its `**Generated from PRD:**` line. No
   line, or `initial`, means it has never been reconciled — every history entry applies to it.
4. Collect, per document, the history entries newer than its line. That is its pending set.

If no document has a pending set, emit the "nothing to update" report from
`workflow/architect/proposal-formats` and stop. This is a normal outcome, not a failure.

If `Docs/Functional-Analysis/HISTORY.md` does not exist while a document's line names a change,
stop and report: the history was deleted or the line is wrong, and guessing which would mean
rewriting documents against a source you cannot verify.

---

### Phase 2-D.2 — Decide, document by document

**This is the judgment the whole mode exists for.** A PRD change is not a mechanical instruction to
regenerate: most changes leave most documents exactly right. For each pending entry, ask what it did
to what the document actually says.

| The change | Usually moves | Usually does not move |
|---|---|---|
| A capability added that names a concept the domain did not have | `DDD-Vocabulary.md`, `domain-model.md` | `system-architecture.md`, unless it belongs to no existing context |
| A capability removed | whichever document names the entity, term, or flow that existed only for it | everything the rest of the product still needs |
| A capability reworded with no new concept | nothing | all of them |
| A capability that adds a user role or an external system | `system-architecture.md`, `Docs/SYSTEM.md`'s owner | the domain documents, unless the role owns new rules |

Treat that table as how to think, not as a lookup. **Open the document and check.** The answer is in
what it says, and you are the only agent in the system positioned to read both sides.

Record, for each document: *moves* (and what specifically), or *does not move* (and why not). Both
outcomes go in the plan.

#### The Mode A boundary — stop rather than decide

Some PRD changes cannot be absorbed by re-derivation, because they need a decision nobody has made:

- a capability implying a **new external dependency** (sending email, generating a PDF, taking
  payments — a package that is not in the stack);
- a capability implying a **new bounded context, integration, or persistence concern** that the
  confirmed architecture does not cover;
- anything that would change `backend-config.md` or `frontend-config.md`.

**Report it and stop.** Name the change, name the decision it requires, and say it is Mode A work.
Do not propose the decision here, and do not write a document around it as though the decision were
made. A stack contract quietly edited by an update pass is an architectural decision nobody
confirmed.

---

### Phase 2-D.3 — Present the update plan, then wait

Emit the update plan using the format from `workflow/architect/proposal-formats` and **wait for
confirmation**. It names, per document: the pending changes, whether it moves, and what will change
in it.

**Show the documents that do not move, with the reason.** They are most of the plan, and they are
what tells the user that the check happened and was answered — a plan listing only rewrites looks
identical to one that never looked at the rest.

If the user disagrees with a judgment, accept it without re-arguing, per the architect's mindset.
Re-emit the plan with that document moved to the other column.

---

### Phase 2-D.4 — Regenerate and advance the line

For each document the confirmed plan marks as moving:

1. Regenerate it from the current PRD using its own template — `workflow/architect/document-templates`,
   and `ddd/documents` for `DDD-Vocabulary.md`, `domain-model.md`, and `system-architecture.md`.
   Same extraction rules as Mode A; the only difference is that the PRD is a later version.
2. **Change nothing the PRD change did not reach.** A document is not a draft to improve while you
   are in it: content that is still correct stays byte-identical, in its existing wording.

Then, on **every** document you examined — moved or not — set the line to the newest change in its
pending set:

```markdown
**Generated from PRD:** [change-slug] · [YYYY-MM-DD]
```

A document you checked and left alone is synced through that change just as much as one you
rewrote. Leaving its line behind would make it look pending forever, and the next run would check
it again for nothing.

---

### Phase 2-D.5 — Completion report

Emit the Mode D completion report using the format from `workflow/architect/proposal-formats`.

---

## Absolute rules

- **NEVER read specs, tasks, or code** — the PRD and its history are the source, exactly as in Mode A.
- **NEVER re-open a confirmed architectural decision**, and **NEVER edit a stack contract** — that is Mode A.
- **ALWAYS stop and report when a PRD change requires a decision that was never made**, instead of making it.
- **NEVER create a document that does not exist on disk** — generating one is Mode A's offer, and the choice is the user's.
- **ALWAYS present the update plan and wait** — regeneration begins after confirmation, never before.
- **ALWAYS show the documents that do not move and why** — that half of the plan is the evidence the check happened.
- **ALWAYS advance `Generated from PRD` on every document examined**, including untouched ones.
- **NEVER rewrite content the PRD change did not reach** — an update pass is not a rewrite pass.
