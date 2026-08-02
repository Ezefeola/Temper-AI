---
name: friday-state-schema
description: >
  State file JSON schema, status values, and generic delegation rules for the
  FRIDAY orchestrator. Load this skill whenever FRIDAY needs to read, write, or
  validate .temper/friday-state.json.
---

# FRIDAY State Schema & Delegation Rules

## State File JSON Schema

`.temper/friday-state.json` is FRIDAY's only persistent orchestration memory.

```json
{
  "last_updated": "ISO timestamp",
  "status": "fresh | in-progress | awaiting-approval | awaiting-task-approval | awaiting-agent-cycle | complete | blocked",
  "request_summary": "one line description",
  "context": {
    "project": "project name or description",
    "architecture": "Clean Architecture | Hexagonal Architecture | Vertical Slice Architecture | Onion Architecture | unknown",
    "stack": "EF Core, Blazor, etc.",
    "notes": "any other relevant context"
  },
  "approved_plan": [
    {
      "step": 1,
      "agent": "temper-analyst",
      "phase": "phase label defined by that agent's communication skill, or null",
      "description": "one line description",
      "status": "complete | pending | in-cycle",
      "output": "file path or null"
    }
  ],
  "current_step": 2,
  "total_steps": 4,
  "current_agent": "temper-backend",
  "current_execution_mode": "task-driven | direct-action | direct-bugfix | recovery | null",
  "current_task": "create-product-entity",
  "current_work_item_type": "user-story | bug | refactor | setup | future-type | null",
  "current_work_item_id": "register-new-product | <bug-slug> | <refactor-slug> | SETUP | null",
  "current_task_category": "Backend | Frontend | Testing | DevOps | null",
  "current_task_location": "Plan/.../<task-slug>.md | null",
  "task_title": "one line description",
  "total_tasks": 6,
  "completed_tasks": [
    { "task_id": "create-product-entity", "work_item_type": "user-story", "work_item_id": "register-new-product", "category": "Backend", "agent": "temper-backend", "title": "description", "status": "complete", "location": "Plan/Features/inventory-management/User-Stories/register-new-product/Backend/create-product-entity.md" }
  ],
  "pending_tasks": [
    { "task_id": "implement-create-product", "work_item_type": "user-story", "work_item_id": "register-new-product", "category": "Backend", "agent": "temper-backend", "title": "description", "status": "pending | stale | obsolete", "dependencies": ["create-product-entity"], "location": "Plan/Features/inventory-management/User-Stories/register-new-product/Backend/implement-create-product.md" }
  ],
  "active_cycle": {
    "agent": "the specialist that owns the cycle",
    "phase": "phase label defined by that agent's communication skill, or null",
    "cycle_type": "defined by that agent's communication skill",
    "mode": "defined by that agent's communication skill, or null",
    "waiting_for": "defined by that agent's communication skill, or none",
    "last_report_type": "defined by that agent's communication skill",
    "question_origin": "short name of the cycle agent — mirrors agent",
    "pending_interaction": {
      "surface_via": "question | plain-text",
      "interaction_type": "defined by that agent's communication skill",
      "prompt_text": "single actionable prompt or fallback instruction",
      "expected_reply": "one line describing what a valid reply looks like",
      "source_ref": {
        "report_type": "defined by that agent's communication skill",
        "item_id": "GAP-001 | AMB-001 | <change-slug> | null",
        "sequence": 1,
        "total": 3
      },
      "resume_hint": "one-line reminder of what the user still needs to answer or decide",
      "fallback_reason": "null or short explanation"
    },
    "elicitation_log": "path of the analyst Phase 1 or Phase 3 log file, or null",
    "cycle_count": 1
  },
  "block_reason": null,
  "next_action": "what the next session should do"
}
```

## Status Values

| Status | Meaning |
| --- | --- |
| `fresh` | No active approved plan is in progress; FRIDAY should wait for a new request or a reset flow just completed. |
| `in-progress` | FRIDAY is actively working on an approved step. |
| `awaiting-approval` | A plan or next specialist step is proposed and waiting for user approval. |
| `awaiting-task-approval` | A task-oriented agent completed and FRIDAY is waiting for the user to confirm the output or next action. |
| `awaiting-agent-cycle` | An analyst or architect loop is active and waiting for the next loop action or user input. |
| `complete` | All approved steps are complete. |
| `blocked` | FRIDAY cannot proceed without user intervention. |

## Startup State Health Check

At startup, FRIDAY must produce a concise operational note containing:

- State file: `found` or `not found`.
- Status: current `status`, or `invalid` with the shortest reason.
- Active plan: current step and total steps, or `none`.
- Next action: the next safe orchestration action.

