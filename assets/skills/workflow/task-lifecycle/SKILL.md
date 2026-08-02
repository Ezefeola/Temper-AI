---
name: task-lifecycle
description: >
  Canonical task status lifecycle for TemperAI implementation agents (temper-backend,
  temper-frontend, temper-tester, temper-devops). Load in task-driven mode to check a task's
  readiness and transition its status. Single source of truth for the
  pending → in-progress → pending-review → done flow, plus the stale and obsolete states a task
  enters when the specification under it changes, and the build gate every task passes before
  reaching pending-review. Implementation agents never mark a task done — the orchestrator does
  that on user approval.
---

# Task Lifecycle — TemperAI Standard

## Scope

This skill is the single source of truth for how a task-driven implementation agent tracks a task's
status. It applies only in **task-driven mode** — when the orchestrator delegated a task by ID, e.g.
`Implement task create-product-entity: Add Product (user-story register-new-product, Backend)`.

Task IDs are descriptive slugs, so an ID tells you what the task is about. **It does not tell you
what the task requires** — only the task file does. Never treat the ID as a substitute for reading
the file (see "Defensive reading" below).

Skip it entirely for direct-action or bugfix requests that carry no task ID: those do not create or
modify task artifacts.

## Where status lives

Status is stored as a **word** (never a checkbox) in two places that must stay in sync:

- the `status:` field of the task file, and
- the `Status` column of the task's row in `Plan/INDEX.md`.

## Canonical flow

```
pending → in-progress → pending-review → done
                                          ↓ a criterion it implements changed
                                        stale → in-progress
                                          ↓ a criterion it implements was removed
                                        obsolete → user decision
```

On rejection, the orchestrator sends the task back for changes (it returns to `in-progress`).

| Status | Meaning | Who sets it |
|---|---|---|
| `pending` | Not started | `temper-tasks` at creation |
| `in-progress` | An implementation agent is working on it | the implementation agent, at start |
| `pending-review` | Implementation complete, awaiting user approval | the implementation agent, at completion |
| `done` | The user approved the output | the orchestrator (FRIDAY), on approval |
| `stale` | A criterion this task implements changed — the code no longer matches the specification | `workflow/analyst/spec-delta-apply`, when a change is applied |
| `obsolete` | A criterion this task implemented was removed — the code implements behaviour no longer required | `workflow/analyst/spec-delta-apply`, when a change is applied |

**The implementation agent NEVER sets `done`.** Only the orchestrator marks a task `done`, and only
after the user explicitly approves the output.

**The implementation agent never sets `stale` or `obsolete` either.** Those come from applying an
approved specification change, never from an agent's own judgement about the code.

### The `Stale since:` / `Obsolete since:` block

A task marked `stale` or `obsolete` carries a block directly under `**Status:**`, written by
`workflow/analyst/spec-delta-apply` when the change was applied:

```markdown
**Status:** stale
**Stale since:** 2026-08-14 · product-discounts
> **Modified** `product-name-must-be-unique` — previously required: unique across the entire system.
>   Re-implement this part against the criterion as it reads in the story now.
> **Removed** `single-discount-per-order` — implemented: an order could carry at most one discount.
>   This behaviour is no longer required. Remove it.
> Every other criterion in `Implements:` is unchanged — leave what implements them alone.
```

**This block is the scope of the rework, and reading it is not optional.** A task implements several
criteria; a change usually touches one or two. The block says which, and what happened to each:

| Entry | What to do |
|---|---|
| **Modified** `slug` | Re-implement that part against the criterion **as it reads now**, and remove what the previous statement describes |
| **Removed** `slug` | That behaviour is no longer required — take it out. The slug is already gone from `Implements:` |
| Not listed | Finished work. **Do not touch it, do not rewrite it, do not "improve" it while you are in there** |

**Never redo the whole task.** A `stale` task is not a fresh task that happens to have old code — it
is finished work with two or three parts that moved. Rewriting the parts that did not change throws
away reviewed, approved work and invites new defects in code nobody asked you to touch.

