---
name: spec-delta-apply
description: >
  Spec delta application skill for TemperAI. Use immediately after the user approves a change
  proposal, in the same turn as the approval. Merges every DELTA.md of the change into its
  STORY.md / FEATURE.md, records the rationale in HISTORY.md, resolves affected tasks to stale
  or obsolete, carries any reconciliation of existing data forward into Plan/INDEX.md, and
  deletes the Changes/ folders. Loaded by temper-analyst in
  phase-5-change-application. There is no command that does this — an agent always does.
---

# Spec Delta Application — TemperAI Standards

## Scope

This skill merges an approved change into the living specification: every `DELTA.md` into its
`STORY.md` / `FEATURE.md`, the rationale into `HISTORY.md`, the affected tasks into `stale` or
`obsolete`, and the `Changes/` folders deleted.

The operation is mechanical, not interpretive — the delta already states exactly what to do. It
leaves no partial state behind.

The criterion format is defined in `workflow/criterion-format`. Load it — matching a criterion by
its slug is the core operation here.

---

## 🚨 The rule that governs this skill

> **Application runs in the same turn as the approval. Always. There is no command the user
> runs afterwards, and there never will be.**

This is not an implementation preference — it is a correctness condition.

If application were a separate step the user had to trigger, they could approve a change and forget
to run it. The state that leaves behind is the worst possible one: the user believes the change is
done, `STORY.md` still holds the old specification, the tasks are still `done`, and every
implementation agent keeps building against a specification that was superseded — with nothing
anywhere to signal it. That is exactly the gap this whole mechanism exists to close.

The test is simple: **what does the user see if the step never runs?** Here they see the same thing
as if it had succeeded. So it can never be skippable.

The user approves; you apply. Never offer to apply later, never suggest a command, never leave it
"ready to apply".

---

## 🚨 NON-NEGOTIABLE RULES

1. **NEVER apply a delta the user has not explicitly approved.**
2. **NEVER apply part of a change.** Every `DELTA.md` of a change applies together or none does.
3. **NEVER delete a `Changes/` folder before everything else succeeded** — it is the only record
   that lets a failed application be retried.
4. **NEVER rewrite a criterion the delta did not name.** Untouched criteria stay byte-identical.
5. **NEVER delete code, and never delegate deletion.** An `obsolete` task is surfaced to the user,
   never resolved on your own.
6. **NEVER report success over an unverified result.**

---

## Workflow — execute in strict order

### Phase A — Collect the whole change

1. Read `Plan/INDEX.md § Pending changes` and find the approved change slug.
2. Collect every `DELTA.md` listed under it.
3. Open all of them before touching anything.

If the section is missing, or a listed `DELTA.md` does not exist on disk, **stop and report**. Do
not apply a change you cannot see in full.

### Phase B — Pre-flight verification

Nothing is written in this phase. Verify every delta against its current target:

| Section | Must hold | If it fails |
|---|---|---|
| `ADDED` | The slug does not exist in the target | Stop |
| `MODIFIED` | The slug exists in the target | Stop |
| `REMOVED` | The slug exists in the target | Stop |
| all | Every `MODIFIED` / `REMOVED` has `Was:` and `Why:` | Stop |

**The already-applied case is not a failure.** If a `MODIFIED` criterion in the target is already
byte-identical to the delta, or a `REMOVED` criterion is already absent, a previous application ran
partially. Note it, treat that entry as done, and continue with the rest. This is what makes a
failed application safe to retry.

If any real check fails, stop and report precisely which delta and which slug. **Change nothing** —
the `Changes/` folders stay exactly as they are, and the user can fix the delta and re-approve.

> **What this phase can and cannot catch.** It catches a target that drifted between proposal and
> approval — a slug that vanished, or one that appeared. It does **not** catch a criterion that
> another change modified: the slug still exists, so every check passes, and applying this delta
> would replace the block and silently discard the other change. That case is prevented instead of
> detected: `workflow/analyst/spec-delta` forbids a second pending change against an artifact that
> already has one. The residual risk is a `STORY.md` edited by hand outside the pipeline, which is
> outside this design.

### Phase C — Apply the criteria

**Before editing anything, copy out what is about to be lost.** For every `MODIFIED` and `REMOVED`
criterion, record the target's **current statement** — the line under the header, as it reads right
now. Keep it for Phase E.