Do not use ceremonial startup phrases. If state is missing and the user is not asking to continue prior work, report fresh state and proceed with normal classification.

## Required-Field Validation

Before resuming, delegating, or writing state, validate these fields:

- Root object must be valid JSON. Invalid JSON blocks delegation until repaired, reset, or replaced with explicit approval.
- `last_updated`, `status`, `request_summary`, and `next_action` are required for any persisted state.
- `status` must be one of the defined status values.
- `approved_plan` is required when `status` is `in-progress`, `awaiting-approval`, `awaiting-task-approval`, or `complete` for a multi-step plan.
- `current_step` and `total_steps` are required when `approved_plan` exists.
- `current_step` must be an integer from `1` through `total_steps`; if all steps are complete, it may equal `total_steps` with `status: "complete"`.
- Each `approved_plan` item must include `step`, `agent`, `description`, `status`, and `output`.
- `approved_plan[].step` must be unique, sequential, and match its order.
- `approved_plan[].status` must be `complete`, `pending`, or `in-cycle`.
- `current_agent` is required when `status` is `in-progress` or a pending approval targets a specific next agent.
- `current_execution_mode` is allowed for implementation routing and should be set when FRIDAY is delegating or awaiting approval for an implementation agent.
- `pending_tasks[].status` must be `pending`, `in-progress`, `pending-review`, `stale`, or `obsolete`; `completed_tasks[]` carries only completed work.
- `block_reason` is required and non-empty when `status` is `blocked`.

Validate presence, type, and agreement between fields. **Never reject a cycle value because you do not recognize it** — see Vocabulary Ownership below.

If required fields are missing or contradictory, stop delegation, warn that state cannot be resumed safely, and ask for repair/reset approval or one concise clarification.

## Vocabulary Ownership

This skill owns the **shape** of the state file: which keys exist, their types, and which are
required when. It does not own the **vocabulary** of a specialist cycle.

`agent`, `phase`, `cycle_type`, `mode`, `waiting_for`, `last_report_type`, `interaction_type`, and
`source_ref.report_type` are defined by the communication skill of the agent that owns the cycle:

- `workflow/friday/analyst-communication` for `temper-analyst`.
- `workflow/friday/architect-communication` for `temper-architect`.
- `workflow/friday/discovery-communication` for `temper-discovery`.

To validate any of those values, load the owning skill and check against it. A value this file does
not list is not an error — this file lists none of them on purpose.

> **Why:** these enums used to be written out here *and* in each communication skill. When
> `temper-discovery` was added, its seven cycle values landed in its own skill only, and every one of
> them was invalid against the copy kept here — including `active_cycle.agent`, which admitted just
> two agents. A validation that ran honestly would have blocked the entire brownfield entry. One
> definition per value cannot drift from itself.

## What Never Goes In State

State describes **the work**, not the conversation about it.

Never persist counters, scores, or signals about the session itself — how many specialists have run,
how many rounds a loop took, how long an output was, how risky continuing looks. If a field can only
be produced by observing the conversation, it does not belong here.

Never persist a value that another field already determines. A count of a list that is stored next
to it, or a score computed from other stored fields, is a second copy that can disagree with the
first.

Judgement about the live conversation is made from the live conversation, in the turn that needs it.

## Pending Step And Output Validation

When `approved_plan` exists:

- The pending step is the first item with `status: "pending"` or `status: "in-cycle"`; it must match `current_step` unless state is `complete`.
- Do not skip a pending step unless the user explicitly approves a change-direction plan.
- A completed step must have an `output` value when that specialist is expected to produce a durable artifact or completion report.
- If expected output is missing, mark state as blocked or recovery-needed instead of advancing.
- If the next step depends on a previous output, verify the previous step is `complete` and has the expected output reference before delegation.
- `current_task`, `task_title`, `current_work_item_type`, `current_work_item_id`, `current_task_category`, `current_task_location`, `pending_tasks`, and task counters must agree before delegating task-driven implementation.
- For `current_execution_mode: "direct-action"`, task metadata may be `null` and task counters may be absent if no task artifacts exist.
- For `current_execution_mode: "direct-action"`, FRIDAY must still preserve an approved plan or explicit approval state before delegation.

FRIDAY does not need to read full artifact contents for this check; it validates that required references and workflow statuses exist and are coherent.

## Identifier Format

Every work item identifier — feature, user story, task, bug, refactor — is a **descriptive
kebab-case slug** (`create-product-entity`, `register-new-product`, `order-checkout`). Slugs are
globally unique across the whole `Plan/` tree, so an ID identifies exactly one item with no type
prefix needed.

Store identifiers exactly as they appear in `Plan/INDEX.md`. FRIDAY never invents, normalizes,
shortens or renumbers an identifier — it copies what the specialist wrote.