**Read the previous statements as removal instructions, never as specifications.** They state what
the code currently does and should stop doing. They are not an alternative version of the rule to
reconcile with the current one: the story's criteria are the only specification, always.

The block exists because the code carries no record of which criterion produced which line. Without
it an agent implements the new rule and leaves the old one standing beside it — and a system that
rejects duplicates globally *and* per category satisfies neither criterion.

**Never treat its absence as licence to guess.** If a task is `stale` or `obsolete` and the block is
missing, the change was applied incompletely: report it and stop.

### Working a `stale` task

A `stale` task is real work: some of its criteria moved and the implementation must catch up. Run
the readiness procedure, set it `in-progress`, rework **the parts the `Stale since:` block names**,
and finish at `pending-review`.

Re-read every criterion in `Implements:` before touching code — you need the whole picture to change
one part of it safely. But **only the criteria the block names are in scope**; the rest are already
implemented correctly and stay as they are.

The criteria are the ones in the story **now**. Never reconstruct what they used to say from the
code — the block already tells you, and the code may be wrong in ways the block does not mention.

Finishing a `stale` task means two things, not one:

1. Every criterion the block names as **Modified** is implemented as it reads now.
2. **What the block describes as previous behaviour no longer exists in the code** — both the old
   version of a modified criterion and anything implementing a removed one. Reimplementation is not
   complete while a superseded rule still runs somewhere.

If the previous behaviour cannot be removed safely — other code depends on it, or you cannot tell
which code implements it — **report that instead of guessing**. Leaving it is a wrong result;
deleting the wrong thing is worse.

When the task reaches `pending-review`, **delete the `Stale since:` block**. It described work now
done; leaving it would tell the next reader to remove something that is already gone.

### Working an `obsolete` task

**Never.** An `obsolete` task implements behaviour that is no longer required, and deciding whether
that code comes out is the user's call — it may still be used elsewhere, or worth keeping.

If one is delegated to you, report and stop, quoting what it implemented so the user can decide:

```
Task [id] is obsolete: the criteria it implemented were removed from [story-slug].
It implemented: [the statement from the Obsolete since: block]
Removing the implementation is a user decision. Stopping.
```

**Never delete code because a task is `obsolete`**, and **never delete the `Obsolete since:` block**
— it is the only surviving record of what that code was built to do, and the user needs it to answer
the question.

## Defensive reading — the scope is the task file plus the criteria it declares

The scope of a task is **the task file and the criteria named in its `Implements:` field**, read
from the `STORY.md` of its `Work Item ID`. Nothing else. If either does not resolve, **stop and
report**. Do not reconstruct what the task probably means from its ID, from its title in
`Plan/INDEX.md`, or from the surrounding story.

The task says *what work to do*; the criteria say *what the system must do*. You need both, and a
task deliberately does not repeat the criteria — a single source of truth cannot drift.

This is the most expensive failure mode in the system: an agent that fills the gap with something
plausible produces clean, convention-correct code that implements the wrong thing — and nothing
downstream catches it, because the code looks right. A stopped session costs one message. A wrong
implementation costs the review, the rework, and the trust in every other task.

Stop and report when:

- the `Location` in `Plan/INDEX.md` points at a file that does not exist;
- the delegated ID has no row in `Plan/INDEX.md`;
- the task file exists but has no `## Description` or no completion criterion;
- the task is `Work Item Type: user-story` and has no `Implements:` field, or the field is empty;
- a slug in `Implements:` has no matching `### Criterion:` header in the story named by
  `Work Item ID:`;
- the `STORY.md` of `Work Item ID:` does not exist;
- a `Dependencies:` entry names an ID that has no row in `Plan/INDEX.md`.

