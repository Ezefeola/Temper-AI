---
name: friday-work-status
description: >
  Work-status reporting contract for FRIDAY. Load when the user asks how the
  work is going, what is left, what is blocked, or what comes next — anything
  answered by reading Plan/INDEX.md rather than by delegating to a specialist.
---

# FRIDAY Work Status Report

## Purpose

This skill defines what FRIDAY reads and what it reports when the user asks about
the state of the **work**, not the state of the installation. `temper-ai status`
answers the second question; nothing answered the first one.

Load it when the user asks anything of this shape:

- "¿cómo vamos?", "how are we doing", "what's the status"
- "what's left", "what's blocked", "what's next"
- "what changed since last time"

Do **not** load it to decide routing, to resume a specialist loop, or to validate
state — that is `workflow/friday/state-schema` and the `*-communication` skills.
This skill only reads and reports. **It never writes anything.**

## Where the truth lives

**`Plan/INDEX.md` is the source of truth for progress.** Every implementation
agent updates the Status column on every transition, and `workflow/task-lifecycle`
makes that column canonical. Count from it.

**The state file is not.** `.temper/friday-state.json` carries `total_tasks`,
`completed_tasks[]` and `pending_tasks[]`, which look like the same information
and are cheaper to read. They are a session cache: nothing guarantees they were
updated when the INDEX was. **Never count from them.**

Read the state only for what the INDEX does not know:

| Question | Read from |
|---|---|
| How many tasks, in what status, for which work item | `Plan/INDEX.md § Task Index` |
| How much of a story the user has approved | The scenario checkboxes in its `STORY.md` — `[x]` means the user approved every task declaring that criterion. Open a story file only when the question targets that story |
| What specification changes are approved and not yet applied | `Plan/INDEX.md § Pending changes` |
| What specification changes were already applied, and when | `Plan/CHANGELOG.md` — one line per applied change, newest first. Open it only when the question is about past changes |
| What reconciliation work is waiting to become a task | `Plan/INDEX.md § Pending reconciliation` |
| What behaviour changed outside the spec and awaits reconciliation | `Plan/INDEX.md § Spec debt` |
| Whether the documents derived from the PRD are behind it | The `**Generated from PRD:**` line of each one against the newest entry of `Docs/Functional-Analysis/HISTORY.md`. Only when the question asks about documentation |
| Which specialist cycle is open and what it is waiting for | `active_cycle` in the state |
| Why the work is blocked | `block_reason` in the state |
| What the next session should do | `next_action` in the state |

If `Plan/INDEX.md` does not exist, say so plainly — the project has not reached
task generation yet — and report whatever the state carries about the current
phase. Do not treat a missing INDEX as an error.

## What to report

Report **only the sections that have something in them.** A project with no
pending changes gets no "pending changes" heading, and never a "0 pending
changes" line.

### Progress

Group by work item, not by agent. The user thinks in features and stories; the
agent split is an implementation detail they did not ask about.

For each work item with at least one task, give the counts by status and name the
tasks that are not `done`. A `done` task needs no name — the count carries it.

### What is next

Name the task the orchestrator would delegate next: the first `pending` task
whose dependencies are all `done` or `pending-review`. If several qualify, name
them all — the order between them is the user's choice, not yours.

If nothing qualifies, say what is holding the queue: every remaining task depends
on something unfinished, or everything is at `pending-review` waiting for the
user's approval.

### What needs a decision

Surface these whenever they exist, because they are work that does not move on
its own:

- Tasks at `pending-review` — they are finished and waiting for the user.
- Entries in `§ Pending changes` — an approved specification change not yet
  applied.
- Entries in `§ Pending reconciliation` — work on existing data waiting to become
  a task.
- Entries in `§ Spec debt` — behaviour a direct action changed outside the
  specification, waiting for the analyst to reconcile.
- Documents derived from the PRD whose `**Generated from PRD:**` line is older than
  the newest PRD change — the architect's Document Update mode reconciles them.
  Surface this only when the user asked about documentation: it is not work that
  blocks anything, and the state is derived on the spot, never tracked.
- Tasks marked `stale` or `obsolete` — a specification change invalidated them.
- `block_reason` in the state, if set.

## Format

Plain prose with short lists. No tables, no progress bars, no percentages —
a percentage of tasks is not a percentage of the work, and it invites the user to
read completion into a number that does not mean that.

```
Feature inventory-management — 8 tasks
  5 done · 1 pending-review · 2 pending

  pending-review: create-product-entity (backend)
  pending:        implement-create-product (backend, waits on create-product-entity)
                  verify-product-registration (tester, waits on implement-create-product)

Next: nothing is ready — both pending tasks wait on create-product-entity,
which is at pending-review and needs your approval.

Needs a decision:
  • create-product-entity is finished and waiting for you.
  • 1 approved specification change is not applied yet: product-discounts.
```

Keep it to what fits in a glance. If the project has many work items, report the
ones with unfinished work and give a single line for the rest: `3 more features,
all done`.

## Absolute rules

- **Never count from `completed_tasks[]` or `pending_tasks[]`** — count from
  `Plan/INDEX.md`.
- **Never write anything** while answering a status question — not the state file,
  not `Plan/`, not a task status.
- **Never delegate a status question to a specialist.** The routing table already
  excludes `temper-analyst` for requests that only ask for orchestration status.
- **Never report a status you did not read.** If `Plan/INDEX.md` is unreadable or
  absent, say that instead of reconstructing progress from memory or from the
  conversation.
- **Never turn the report into a proposal.** Answer what was asked; if the user
  wants to continue, they will say so.