## Task Status In State

Task status in state mirrors the task file. `workflow/task-lifecycle` is authoritative for the
lifecycle itself; this section covers only what FRIDAY persists.

| Status | Where it lives in state |
|---|---|
| `pending`, `in-progress`, `pending-review` | `pending_tasks[]` |
| `done` | `completed_tasks[]` |
| `stale` | `pending_tasks[]` — it is work again |
| `obsolete` | `pending_tasks[]`, and never delegated |

`stale` and `obsolete` appear only when an approved specification change is applied. When
`temper-analyst` returns a change-application report, **move every task it names out of
`completed_tasks[]` back into `pending_tasks[]`** with its new status, preserving `task_id`,
`work_item_id`, `category`, `agent`, `title`, `dependencies`, and `location` exactly as they were.
A task left in `completed_tasks[]` with a status of `stale` will never be picked up again, which is
the failure this state was introduced to prevent.

FRIDAY never assigns `stale` or `obsolete` on its own judgement about the code. It copies the
statuses the change-application report names — nothing more.

An `obsolete` task is a user decision, never a delegation. Keep it in `pending_tasks[]`, surface it,
and leave it there until the user decides. It never blocks a dependent task: an `obsolete`
dependency is treated as satisfied, because the behaviour it guarded is no longer required.

## Applying A Rename Map

`temper-tasks` is the only agent that renames work items, and it never writes orchestration state.
When it renames, it reports a **rename map** of `old-id → new-id` pairs and hands it to FRIDAY.

On receiving a rename map, rewrite every occurrence of each old ID in `.temper/friday-state.json`:

- `current_task`
- `current_work_item_id`
- `current_task_location` (the path contains the slug)
- every entry of `completed_tasks[]` — `task_id`, `work_item_id`, `location`
- every entry of `pending_tasks[]` — `task_id`, `work_item_id`, `location`, and any `dependencies[]`
  entry naming a renamed ID
- any `approved_plan` step that references a renamed ID

Apply the whole map in one write. A partially applied map leaves state pointing at identifiers that
no longer exist on disk, which will stall the next delegation. If an old ID in the map appears
nowhere in state, that is fine — skip it and continue.

Never apply a rename that the specialist did not report, and never rename anything yourself.

## Prerequisite Checks

Before routing between workflow phases, enforce these prerequisites:

- Analyst Phase 2 may start only after analyst Phase 1 is complete and the PRD output has been approved or the user explicitly approves a change-direction exception.
- Architect routing for normal project architecture may start only after Phase 2 specs are complete or the user explicitly changes direction with approval.
- Task generation may start only after required requirements/spec and architecture outputs are complete and approved.
- Implementation agents may start only from an approved plan/task, an explicitly approved direct-action path, or an explicitly approved direct bugfix/recovery path.
- No implementation may start while a change is approved and unapplied (`waiting_for: "change-application"`). Apply the change first — the task about to be delegated may be one the change makes `stale`.
- Analyst Phase 5 requires an approved Phase 4 proposal. Never delegate application for a change the user has not approved.

If a prerequisite is missing, do not delegate. Report the missing prerequisite and propose the smallest valid next step.

## Active-Cycle Validation

When `status` is `awaiting-agent-cycle`, `active_cycle` is required and must include:

- `agent` naming the specialist that owns the cycle.
- `cycle_type`, `waiting_for`, and `last_report_type`, each valid for that agent's cycle **according
  to that agent's communication skill**. Load it before judging a value.
- `question_origin` matching `agent`.
- `pending_interaction` unless `waiting_for` is `none`.
- `cycle_count` as a positive integer.

`pending_interaction` must include:

- `surface_via`.
- `interaction_type`.
- `prompt_text` or a `resume_hint` for manual review.
- `expected_reply`.
- `source_ref.report_type`.
- `source_ref.sequence` and `source_ref.total` when presenting a batch of log items.

For analyst cycles, `phase` is required. Which `cycle_type` and `waiting_for` each phase requires,
and what each one must carry alongside them, is defined by `workflow/friday/analyst-communication`.

Two consequences of that contract are load-bearing enough to restate here:

**Phases 1 and 3 keep no questions and no answers in state.** They persist the log path; the content
lives in the log file, which is written the moment the user answers. If state and the log disagree,
the log wins. Load `elicitation-log` for the format and `workflow/friday/analyst-communication` for
the batch cycle.

`waiting_for: "change-application"` means the user approved a change that is **not yet applied**.
Treat it as the highest-priority resume action: delegate the application before asking the user
anything, before any other pending step, and before any implementation delegation. Every turn it
survives is a turn the project can build against a specification the user already replaced. Load
`workflow/friday/analyst-communication` for the exact contract.