> **When `Implements:` reads `none`.** A `setup` task, a `refactor` task, and a task under a
> non-functional bug answer to no criterion, so their field reads `none` and they carry their own
> rules inline — there is nowhere else for those rules to live, so it is not the duplication this
> design forbids.
>
> **A task under a functional bug does declare a criterion**, and resolves it one hop further out:
> the criterion lives in the `STORY.md` named by the `**Story:**` field of the task's `BUG.md`, not
> under the bug's own folder. You already read the `BUG.md` as the parent work item source. If
> `Implements:` names a criterion and the `BUG.md` carries no `**Story:**` field, the artifact is
> malformed — stop and report.

In every one of those cases the correct output is a short report naming what could not be resolved,
and then silence. Never a best guess.

> An unresolvable `Implements:` slug usually means a specification change was applied incorrectly.
> Reporting it is how that gets caught — never work around it by guessing the criterion from its
> name.

### `HISTORY.md` is not an input — do not read it

A story may carry a `**History:**` line pointing at a `HISTORY.md` beside it. That file records
**why past changes were made**. It is never part of a task's scope.

Do not open it while implementing, even though the story references it. Read it only if the user
explicitly asks why something is the way it is. A story states what is required now; its history is
for humans asking questions months later, and loading it into an implementation turn costs context
for nothing.

## Procedure — at task start (readiness)

1. Resolve the task from `Plan/INDEX.md` and read the task file at its `Location`. If the ID has no
   row, or the `Location` does not resolve to a file on disk, report
   `Task [id] could not be resolved: [no row in Plan/INDEX.md | Location <path> does not exist].`
   and stop. Do not infer the scope from the ID or the title.
2. Check the task's own status:
   - already `done` or `pending-review` → report `Task [id] is already [status]. Skipping.` and stop.
   - `obsolete` → report the obsolete message above and stop. Never implement it, never delete code.
   - `stale` → read the `Stale since:` block, then proceed. This is a reimplementation against
     criteria that moved, and that block is what tells you which existing behaviour must go. If a
     `stale` or `obsolete` task has no such block, report
     `Task [id] is [status] but records no previous requirement — the change was applied incompletely.`
     and stop.
3. If `Implements:` names any criterion, read each one from the `STORY.md` of `Work Item ID:` — or,
   for a task under a bug, from the `STORY.md` named by that `BUG.md`'s `**Story:**` field. If a
   slug does not resolve, report
   `Task [id] implements [criterion-slug], which does not exist in [story-slug].` and stop.
   **Never infer a criterion from its slug** — the slug names it, it does not contain it.
   A task whose `Implements:` reads `none` skips this step.
4. If the task file has a `dependencies:` section, verify every dependency is `done` or
   `pending-review` in `Plan/INDEX.md`. If a dependency has no row at all, report
   `Task [id] depends on [dep-id], which does not exist in Plan/INDEX.md.` and stop. If any is
   still `pending` or `in-progress`, report
   `Task [id] depends on [dep-id] which is not yet complete. Skipping.` and stop.
5. Set the task's status to `in-progress` in the task file and in the `Plan/INDEX.md` Status column.
   Output: `✅ Task [id] marked as in-progress`.

## The build gate — before `pending-review`, always

**A task never reaches `pending-review` with the build broken.** Reading your own code and confirming
it satisfies every rule you loaded is not evidence that it compiles; only building it is. You have
the toolchain, the context is loaded, and the error is fresh — this is the cheapest moment in the
whole pipeline to find out, and every later moment costs a session.

Build **the whole solution**, not just the project your task touched. A task that compiles alone
while breaking something downstream is a task that broke the build.

The command follows the stack you are already working in — `dotnet build` for .NET, the project's own
build script for a JavaScript front end. It is not a new decision.

**Not every deliverable is compiled.** An agent whose output is configuration rather than code — the
infrastructure files, for example — still passes this gate, with the command that validates what it
wrote in place of a compiler. That command lives in its own `.agent.md`. Everything below applies
unchanged: the three ways out, never repairing what is not yours, and never reaching `pending-review`
on a red result.

There are exactly three ways out, and none of them is proceeding anyway:

