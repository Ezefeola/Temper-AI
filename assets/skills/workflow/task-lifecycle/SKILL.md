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
`Implement task T002: Add Product (user-story US-001, Backend)`.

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
| `done` | The user approved the output | the orchestrator (FRIDAY / JARVIS), on approval |

**The implementation agent NEVER sets `done`.** Only the orchestrator marks a task `done`, and only
after the user explicitly approves the output.

## Procedure — at task start (readiness)

1. Resolve the task from `Plan/INDEX.md` and read the task file at its `Location`. If no task
   ID/title can be resolved, report `No task context found. The orchestrator should pass a task
   ID/title that exists in Plan/INDEX.md.` and stop.
2. Check the task's own status. If it is already `done` or `pending-review`, report
   `Task [T###] is already [status]. Skipping.` and stop.
3. If the task file has a `dependencies:` section, verify every dependency is `done` or
   `pending-review` in `Plan/INDEX.md`. If any is still `pending` or `in-progress`, report
   `Task [T###] depends on [T###] which is not yet complete. Skipping.` and stop.
4. Set the task's status to `in-progress` in the task file and in the `Plan/INDEX.md` Status column.
   Output: `✅ Task [T###] marked as in-progress`.

## Procedure — at task completion

After the work is implemented and verified:

1. Set the task's status to `pending-review` in the task file and in the `Plan/INDEX.md` Status
   column. Output: `⏳ Task [T###] marked as pending-review`.
2. Report completion to the orchestrator. **Do NOT ask the user for approval** — the orchestrator
   handles that.
3. **NEVER set `done`.** The orchestrator sets `done` after the user approves.

## Absolute rules

- Status is a word in the task file `status:` field and the `Plan/INDEX.md` Status column — never a checkbox.
- A dependency counts as satisfied when it is `done` or `pending-review`.
- Never start a task already at `done` or `pending-review`.
- Never mark a task `done` — that transition belongs to the orchestrator on user approval.
- In direct-action or bugfix mode (no task ID), do not create or modify task artifacts to simulate tracking.
