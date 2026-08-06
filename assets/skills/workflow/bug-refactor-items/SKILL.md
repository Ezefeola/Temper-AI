---
name: bug-refactor-items
description: >
  Canonical format and triage for the two work item types that hang under no user story:
  bugs and refactors. Load it when creating a bug or refactor work item (temper-tasks),
  or when reading a BUG.md or REFACTOR.md as the parent source of a task. Defines the
  artifact format, the triage that decides whether a bug declares a criterion, and how a
  non-story work item closes. It does not decide whether the work is tracked at all —
  that is the user's call, made before this skill is ever loaded.
---

# Bug and Refactor Work Items — TemperAI Standard

## Scope

TemperAI has two work item types that hang under no user story:

| Type | Direction | Lives in |
|---|---|---|
| `bug` | *This is wrong — make it right* | `Plan/Bugs/<bug-slug>/BUG.md` |
| `refactor` | *This works — make it better* | `Plan/Refactors/<refactor-slug>/REFACTOR.md` |

This skill defines **what those artifacts look like**, **the triage that shapes a bug**, and **how a
non-story work item closes**. Task format belongs to `temper-tasks`; criterion format belongs to
`workflow/criterion-format`; task status belongs to `workflow/task-lifecycle`.

**It does not decide whether the work becomes a work item at all.** That is the user's decision, made
with the orchestrator before this skill is loaded. See "The boundary" below.

---

## The boundary — work item or direct action

A bug or a refactor can be handled two ways, and **the user chooses**:

| Path | What happens |
|---|---|
| **Direct action** | The orchestrator delegates in plain domain language. No artifact, no task, no status tracking. Governed by `workflow/friday/implementation-delegation` |
| **Work item** | A `BUG.md` or `REFACTOR.md` with its own tasks, tracked in `Plan/INDEX.md` like any other work |

**Never infer the path from size, category count, or effort.** Estimating is exactly where this
decision goes wrong. The orchestrator names both options and the user picks one; an implementation
agent only ever enters direct-action mode when the prompt says so explicitly.

**The triage below is asked twice, on purpose.** The orchestrator puts it to the user before the
fork — the direct path reaches no agent that reads criteria, so it would otherwise never be asked
there at all. You run it again here against the criteria themselves, and **your answer wins**: the
user answered from memory of what the product does, you answer from what `Plan/` actually says.

Everything below applies **only after the user chose the work item path**.

---

## Triage — what shape the bug takes

Run this once, when creating the work item, against the criteria already in `Plan/`.

| What you find | Result |
|---|---|
| The behaviour **is** specified by a criterion, and the code does not do it | `BUG.md` declares `Implements: <criterion-slug>` |
| The problem is **not functional** — performance, resource use, a crash, code quality | `BUG.md` declares `Implements: none` |
| The behaviour is functional but **no criterion covers it** | **Not a bug.** Stop and report — see below |

### The third row is the one that matters

A functional problem that no criterion describes is not a defect: it is **behaviour nobody ever
specified**. Implementing it as a bugfix puts code in the system with no criterion behind it —
invisible to test coverage, invisible to review's traceability matrix, and invisible to every future
specification change.

Report it and stop. It belongs to the analyst as new specification work:

```
This is not a bug: no criterion in Plan/ describes the behaviour you are asking for.
Requested: [what the user described]
Closest existing specification: [story-slug — or "none"]
This is new behaviour and needs the analyst (Phase 3 for a new story, Phase 4 to change
an existing criterion). Stopping.
```

On a project whose specification does not cover the affected area at all, this outcome is expected,
not a malfunction — there is nothing to attribute against yet.

### Why a functional bug carries the criterion

A bug is the **third surface of a criterion that already exists**: validation governs what comes in,
reconciliation governs what is already stored, and a bugfix repairs what was built wrong. The rule
itself never changed.

Declaring the criterion is what keeps the work inside the change machinery. If that criterion is
modified or removed later, the bug's tasks go `stale` or `obsolete` with every other task that
implements it. Tasks carrying `Implements: none` sit outside that machinery permanently, and nothing
ever points at them again.

A refactor never carries a criterion: it changes no observable behaviour, so there is nothing for it
to implement or to violate.

---

## `BUG.md` format

```markdown
# stock-count-drifts-after-refund: Stock count drifts after a refund

**Work Item Type:** bug
**Implements:** stock-reflects-every-completed-refund
**Story:** inventory-management / adjust-stock-on-refund
**Status:** pending

## Observed behaviour

After a refund is completed, the stock count stays at its pre-refund value until the next
manual recount.

## Impact

Stock reports understate availability, and reorder decisions are made on wrong numbers.
```

| Field | Rule |
|---|---|
| Title line | `# <bug-slug>: <one-line description>` — the slug is the ID and the folder name |
| `**Work Item Type:**` | Always `bug` |
| `**Implements:**` | The criterion slug, or `none` for a non-functional bug. Never more than the criteria actually violated |
| `**Story:**` | `<feature-slug> / <story-slug>` — **required when `Implements:` names a criterion**, omitted when it reads `none`. This is how a reader resolves the criterion, which lives in that `STORY.md` |
| `**Status:**` | The work item's own status — see "Closing" below |

### The two shapes, and the invariant between them

**Exactly one of these is true of any `BUG.md`:**

- `Implements:` names a criterion → the required behaviour is that criterion's statement, read from
  the story. **The `BUG.md` never restates it.** Copying it produces a second version of the rule
  that drifts, and the drift is invisible.
- `Implements: none` → no criterion governs this, so the `BUG.md` **must** carry an
  `## Expected behaviour` section stating what the system should do instead. There is nowhere else
  that could live.

A `BUG.md` with both, or with neither, is malformed.