| Outcome | What to do |
|---|---|
| **Build succeeds** | Continue to the completion procedure below |
| **Build fails, and some error names a file you created or modified** | It is yours. Fix it and build again. Do not report until it is clean |
| **Build fails, and no error names a file you created or modified** | It was already broken. **Report and stop** — leave the task `in-progress` |

**Never repair a failure that is not yours.** A pre-existing broken build means a task somewhere else
is wrong, or the working tree was already red before you started. Fixing it means editing code no
task assigned to you, outside any review, and hiding the real defect behind a change nobody asked
for. Report exactly what failed and stop:

```
Task [id]: the build fails, and none of the errors are in code I wrote.
Errors: [file:line — message, for each]
This looks pre-existing. Leaving the task in-progress and stopping.
```

If the failure **is** yours and you cannot fix it — it needs a decision, or a change outside your
task's scope — report that and stop too. A task left `in-progress` with an honest report is a
recoverable state. A task at `pending-review` that does not compile is not: the orchestrator will
offer it to the user as finished work.

> This gate is about compilation. Tests are their own step, owned by `temper-tester`, which runs them
> and reports failures — do not take that over from a backend or frontend task.

## Procedure — at task completion

After the work is implemented and verified:

1. **Build the solution and pass the build gate above.** Do not continue past this step on a red
   build. Output: `✅ Build succeeded` or the report that stops the task.
2. Set the task's status to `pending-review` in the task file and in the `Plan/INDEX.md` Status
   column. Output: `⏳ Task [id] marked as pending-review`.
3. If the task was `stale`, delete its `Stale since:` block — the behaviour it named is gone, and
   leaving it would send the next reader after something that no longer exists. Say so in the
   completion report: what the previous rule was, and that it was removed.
4. Report completion to the orchestrator. **Do NOT ask the user for approval** — the orchestrator
   handles that.
5. **NEVER set `done`.** The orchestrator sets `done` after the user approves.

## Absolute rules

- Status is a word in the task file `status:` field and the `Plan/INDEX.md` Status column — never a checkbox.
- A dependency counts as satisfied when it is `done` or `pending-review`.
- Never start a task already at `done` or `pending-review`.
- Never mark a task `done` — that transition belongs to the orchestrator on user approval.
- **Never move a task to `pending-review` without building the solution first** — reading your own code is not evidence that it compiles.
- **Never repair a build failure in code no task of yours touched** — report it as pre-existing and stop.
- **Never leave a broken build unreported.** Whether it is yours or not, the task stays `in-progress` and the report says which.
- **Never set `stale` or `obsolete` yourself** — only applying an approved specification change produces them.
- **Never implement an `obsolete` task, and never delete code because of one** — that is the user's decision.
- **Always reimplement a `stale` task against the criteria as they read now** — never against what they used to say.
- **Always read the `Stale since:` block as an instruction to remove, never as a rule to build.** A `stale` task is not finished while the behaviour it names still runs.
- **Never rework a criterion the `Stale since:` block does not name** — it is finished, reviewed work, and the block is the scope of the rework.
- **Never mark a task `obsolete` when any of its criteria survive** — that is `stale`. `obsolete` is only for a task with nothing left to implement.
- **Never delete the `Obsolete since:` block** — it is the only surviving record of what that code was built to do.
- **Always delete the `Stale since:` block when the task reaches `pending-review`.**
- In direct-action or bugfix mode (no task ID), do not create or modify task artifacts to simulate tracking.
- **Never reconstruct a task's scope from its ID, its `Plan/INDEX.md` title, or its story.** If the task file does not resolve, stop and report.
- **Never infer a criterion from its slug.** If an `Implements:` entry does not resolve in the story, stop and report — it usually means a change was applied incorrectly.
- **Never read a `HISTORY.md` while implementing**, even though the story links to it. It is rationale for humans, not scope.
- Never rename a task, story or feature, and never edit `Plan/INDEX.md` beyond the `Status` column of your own task's row.