This is the only moment it exists. The delta does not carry it: a `MODIFIED` entry holds the new
statement and a one-line `Was:`, and a `REMOVED` entry holds neither. Once Phase C runs, the old
statement is gone from the specification, and a task marked `obsolete` would have no record of what
it was built to do — leaving nobody able to answer the question the user will eventually be asked
("do we remove that code?").

For each `DELTA.md`, edit its target artifact:

| Section | Operation |
|---|---|
| `ADDED` | Append the criterion block to the target's `## Acceptance Criteria`, after the existing ones |
| `MODIFIED` | Find the `### Criterion: <slug>` block and **replace it whole** — header, statement and scenarios — with the block from the delta |
| `REMOVED` | Delete the `### Criterion: <slug>` block entirely |

The slug in the header is the match key. Replace the block from its `###` header up to (not
including) the next `###` header or the next `##` section.

**Do not carry `> Was:` or `> Why:` into the target.** They belong to `HISTORY.md` (Phase D). A
`STORY.md` states what is required now, never what it used to require.

**Do not reformat, reorder or reword anything the delta did not name.**

For a Feature-level delta, apply the same operations to the `FEATURE.md` story table and the
`Plan/INDEX.md` story rows. An `ADDED` user story is created whole from the delta — its folder,
its `STORY.md` with every criterion block the delta carries, its `FEATURE.md` table row, and its
`Plan/INDEX.md` row. Its tasks do not exist yet; the completion report routes them to
`temper-tasks`.

For the PRD delta (`Docs/Functional-Analysis/Changes/DELTA.md`), apply the same operations to the
§4 capability list of `Docs/Functional-Analysis/PRD.md`: `ADDED` capabilities are appended,
`MODIFIED` ones replaced whole, `REMOVED` ones deleted. Touch nothing in the PRD outside §4 —
this is the capability list moving with the specification, not a PRD rewrite.

### Phase D — Record the rationale

For each artifact you just changed, append to its `HISTORY.md` — creating the file if this is its
first change. The history file sits beside the artifact:

| Artifact | Its history |
|---|---|
| `.../User-Stories/<story>/STORY.md` | `.../User-Stories/<story>/HISTORY.md` |
| `.../Features/<feature>/FEATURE.md` | `.../Features/<feature>/HISTORY.md` |
| `Plan/INDEX.md` | `Plan/HISTORY.md` |
| `Docs/Functional-Analysis/PRD.md` | `Docs/Functional-Analysis/HISTORY.md` |

**Newest entry first**, directly under the title:

```markdown
# History — [story-slug]

## [YYYY-MM-DD] · [change-slug]

**Modified** `[criterion-slug]`
> Was: [the Was: line from the delta]
> Why: [the Why: line from the delta]

**Removed** `[criterion-slug]`
> Why: [the Why: line from the delta]
```

In a story's, Feature's or `Plan/`'s history, record only `MODIFIED` and `REMOVED` — an `ADDED`
criterion explains itself, and its rationale belongs to the change that introduced it, not to the
story's history. Record only the rationale: never the affected tasks, never what the code did. Those
files answer *why is the system like this* and nothing else.

**The PRD's history is the exception, and it is not optional — see immediately below.**

#### `Docs/Functional-Analysis/HISTORY.md` records additions too — it has a second reader

The PRD's history is the one file in that table with a reader other than a human asking *why*:
`workflow/architect/document-update-workflow` reads it to find what moved the PRD since each
PRD-derived document was last generated. **A change it cannot see is a document it will report as
current while it is behind.**

So a `## [YYYY-MM-DD] · [change-slug]` header goes in for **every** change that touched PRD §4,
including one that only added capabilities, and additions are listed under it:

```markdown
## [YYYY-MM-DD] · [change-slug]

**Added** `[capability]`
```

An `**Added**` entry carries no `> Why:` — the rule that an addition explains itself still holds,
and inventing a rationale for it would be noise. It is there as the record that the PRD moved and
what it gained, which is exactly what the update pass needs to judge whether a document moved with
it.

This applies **only** to `Docs/Functional-Analysis/HISTORY.md`. A story's or Feature's history has
no second reader — nothing derives staleness from it — so there the rule above stands unchanged and
an added criterion records nothing.

When creating a `STORY.md`'s first `HISTORY.md`, add the reference line to the story header if it is
not already there:

```markdown
**History:** ./HISTORY.md — _rationale only. Not an implementation input; do not read unless asked._
```

