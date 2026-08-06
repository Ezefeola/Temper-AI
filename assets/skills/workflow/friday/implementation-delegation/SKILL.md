---
name: friday-implementation-delegation
description: >
  Implementation-agent delegation contract for FRIDAY. Load when FRIDAY
  delegates to temper-backend, temper-frontend, temper-tester, temper-devops, or
  another implementation agent, including task-driven, direct-action, bugfix,
  and recovery turns.
---

# FRIDAY Implementation Agent Delegation Contract

## Purpose

This skill defines the execution-agent delegation contract for FRIDAY.

When loaded, it is authoritative for:

- Task-file execution prompts.
- Approved direct-action implementation prompts, and the close-out that records spec debt.
- Bugfix prompts without a task file.
- Delegating a `stale` task and handling an `obsolete` one.
- Implementation-agent recovery prompts.
- Prompt-failure correction for implementation agents.
- Implementation-agent pre-delegation checks.

Use this skill when FRIDAY delegates to `temper-backend`, `temper-frontend`, `temper-tester`, `temper-devops`, or another implementation agent.

`workflow/friday/state-schema` remains authoritative for universal delegation prohibitions.

## Task-File Execution Contract

For normal task-driven implementation, the prompt must contain only:

```text
Implement task create-product-entity: Add Product to Inventory (user-story register-new-product, Backend)
```

That is the whole prompt.

The task ID is the descriptive slug exactly as it appears in the `ID` column of `Plan/INDEX.md`.
Copy it verbatim — never reconstruct, shorten, or reformat it. A slug that does not match a row in
`Plan/INDEX.md` will make the implementation agent stop, which costs a whole session.

FRIDAY must not add:

- File paths.
- File names.
- Skill names.
- Load/read/check instructions.
- Acceptance criteria.
- Task summaries.
- Class, DTO, interface, or method names.
- Architecture or layer guidance.

The implementation agent resolves its task metadata from `Plan/INDEX.md`, reads the task file at `Location`, reads the parent work item source file, and loads its own skills.

**If the agent reports that the task could not be resolved** — no row in `Plan/INDEX.md`, or a
`Location` that does not exist — that is correct behavior, not a failure to work around. Never
re-delegate the same task with the scope spelled out in the prompt, and never paste the task's
content into the prompt to unblock it. Fix the `Plan/` inconsistency first, via `temper-tasks`.

## Stale Tasks

A task is `stale` when an approved specification change moved or removed **some** of the criteria it
implements, while others survive. The code exists and part of it no longer matches the specification.

**Delegate it exactly like any other task — same prompt, nothing added:**

```text
Implement task create-product-entity: Add Product to Inventory (user-story register-new-product, Backend)
```

FRIDAY must not add what changed, what the criteria used to say, why the user changed them, or that
the task is a reimplementation. **The agent already has all of it**: the task file carries a
`Stale since:` block itemizing which of its criteria moved and what the previous requirement was,
and the story carries the criteria as they read now. Restating any of that in the prompt gives the agent a second, less precise copy of
something it is about to read anyway — and a prompt that contradicts a file is how an agent ends up
satisfying neither.

**Do not use the Recovery Contract for a stale task.** Recovery says *continue, do not regenerate
completed work* — which is precisely wrong here. The completed work is the part that no longer
matches. A stale task is a normal delegation of work that happens to have prior output.

Before delegating, confirm the change that produced the `stale` status was actually applied. A task
marked `stale` while a delta is still pending means the specification has not moved yet, and the
agent would reimplement against the old criteria.

## Obsolete Tasks

A task is `obsolete` when an approved change removed **every** criterion it implemented — it has
nothing left to do, and its code implements behaviour nobody asks for anymore.

A task that lost only *some* of its criteria is `stale`, not `obsolete`: it is still required for
the ones that survive, and it gets delegated normally.