```markdown
# checkout-times-out-under-load: Checkout times out under concurrent load

**Work Item Type:** bug
**Implements:** none
**Status:** pending

## Observed behaviour

With more than ~50 concurrent checkouts the request times out before completing.

## Expected behaviour

Checkout completes within its normal response time under the concurrency the system is
expected to carry.
```

`## Observed behaviour` is always required. It is the only place the current wrong behaviour is
recorded, and no criterion, story or task contains it.

---

## `REFACTOR.md` format

```markdown
# extract-pricing-rules: Pricing rules are duplicated across three call sites

**Work Item Type:** refactor
**Implements:** none
**Status:** pending

## Current state

The same pricing calculation is written out separately in the order, quote and invoice
paths, and the three have already drifted.

## Goal

One place computes a price, and the three paths use it.
```

| Field | Rule |
|---|---|
| `**Work Item Type:**` | Always `refactor` |
| `**Implements:**` | Always `none`. A refactor changes no observable behaviour, so there is no criterion to implement |
| `**Status:**` | See "Closing" below |

**Scope: code quality and performance only.** A refactor never changes what the system does. If the
work would change observable behaviour, it is not a refactor — it is a change to the specification
(analyst Phase 4) or a bug.

**How a refactor is verified: the existing test suite stays green.** That is the whole acceptance
condition, together with the stated goal. Do not write a criterion for a refactor, and do not add
scenarios to a story because of one.

---

## Identifier rules

Bug and refactor slugs follow the same rules as every other work item ID: a descriptive kebab-case
slug, no numbers, **globally unique across the whole `Plan/` tree**. `stock-count-drifts-after-refund`,
not `BUG-001`. A collision means the name is too vague — make it more precise, never add a suffix.

---

## `Plan/INDEX.md`

A bug or refactor work item gets a row in the matching section, replacing the "No bugs planned yet"
placeholder text on first use:

```markdown
## Bugs

| ID | Title | Implements | Status | File |
|---|---|---|---|---|
| stock-count-drifts-after-refund | Stock count drifts after a refund | stock-reflects-every-completed-refund | pending | Plan/Bugs/stock-count-drifts-after-refund/BUG.md |

## Refactors

| ID | Title | Implements | Status | File |
|---|---|---|---|---|
| extract-pricing-rules | Pricing rules duplicated across three call sites | none | pending | Plan/Refactors/extract-pricing-rules/REFACTOR.md |
```

Its tasks go in the normal `## Task Index` table with every other task, with
`Work Item Type: bug | refactor` and `Work Item ID` set to the work item slug.

---

## Tasks under a bug or refactor

Tasks live in category folders under the work item, exactly as user-story tasks live under their
story:

```text
Plan/Bugs/stock-count-drifts-after-refund/
├── BUG.md
├── Backend/
│   └── correct-stock-adjustment-on-refund.md
└── Testing/
    └── verify-stock-after-refund.md
```

**A task inherits the work item's `Implements:`.** If the `BUG.md` declares a criterion, so do the
tasks that implement it — that is where `stale` and `obsolete` are applied, so a criterion recorded
only on the `BUG.md` would never reach the lifecycle. If the `BUG.md` reads `none`, its tasks read
`none` and state their rules inline.

**Resolving a criterion from a bug task:** the criterion lives in the `STORY.md` named by the
`**Story:**` field of the task's `BUG.md`, not under the bug's own folder. Read the `BUG.md` first —
implementation agents already do, as the parent work item source — and resolve from there. If
`Implements:` names a criterion and the `BUG.md` has no `**Story:**` field, the artifact is
malformed: stop and report.

---

## Closing a bug or refactor work item

The work item carries its own `**Status:**`, in the artifact and in its `Plan/INDEX.md` row. It
starts at `pending`, written by `temper-tasks` at creation, and **the orchestrator owns every
transition after that** — the same division that governs task status, where an implementation agent
never sets `done`.

An implementation agent working a task under a bug or refactor updates **its own task's status and
nothing else**. It does not touch the work item's row.

| Work item status | When the orchestrator sets it |
|---|---|
| `in-progress` | The first of its tasks starts |
| `done` | Every one of its tasks is `done` and the user approved the result |

A **bug** is finished when every task is `done` and the criterion it declares is satisfied — the same
bar as any other task implementing that criterion, and nothing extra: the criterion already carries
its scenarios in the story.

A **refactor** is finished when every task is `done`, its stated goal is met, and the existing test
suite still passes.

---

## Absolute rules

- **NEVER decide between direct action and a work item yourself** — the user chooses, always.
- **NEVER create a bug or refactor artifact for a request the user asked to handle directly.**
- **NEVER treat a functional problem with no matching criterion as a bug** — stop and report it as
  new specification work for the analyst.
- **NEVER give a refactor a criterion**, and never add scenarios to a story because of one.
- **NEVER let a refactor change observable behaviour** — that is a specification change, not a refactor.
- **ALWAYS declare the violated criterion in a functional bug** — on the `BUG.md` and on its tasks.
  A criterion recorded only on the work item never reaches the task lifecycle.
- **NEVER restate a criterion's text** in a `BUG.md` or in its tasks — reference it by slug.
- **ALWAYS write `## Expected behaviour`** when `Implements:` reads `none`, and **never** when it
  names a criterion.
- **ALWAYS write `## Observed behaviour`** in a `BUG.md` — it exists nowhere else.
- **ALWAYS include the `Story:` field** when a `BUG.md` names a criterion; without it the criterion
  cannot be resolved.
- **NEVER put a number in a bug or refactor slug** — a collision means the name is too vague.
- **NEVER mark a work item `done`** — the orchestrator does that on user approval.