The prohibition is written on the reference line itself, not only in `task-lifecycle`. An agent that
reads a file mentioning another file will open it by default; the warning has to travel with the
reference.

### Phase E — Resolve the affected tasks

Work from the `## Affected tasks` table of each delta, and re-derive it against the task files —
never trust the table alone, it was written before approval.

**A task implements several criteria, and a change rarely touches all of them.** Resolve each task
once, from what happened to *its* criteria as a whole — never once per criterion, or a task with
three criteria gets marked three times and ends up with whichever status was written last.

For each affected task, sort its `Implements:` slugs into three groups: **removed**, **modified**,
and **untouched**. Then:

| The task's criteria | Task status now | Result |
|---|---|---|
| **All** removed | `done` / `pending-review` | → `obsolete` — it implements nothing that is still required |
| **All** removed | `pending` | Delete the task file and its `Plan/INDEX.md` row |
| Some removed and/or modified, **at least one untouched or modified survives** | `done` / `pending-review` / `in-progress` | → `stale` — part of it must be reworked, part must come out, the rest stays |
| Some removed and/or modified | `pending` | Leave for `temper-tasks` to rewrite — no status change, no code exists yet |
| None — only untouched criteria | any | Leave alone. A task is not affected because it lives in a story that changed |

Then remove every removed slug from the `Implements:` field of every task that survives, so no field
names a criterion that no longer exists.

> **`obsolete` is only for a task that has nothing left to do.** A task implementing three criteria
> where one was removed is still required for the other two — it is `stale`, not `obsolete`. Marking
> it `obsolete` would park real, still-required work behind a user decision it does not need.

**Never delete code.** `obsolete` means a human has to decide whether the implementation comes out;
it is surfaced in the completion report, not acted on.

#### Every task you mark records what changed, criterion by criterion

A status alone does not tell the next agent what to do. A task implements several criteria and a
change usually touches one or two of them — so `stale` on its own means *"something in here moved,
figure out what"*, and the agent redoes the whole task or, worse, guesses. It also carries no record
of which criterion produced which line of code, so without being told what a criterion **used to
require**, it implements the new rule and leaves the old one standing beside it.

So directly under `**Status:**` in the task file, itemize what happened to **each** criterion,
using the statements you kept from Phase C:

```markdown
**Status:** stale
**Stale since:** [YYYY-MM-DD] · [change-slug]
> **Modified** `[criterion-slug]` — previously required: [the statement as it read before].
>   Re-implement this part against the criterion as it reads in the story now.
> **Removed** `[criterion-slug]` — implemented: [the statement, before it was deleted].
>   This behaviour is no longer required. Remove it.
> Every other criterion in `Implements:` is unchanged — leave what implements them alone.
```

```markdown
**Status:** obsolete
**Obsolete since:** [YYYY-MM-DD] · [change-slug]
> Implemented `[criterion-slug]`: [the statement as it read before it was deleted].
> Removed because: [the Why: from the delta].
```

Rules:

- **One `>` entry per criterion that changed, with what happened to it** — `Modified` or `Removed`.
  A criterion the change did not touch gets no entry.
- **Always close a `stale` block with the "every other criterion is unchanged" line.** It is what
  turns the block into a scope: this much is rework, the rest is finished work to leave alone.
  Without it the agent has no way to tell how much of the task is in play.
- **The previous statement is a removal instruction, not a specification.** It is written to be
  found and deleted, never to be built. The wording says so in-band, because an agent that reads two
  versions of a rule will otherwise try to satisfy both.
- **This is not history.** It is the context of one pending reimplementation, scoped to the delta
  that caused it. The rationale still lives in `HISTORY.md`, and implementation agents still never
  read that file.
- The block is cleared when the task reaches `pending-review` — see `workflow/task-lifecycle`.
- A `pending` task never gets one: there is no code to correct.

### Phase F — Clean up

Only after Phases C, D and E all succeeded, and in this order:

1. **Carry the reconciliation forward.** If any `DELTA.md` had a `## Reconciliation` section, copy
   each entry into `Plan/INDEX.md` under `## Pending reconciliation`, creating the section if it
   does not exist:

   ```markdown
   ## Pending reconciliation

   _Work on data that already exists, identified when a change was applied.
   `temper-tasks` turns each entry into a task and removes it from here._

   ### `product-name-must-be-unique` — inventory-management / register-new-product

   Two products currently share a name across categories. The older one keeps the name; the newer
   one gets the category appended, and the owner is notified.
   ```

