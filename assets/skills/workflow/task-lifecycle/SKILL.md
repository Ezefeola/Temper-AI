---
name: task-lifecycle
description: >
  Canonical task status lifecycle for TemperAI implementation agents (temper-backend,
  temper-frontend, temper-tester, temper-devops). Load in task-driven mode to check a task's
  readiness and transition its status. Single source of truth for the
  pending → in-progress → pending-review → done flow. Implementation agents never mark a task
  done — the orchestrator does that on user approval.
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
```

On rejection, the orchestrator sends the task back for changes (it returns to `in-progress`).

| Status | Meaning | Who sets it |
|---|---|---|
| `pending` | Not started | `temper-tasks` at creation |
| `in-progress` | An implementation agent is working on it | the implementation agent, at start |
| `pending-review` | Implementation complete, awaiting user approval | the implementation agent, at completion |
| `done` | The user approved the output | the orchestrator (FRIDAY), on approval |

**The implementation agent NEVER sets `done`.** Only the orchestrator marks a task `done`, and only
after the user explicitly approves the output.

## Defensive reading — the scope comes from the task file, never from the ID

The task file is the only source of scope. If it does not resolve, **stop and report**. Do not
reconstruct what the task probably means from its ID, from its title in `Plan/INDEX.md`, or from the
surrounding story.

This is the most expensive failure mode in the system: an agent that fills the gap with something
plausible produces clean, convention-correct code that implements the wrong thing — and nothing
downstream catches it, because the code looks right. A stopped session costs one message. A wrong
implementation costs the review, the rework, and the trust in every other task.

Stop and report when:

- the `Location` in `Plan/INDEX.md` points at a file that does not exist;
- the delegated ID has no row in `Plan/INDEX.md`;
- the task file exists but has no `## Description`, no acceptance criteria, or no completion
  criterion;
- a `Dependencies:` entry names an ID that has no row in `Plan/INDEX.md`.

In every one of those cases the correct output is a short report naming what could not be resolved,
and then silence. Never a best guess.

## Procedure — at task start (readiness)

1. Resolve the task from `Plan/INDEX.md` and read the task file at its `Location`. If the ID has no
   row, or the `Location` does not resolve to a file on disk, report
   `Task [id] could not be resolved: [no row in Plan/INDEX.md | Location <path> does not exist].`
   and stop. Do not infer the scope from the ID or the title.
2. Check the task's own status. If it is already `done` or `pending-review`, report
   `Task [id] is already [status]. Skipping.` and stop.
3. If the task file has a `dependencies:` section, verify every dependency is `done` or
   `pending-review` in `Plan/INDEX.md`. If a dependency has no row at all, report
   `Task [id] depends on [dep-id], which does not exist in Plan/INDEX.md.` and stop. If any is
   still `pending` or `in-progress`, report
   `Task [id] depends on [dep-id] which is not yet complete. Skipping.` and stop.
4. Set the task's status to `in-progress` in the task file and in the `Plan/INDEX.md` Status column.
   Output: `✅ Task [id] marked as in-progress`.

## Procedure — at task completion

After the work is implemented and verified:

1. Set the task's status to `pending-review` in the task file and in the `Plan/INDEX.md` Status
   column. Output: `⏳ Task [id] marked as pending-review`.
2. Report completion to the orchestrator. **Do NOT ask the user for approval** — the orchestrator
   handles that.
3. **NEVER set `done`.** The orchestrator sets `done` after the user approves.

## Absolute rules

- Status is a word in the task file `status:` field and the `Plan/INDEX.md` Status column — never a checkbox.
- A dependency counts as satisfied when it is `done` or `pending-review`.
- Never start a task already at `done` or `pending-review`.
- Never mark a task `done` — that transition belongs to the orchestrator on user approval.
- In direct-action or bugfix mode (no task ID), do not create or modify task artifacts to simulate tracking.
- **Never reconstruct a task's scope from its ID, its `Plan/INDEX.md` title, or its story.** If the task file does not resolve, stop and report.
- Never rename a task, story or feature, and never edit `Plan/INDEX.md` beyond the `Status` column of your own task's row.