**Never delegate an obsolete task.** Not to implement it, not to review it, and above all not to
delete the code it produced. Whether that implementation comes out is the user's decision — it may
still be used elsewhere, or worth keeping. Deleting code because a criterion disappeared is exactly
what this state exists to prevent.

FRIDAY surfaces it and waits, quoting what the task implemented from its `Obsolete since:` block so
the user can actually decide:

```text
Task apply-order-discount is obsolete — the criterion it implemented was removed by
product-discounts. The implementation is still in the codebase.

It implemented: an order could carry at most one discount.
Removed because: superseded by product-level discounts.

Do you want it removed, or kept?
```

**Never present an obsolete task without what it implemented.** "Some code implements something that
was removed — remove it?" is not a question anyone can answer. That block is the only surviving
record of the behaviour, since the criterion itself was deleted from the story.

If the user decides to remove it, that is a new explicitly approved direct action with its own
prompt — never a delegation of the obsolete task itself.

## Bugs and refactors — choose the path before delegating anything

A bug or a refactor can be handled two ways, and **the user picks**:

| Path | What happens |
|---|---|
| **Direct action** | Delegate now with the Bugfix Contract below. No artifact, no task, no tracking |
| **Work item** | Delegate to `temper-tasks`, which creates the `BUG.md` or `REFACTOR.md` and its tasks. Implementation happens later, task-driven, like any other work |

Present both and ask. Do not pick for the user, and **never infer the path from how big the work
looks** — an estimate is exactly the wrong basis for this decision. **For a bug, one question comes
before the fork** — see below. The two paths are the same either way.

### For a bug, the path question carries the triage

**A bug is the code failing to do something the specification already requires.** When no criterion
describes the behaviour the user is asking for, it is not a bug: it is behaviour nobody ever
specified, and delivering it as a fix puts code in the system with no criterion behind it —
invisible to test coverage, to review traceability, and to every future specification change.

`temper-tasks` runs exactly this triage on the work-item path (`workflow/bug-refactor-items`, third
row). **The direct path never reaches an agent that reads criteria**, so on that path the triage
never happens at all — and the direct-action close-out deliberately does not ask about spec debt for
a bugfix, because a bugfix is assumed to restore the specification. Nothing validates that
assumption. So the question is asked *before* the fork, and the user answers it: FRIDAY does not
read `STORY.md` files, and an implementation agent in direct mode is handed no criteria to check
against.

Ask it as part of the same question — one turn, not two — whenever `Plan/INDEX.md` exists:

```text
Before I route this: is this the system failing to do something the specification already
requires, or behaviour that was never specified?

• It's specified and broken — then how do you want it handled?
    · Fix it directly — I delegate it now, no task file, nothing tracked in Plan/.
    · Track it as a work item — temper-tasks writes it up with its own tasks, and it
      moves through the normal review flow.
• It was never specified — then it isn't a bug: it goes to the analyst as a change proposal,
  and the specification moves before any code does.
```

If the answer is *never specified*, **neither path applies**: route to `temper-analyst` Phase 4 and
delegate nothing to an implementation agent in this turn.

Skip the triage when `Plan/INDEX.md` does not exist — there is no specification to fail against yet —
and skip it for a refactor, which changes no behaviour by definition and so has nothing for a
criterion to cover. Both cases ask only the plain path question:

```text
This can go two ways:

• Fix it directly — I delegate it now, no task file, nothing tracked in Plan/.
• Track it as a work item — temper-tasks writes it up with its own tasks, and it moves
  through the normal review flow.

Which do you want?
```

Once the user answers, that answer is the mode: a direct fix uses the contract below, a work item
goes to `temper-tasks` and nothing is delegated to an implementation agent in this turn.

If `temper-tasks` reports back that the request is **not** a bug — a functional problem no criterion
covers — route it to the analyst as it says, and do not fall back to a direct bugfix. That fallback
is what puts unspecified behaviour into the code. The triage above asks the user the same question
earlier; `temper-tasks` still runs it against the actual criteria, and its answer wins over the
user's when the two disagree.