2. **Record the change in `Plan/CHANGELOG.md`** — one line, newest first, creating the file with
   its header if it does not exist:

   ```markdown
   # Plan Changelog

   _One line per applied specification change, newest first. Written by
   `workflow/analyst/spec-delta-apply` when a change is applied. This file answers what
   changed and when; the why lives in each artifact's `HISTORY.md`._

   - [YYYY-MM-DD] · **[change-slug]** — [feature-slug]/[story-slug] · criteria: [N] added, [N] modified, [N] removed · tasks: [N] stale, [N] obsolete
   ```

   List every artifact the change touched, comma-separated; for a project-level delta write the
   level instead of a story (`project · feature added: gift-cards`). Omit any count that is zero.
   **No rationale here — one line is the whole entry.** The why lives in the `HISTORY.md` files
   written in Phase D; this file only answers what changed and when.

   If a line for this change-slug already exists — a previous application that failed after this
   step — leave it and never append a second. Same principle as the pre-flight: already-applied is
   not a failure.

3. Delete every `Changes/` folder belonging to this change.
4. If the change's registration in `§ Pending changes` carries a `Settles spec debt:` line, delete
   each quoted entry from `Plan/INDEX.md § Spec debt` — and the section itself when it empties. An
   entry already absent is a retried application, not a failure. Never touch an entry the
   registration did not quote. This comes **before** step 5, which deletes the registration the
   line lives in.
5. Delete the change's entry from `Plan/INDEX.md § Pending changes`. If it was the last one, delete
   the section too.

**Steps 1 and 2 come before step 3 for the same reason cleanup comes last.** The `DELTA.md` is about
to be deleted and it is the only place the reconciliation is written; and once the `Changes/` folders
and the `§ Pending changes` entry are gone, the changelog line is the only global record that the
change ever happened. Deleting first would destroy work the user explicitly approved, leaving a
system whose data contradicts its own specification and no record that anyone ever noticed.

It goes in `Plan/INDEX.md` and not in the completion report because a report is not durable: if the
session ends before `temper-tasks` runs, a report is gone and `INDEX.md` is still there. This is the
same reason `§ Pending changes` lives there.

> **Why this needs a durable home at all, when added criteria do not.** A criterion with no task is
> re-derivable — `temper-tasks` reads the story and sees it. "Two products already share a name" is
> nowhere in the specification and cannot be re-derived from anything. If it is lost, it is lost.

**Cleanup is last on purpose.** Until this phase runs, a failure anywhere leaves the deltas on disk
and the application retryable. Once the folders are gone, there is nothing to retry from.

### Phase G — Self-verification

Re-read what you wrote and confirm:

1. Every `ADDED` criterion is present in its target; every `REMOVED` one is gone; every `MODIFIED`
   one matches the delta exactly.
2. Every criterion in every touched artifact still follows `workflow/criterion-format` — header,
   statement, at least one labelled scenario.
3. No `Implements:` field anywhere names a criterion that no longer exists.
4. Every task status you changed matches in both the task file and the `Plan/INDEX.md` Status
   column.
5. Every task you set `stale` or `obsolete` carries its `**Stale since:**` / `**Obsolete since:**`
   block, with one entry per criterion that changed and the previous statement of each. An
   `obsolete` task without it can never be resolved by anyone; a `stale` one without it makes the
   agent redo the whole task.
6. No task is `obsolete` while any criterion in its `Implements:` survives, and every `stale` block
   ends with the "every other criterion is unchanged" line.
7. Every `HISTORY.md` you wrote has a `Why:` for each `MODIFIED` and `REMOVED` entry. If the change
   touched PRD §4, `Docs/Functional-Analysis/HISTORY.md` carries an entry for this change-slug —
   **including when the change only added capabilities.** Without it the update pass cannot see that
   the PRD moved.
8. Every `## Reconciliation` entry of every delta now appears under `Plan/INDEX.md § Pending
   reconciliation`, naming the same criterion. Nothing was dropped.
9. No `Changes/` folder of this change survives, and `§ Pending changes` no longer lists it. Every
   entry its `Settles spec debt:` line quoted is gone from `§ Spec debt`.
10. No criterion the delta did not name was altered.
11. `Plan/CHANGELOG.md` holds exactly one line for this change — present, and not duplicated by a
    retry.
12. If the change added or removed a story, or removed a Feature: the PRD delta was part of the
    change and PRD §4 now reflects it — the capability is there for every story that now exists,
    and gone for every story that no longer does. A change that moved the specification without
    moving the PRD was proposed invalid; stop and report it rather than papering over it.