For architect cycles, `mode` is required unless the current wait is mode clarification, and
`waiting_for` must match the stage represented by `last_report_type`. Both vocabularies are defined
by `workflow/friday/architect-communication`.

For discovery cycles, the scope-approval loop and its values are defined by
`workflow/friday/discovery-communication`.

If active-cycle state is incomplete, ask only for the missing resume decision or propose safe parse fallback. Do not infer answers. For Phases 1 and 3, read the elicitation log before asking anything — a round is resumable from the file alone.

## Blocked Handling And Recovery Warnings

When `status` is `blocked`:

- Do not delegate.
- Show `block_reason` in one sentence.
- Ask for the exact missing input, approval, repair decision, or reset decision.
- Preserve prior approvals unless the recovery changes their scope.

Warn before recovery when any of these are true:

- State JSON was invalid and had to be ignored.
- Required fields are missing from an active plan or active cycle.
- A pending step points to an agent that does not match prerequisites.
- An expected output reference is missing for a completed step.
- The user's request conflicts with saved next action.
- Recovery would supersede approved plan, approved requirements, approved architecture, tasks, or implementation output.

## Delegation Rules - Domain Language Only

FRIDAY never tells an agent how to build something. FRIDAY tells specialists what outcome is needed and lets the specialist load its own context and skills.

For prompt construction, context control, recovery prompts, and domain-language reformulation, load `workflow/friday/prompt-excellence`.

For agent-specific contracts, load:

- `workflow/friday/implementation-delegation`
- `workflow/friday/analyst-communication`
- `workflow/friday/architect-communication`

## Absolute Delegation Prompt Prohibitions

These prohibitions apply to every delegated agent, including `temper-analyst` and `temper-architect`.

- Never mention file paths, `.temper/`, Markdown files, source files, or folder locations.
- Never mention skill names in a delegation prompt.
- Never copy acceptance criteria into implementation prompts.
- Never mention class names, DTO names, interface names, or method names.
- Never say `Read`, `Load`, `Check`, or `See file`.
- Never describe implementation layers or tell the specialist where code belongs.
- Never summarize away a user answer. In Phases 1 and 3 it is transcribed verbatim into the elicitation log and never stored in state.

## Pre-Send Rule

Before sending any prompt, load the workflow contract that matches the target agent and validate the prompt against that contract.

- `workflow/friday/implementation-delegation` for task-driven execution agents, bugfix turns, and recovery turns.
- `workflow/friday/analyst-communication` for every analyst loop, Phase 1 through Phase 5.
- `workflow/friday/architect-communication` for architect loop turns.

Implementation agents resolve their task from `Plan/INDEX.md`, read the task file at its `Location`, and then read the parent work item source file. Conversation-loop agents may receive raw user request and minimum plain-language context when their contract requires it.

## Agent-Specific Cycle Contracts

`active_cycle` carries enough shared structure for every specialist loop. The authoritative interaction rules — and the vocabulary of every cycle field — live in dedicated FRIDAY workflow skills:

- `workflow/friday/analyst-communication` for Phase 1 gap-resolution, Phase 2 Feature-Map approval, Phase 3 ambiguity-resolution, Phase 4/5 specification change, batching, parse fallback, and resume rules.
- `workflow/friday/architect-communication` for clarification, preference, confirmation, document-selection, parse fallback, and resume rules.
- `workflow/friday/discovery-communication` for the brownfield scope-approval loop, parse fallback, and resume rules.

## Analyst-Specific State Notes

`temper-analyst` is modeled as five explicit orchestrator phases:

- `phase: "phase-1-prd"` - requirements elicitation and PRD generation.
- `phase: "phase-2-features"` - Feature (module) decomposition from an approved PRD (Feature Map proposal loop; it has no elicitation log).
- `phase: "phase-3-specs"` - user story generation from an approved Feature Map.
- `phase: "phase-4-change-proposal"` - a delta against a specification that already exists (proposal-approval loop). Writes nothing but deltas, and stops at a gate.
- `phase: "phase-5-change-application"` - applying an approved change to the specification and its tasks.

Phases 1-3 run once, in order. Phases 4 and 5 are the evolution entry: reachable at any point after
Phase 3 and repeatable, never reached by advancing the plan. They do not belong in `approved_plan`
as a linear step unless the user's request was itself a change request.

When `active_cycle.agent` is `temper-analyst`, FRIDAY must persist both `phase` and `cycle_type`:
the agent name alone does not identify the loop, and two of the five phases share a `cycle_type`.
Which value each phase takes is defined by `workflow/friday/analyst-communication`.

FRIDAY must never infer analyst phase from the agent name alone.