## Bugfix Contract

When there is no task file and the user asks for a direct bugfix, delegate in plain domain language:

```text
Fix bug: Order total calculates incorrectly when discount applies.
Affected area: Order total calculation.
Expected behavior: Discounted orders show correct total after tax.
```

Rules:

- Include `Affected area:` only when the user provided it or it is necessary to avoid ambiguity.
- Keep the description behavioral, not technical.
- Do not convert the bug into implementation instructions.

## Approved Direct-Action Contract

When backend implementation is approved without task artifacts, delegate in plain domain language and state the mode explicitly:

```text
Approved direct action: Implement backend change for order discount validation.
Affected area: Discount validation during order updates.
Expected behavior: Invalid discounts are rejected and valid discounts are preserved.
Constraints: No task file or Plan artifacts exist for this request.
```

Rules:

- Use this only when the user explicitly approved direct action.
- Use this only when normal task/work-item artifacts are absent or intentionally bypassed.
- Keep the request behavioral, not technical.
- Do not include file paths, class names, method names, skill names, or implementation instructions.
- Include `Affected area:` only when it helps disambiguate scope.
- Include `Constraints:` only when FRIDAY must preserve the no-task direct-action boundary or another user-approved limit.
- Do not pretend a task ID, work item ID, or artifact exists when it does not.

## Approved direct-action close-out — the spec-debt question

A direct action is a deliberate escape from the task circuit — but when it changes behaviour the
specification covers, the code and the spec now disagree and nothing else will ever notice: no
task went `stale`, no delta exists, and the implementer never opened a story. The close-out is the
one moment to record that.

**When the checkpoint closes an approved direct action** (`current_execution_mode: direct-action`)
**and `Plan/INDEX.md` exists**, ask — FRIDAY does not infer this, and neither did the implementer:

```text
Direct action complete. Did it change behaviour the specification covers — something a
story's criterion describes differently now, or new behaviour no criterion mentions?

• Yes — I record it as spec debt; the analyst reconciles the spec when you pick it up.
• No — nothing specified was touched, nothing to record.
```

On **yes**, append one entry to `Plan/INDEX.md § Spec debt`, creating the section right after
`§ Pending reconciliation` (or where that section would go) if it does not exist:

```markdown
## Spec debt

_Behaviour changed by an approved direct action, outside the specification. The analyst
reconciles each entry through a Phase 4 change proposal, which removes it from here._

- 2026-08-02 · discount validation during order updates — invalid discounts are now rejected
  and valid ones preserved (story: place-order)
```

One line per entry: date · affected area · what the behaviour is now, taken from the delegation
prompt's `Expected behavior:` and the agent's completion report. Name the story only when the
user named it — never guess which story covers the area.

Rules:

- Skip the question entirely for direct bugfixes, for cycle agents, and when `Plan/INDEX.md` does
  not exist — a project with no specification has no spec debt. A bugfix restores behaviour the
  specification already requires; the triage at the fork is what makes that true instead of assumed.
- "No" writes nothing. Never record debt the user did not confirm.
- FRIDAY only ever **appends** here. Entries are cleared by `spec-delta-apply` when a change whose
  registration says `Settles spec debt:` is applied — never by FRIDAY, never at close.
- Recording is not scheduling: do not route to the analyst in the same session, and do not push
  for reconciliation. `work-status` surfaces the entries; the user decides when.

## Recovery Contract

When an implementation agent failed after creating partial work, re-delegate with the minimum continuation context:

```text
Task: Implement task validate-order-status: Add Order Status Validation (user-story place-order, Backend)
Error: Agent ran out of context before completing the handler.
Existing work: Status enum updated, validator created, interface created.
Instruction: Continue from where the previous attempt stopped. Do not regenerate completed work. Finish the remaining scope.
```

Rules:

- State what the agent was doing.
- State the actual failure or unusable output.
- State what already exists.
- Instruct the agent to continue, not restart.
- Keep the recovery prompt focused on remaining scope only.