If any check fails, fix it before reporting. Never report completion over a specification you know
is inconsistent.

### Phase H — Completion report

```
✅ Change applied — [change-slug]

Specification:
  [feature-slug] / [story-slug]
    ➕ Added:    [criterion-slug]
    ✏️ Modified: [criterion-slug]
    ➖ Removed:  [criterion-slug]

Tasks:
  [task-slug]     done → stale     — rework [N] of its [M] criteria; the rest stay
  [task-slug]     done → obsolete  — implemented only removed criteria

Existing data to reconcile:
  [criterion-slug] — [what already exists that violates it]

Rationale recorded in: [N] HISTORY.md
Change recorded in: Plan/CHANGELOG.md
Cleaned up: [N] Changes/ folder(s), Plan/INDEX.md § Pending changes

Next:
• [N] added criteria have no tasks yet → temper-tasks
• [N] reconciliation entries need tasks → temper-tasks
• [N] stale tasks need reimplementation
• [N] obsolete tasks need a decision: remove the implementation, or keep it?
• PRD §4 moved — the documents derived from it are now behind → temper-architect (Document Update)
  (omit this line when the change carried no PRD delta)
```

Omit any `Next:` line that has no items. The `obsolete` line is a question for the user — never
resolve it yourself.

---

## When application fails

Report exactly what happened and stop. Never improvise a repair.

```
❌ Change not applied — [change-slug]

Blocked at: [phase]
Reason: [precisely what did not resolve — delta file, slug, artifact]

Nothing was changed. The Changes/ folders are intact and the change is
still listed in Plan/INDEX.md § Pending changes.
```

If the failure happened after Phase C started, say exactly which artifacts were already written and
that the `Changes/` folders were kept so the application can be retried. **Never delete a
`Changes/` folder on a failed run.**

---

## Absolute rules

- **ALWAYS apply in the same turn as the approval.** Never defer, never suggest a command, never leave it "ready to apply".
- **NEVER apply without explicit user approval.**
- **NEVER apply part of a change** — all deltas of a change, or none.
- **ALWAYS run the full pre-flight (Phase B) before writing anything.**
- **ALWAYS treat an already-applied entry as done, not as a failure** — that is what makes a retry safe.
- **ALWAYS replace a `MODIFIED` criterion whole**, matching on the header slug.
- **NEVER alter a criterion the delta did not name.**
- **NEVER copy `Was:` / `Why:` into the specification** — they belong to `HISTORY.md`.
- **ALWAYS write an entry in `Docs/Functional-Analysis/HISTORY.md` for every change that touched PRD §4**, additions included. It is the only file the architect's Document Update mode can read to learn the PRD moved; a change missing from it makes every PRD-derived document look current.
- **ALWAYS capture the previous statement of every `MODIFIED` and `REMOVED` criterion before Phase C overwrites it** — it is the only moment it exists.
- **ALWAYS write the `Stale since:` / `Obsolete since:` block on every task you mark**, with one entry per criterion that changed and that criterion's previous statement. A status without it tells the next agent nothing about what to remove — or how much of the task is even in play.
- **NEVER mark a task `obsolete` while any of its criteria survive** — that is `stale`. `obsolete` is only for a task left with nothing to implement.
- **ALWAYS resolve a task once, from all of its criteria together** — never once per criterion, or the last write wins and the status is arbitrary.
- **ALWAYS write the `do not read unless asked` warning on the `**History:**` reference line.**
- **NEVER delete code, and never resolve an `obsolete` task** — surface it to the user.
- **ALWAYS copy `## Reconciliation` into `Plan/INDEX.md § Pending reconciliation` before deleting any `Changes/` folder** — the delta is its only other copy, and it cannot be re-derived from the specification.
- **ALWAYS record the change as one line in `Plan/CHANGELOG.md` before deleting any `Changes/` folder** — after cleanup it is the only global record that the change happened. Never a second line for the same change, and never rationale in it.
- **ALWAYS say in the completion report when the change moved PRD §4** — the documents derived from the PRD are behind as of that moment, and the report is where the user learns it. Never open one of those documents and never judge whether it really moved: that reading belongs to the architect, in its Document Update mode.
- **ALWAYS delete `Changes/` last**, and never on a failed run.
- **ALWAYS self-verify (Phase G) before reporting.**