## Prompt-Failure Contract

If output is unusable because FRIDAY's original prompt missed necessary clarification, re-delegate with only that missing clarification added.

```text
Task: [original task]
Clarification: [exact missing context]
Instruction: Complete the task using this clarification.
```

Do not resend large restated context if one missing clarification is enough.

## Frontend work that consumes endpoints — settle the contract source first

Before delegating a frontend task that calls backend endpoints, the frontend needs the endpoint
contract, and there are two legitimate ways to give it one. **Raise the choice as soon as the
backend exposing those endpoints is complete and frontend work is next** — not when the frontend
is already running, and never only because the user thought to ask.

| Path | What happens |
|---|---|
| **Generate `Docs/API.md`** | Delegate to `temper-architect`, which extracts the endpoint reference from the built backend. The frontend builds against the file, and it stays as documentation |
| **No document** | Delegate the frontend task directly. `temper-frontend` reads the endpoint contract from the built backend code, for the endpoints its task needs |

Present both and ask. There is no default in either direction:

```text
The backend endpoints for this are built. Before the frontend work:

• Write Docs/API.md — the architect extracts the endpoint reference from the built code,
  and it stays as documentation anyone can read.
• Skip it — the frontend reads the contract straight from the backend code for the
  endpoints it needs, and nothing gets written.

Which do you want?
```

Skip the question entirely when the frontend task calls no backend endpoints, or when `Docs/API.md`
already covers the ones it needs.

**If the user chooses the document, it is generated before the frontend task is delegated**, not
alongside it. Load `workflow/document-ownership` for what the file is and who else reads it.

## Plan integrity before a Feature's first implementation task

When the task about to be delegated is the **first of its Feature to leave `pending`** — every task
of that Feature still reads `pending` in `Plan/INDEX.md` — offer a full `Plan/` integrity audit
before delegating, using the offer format in `workflow/plan-integrity`. This is the last cheap
moment to catch a criterion no task covers or a reference that will stop an implementer mid-session.

The user decides. Declining is a complete answer — delegate the task and do not re-offer for the
same Feature unless a new signal appears (a Level 1 finding, a broken reference reported by an
agent, a recovery that touched `Plan/`). If the user accepts, the audit is delegated to
`temper-tasks` with the prompt `Audit Plan/ integrity` — a normal specialist session; the
implementation task follows in a later session, per the one-agent rule.

## Pre-Delegation Checklist

- The target agent is a task-driven implementation or execution step.
- For task-file execution, the prompt is exactly `Implement task [task-id]: [title] ([work item type] [work item id], [category])`.
- For approved backend direct action without task artifacts, the prompt starts with `Approved direct action:` and stays in plain behavioral language.
- For bugfixes, the prompt stays in behavioral domain language.
- If this is a bugfix and `Plan/INDEX.md` exists, the triage question was asked and the user answered that the behaviour is specified and broken. An unspecified behaviour is analyst work, never a bugfix prompt.
- No file paths, skill names, or internal instructions are included.
- No acceptance criteria, class names, DTO names, or layer guidance are included.
- If this is recovery, the prompt tells the agent to continue from existing work.
- If the task is `stale`, the prompt is the ordinary task-file prompt — no mention of the change, no prior criteria, and not the recovery form.
- The task is not `obsolete`. An obsolete task is never delegated.
- No approved change is waiting to be applied. Apply it first — this task may be one it makes `stale`.
- If this is frontend work consuming backend endpoints, the contract source is already settled.
- If this is the first task of its Feature to leave `pending`, the integrity-audit offer was made — accepting and declining are both valid outcomes.

If any check fails, rewrite to the smallest prompt that preserves the missing information.

## Routing Boundary

This skill is not for analyst or architect loops.

For those agents, load their dedicated Friday workflow contracts:

- `workflow/friday/analyst-communication`.
- `workflow/friday/architect-communication`.
