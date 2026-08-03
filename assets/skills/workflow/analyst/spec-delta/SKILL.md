---
name: spec-delta
description: >
  Spec change proposal skill for TemperAI. Use when the user asks to change something that
  already exists in Plan/ — modify a criterion, add or remove a user story, add or remove a
  Feature. Produces a DELTA.md next to each affected artifact, asks what happens to data that
  already exists, registers the change in Plan/INDEX.md, and stops for approval. Loaded by
  temper-analyst in phase-4-change-proposal.
  It proposes only — applying the delta belongs to workflow/analyst/spec-delta-apply.
---

# Spec Delta — TemperAI Standards

## Scope

This skill produces a **change proposal** against a specification that already exists: one
`DELTA.md` per affected artifact, registered in `Plan/INDEX.md`, stopping for approval.

It expresses *what changes*. It does not rewrite the target artifact and it does not apply
anything — application is `workflow/analyst/spec-delta-apply`, in a later turn.

The criterion format is defined in `workflow/criterion-format`. Load it — every criterion written
here follows it exactly.

---

## 🚨 NON-NEGOTIABLE RULES

1. **NEVER modify `STORY.md`, `FEATURE.md`, `Plan/INDEX.md` story rows, or any task file.** This
   phase writes `DELTA.md` files and one `## Pending changes` section. Nothing else.
2. **NEVER apply the delta.** Application happens in a later turn, after the user approves, using
   `workflow/analyst/spec-delta-apply`.
3. **NEVER invent the target.** If you cannot resolve which artifact the request refers to, ask.
4. **NEVER write a delta against an artifact that another pending change already targets.** Stop and
   ask which one wins — see Phase B.
5. **NEVER write a `MODIFIED` or `REMOVED` entry for a criterion that does not exist** — verify
   first.
6. **NEVER author the affected-tasks table by hand** — it is derived from `Implements:` fields.
7. **NEVER decide on your own what happens to data that already exists** — ask the user (Phase F).
8. **NEVER stop short of the approval report** — the change is not proposed until the user sees it.
9. **NEVER propose adding or removing a user story, or removing a Feature, without the matching PRD
   §4 delta in the same change** — the PRD always holds the complete definition of the product.
10. **NEVER add a Feature by delta.** A new Feature area is Phase 1.2 work (PRD delta with
    elicitation), then incremental Phase 2 — stop and report the routing instead of writing one.

---

## When this skill applies

The request targets something that **already exists** in `Plan/`. If the artifact does not exist
yet, this is generation, not change — use `spec-generator` or `feature-decomposition` instead.

---

## Workflow — execute in strict order

### Phase A — Name the change

Give the change a **descriptive kebab-case slug**, following the identifier rules in
`workflow/criterion-format`: business language, no numbers, no numeric suffixes.
`product-discounts`, not `change-1`.

The slug must be unique among the changes currently listed in `Plan/INDEX.md § Pending changes`
**and among the applied changes recorded in `Plan/CHANGELOG.md`**, if that file exists. A reused
slug makes every historical reference to the original ambiguous — the `HISTORY.md` entries that
carry its rationale and any `Obsolete since: · [slug]` block still awaiting a user decision. The
changelog is one line per change; checking it costs one short read.

### Phase B — Locate every target

Read `Plan/INDEX.md` and resolve exactly which artifacts the request touches. For each one, read the
artifact itself — never work from the index alone.

If the request is ambiguous about scope ("change the product name rules" when three stories mention
product names), **list what you found and ask** before writing anything.

#### One pending change per target

> **An artifact may be the target of at most one pending change at a time.**

Before writing, check every target against the `Delta` paths already listed in
`Plan/INDEX.md § Pending changes`. If any target is already claimed by another change, **stop and
ask** — do not write a second delta against it:

```
⚠️ Target already has a change in flight

  inventory-management / register-new-product
  is already the target of: product-discounts (proposed, not yet approved)

Two proposals against the same artifact cannot both be applied: the second was
written against a version the first will replace.

Options:
  • Fold this request into product-discounts
  • Approve or discard product-discounts first, then propose this one
```

**Why this is a rule and not a warning.** `MODIFIED` carries the complete new criterion and replaces
the block wholesale — that is what makes application mechanical. It also means that if two changes
modify the same criterion, applying the second **silently discards the first**, and the pre-flight
check in `spec-delta-apply` cannot see it: the slug still exists, so every check passes. The conflict
is invisible after the fact, so it has to be prevented before the fact.

The cost is nil in practice: a proposal is approved in the same session it is written, so a pending
change lives for minutes. The case this protects is the one where a user walks away mid-gate and
comes back with a different request.

### Phase C — Choose the level of each delta

The delta lives at the level of the artifact **whose children change**:

| What changes | Where the delta goes |
|---|---|
| Criteria of a user story | `Plan/Features/<feature>/User-Stories/<story>/Changes/DELTA.md` |
| User stories of a Feature (added, removed, moved) | `Plan/Features/<feature>/Changes/DELTA.md` |
| Features of the project (**removed only** — see below) | `Plan/Changes/DELTA.md` |
| Capabilities of the PRD §4 | `Docs/Functional-Analysis/Changes/DELTA.md` |

**A new Feature is never a delta.** A Feature is several capabilities at once, and that needs real
elicitation — gaps, roles, contradictions — which is Phase 1 machinery, not a mechanical proposal.
If the request is a whole new Feature area, stop and report it as Phase 1.2 work (PRD delta first,
then incremental Phase 2). Removing a Feature stays here.

**The PRD moves with the specification — always, in the same change.** PRD §4 is the authoritative
capability list, and a user story exists because a §4 capability does. So:

| The change | The PRD delta it must include |
|---|---|
| Adds a user story | `ADDED` capability in §4 |
| Removes a user story | `REMOVED` capability from §4 |
| Removes a Feature | `REMOVED` capabilities from §4 — every one the Feature owned |
| Only touches criteria inside existing stories | none — behaviour detail lives below §4 granularity |

A delta that adds or removes a story, or removes a Feature, **without its PRD delta in the same
change, is invalid.** A PRD that no longer lists what the specification builds — or still lists
what it no longer builds — breaks every downstream scope validation (`spec-generator` and
`temper-tasks` both check against §4) and violates the rule that the PRD holds the complete
definition of the product.

One change may produce several `DELTA.md` files at different levels. That is expected — they are
bound together by the change slug, registered as one entry (Phase G) and approved as one unit.

Create the `Changes/` folder only where a delta actually goes. It must not exist anywhere else.

### Phase D — Write each `DELTA.md`

```markdown
# Delta: [change-slug]

**Change:** [change-slug]
**Target:** [feature-slug] / [story-slug]
**Status:** proposed

---

## ADDED Criteria

### Criterion: [new-criterion-slug]

[Statement.]

- [ ] **Happy** — Given …, when …, then …

## MODIFIED Criteria

### Criterion: [existing-criterion-slug]

[The complete new statement.]

- [ ] **Error** — Given …, when …, then …

> **Was:** [what the criterion said before, in one line]
> **Why:** [the business reason for the change]

## REMOVED Criteria

### Criterion: [existing-criterion-slug]

> **Why:** [the business reason for removing it]

---

## Affected tasks

_Derived from `Implements:`. Never authored by hand. One row per task, listing every criterion of
that task the change touches._

| Task | Criteria affected | Status |
|---|---|---|
| [task-slug] | modified `[criterion-slug]`, removed `[criterion-slug]` | done → **stale** |
| [task-slug] | removed `[criterion-slug]` (all of them) | done → **obsolete** |

## Reconciliation

_What happens to things that already exist. Becomes a task implementing the same criterion._

### `[criterion-slug]`

[What already exists that violates the criterion, and what the user decided to do about it.]
```

The `## Reconciliation` section is filled in Phase F, after the user answers. Omit it when nothing
needs reconciling.

**Rules for each section:**

- Omit any of `ADDED` / `MODIFIED` / `REMOVED` that has no entries. Never leave an empty heading.
- **`MODIFIED` carries the complete new criterion**, not a patch and not just the changed line. The
  header slug is the match key; the block replaces the old one wholesale. This is what makes
  application mechanical instead of interpretive.
- **`REMOVED` carries only the header and the `Why:`** — no statement, no scenarios.
- **`> Was:` and `> Why:` are required on every `MODIFIED` and `REMOVED`.** They are the only part
  of the delta that survives it: `spec-delta-apply` copies them into `HISTORY.md` before deleting
  this file. A delta without them destroys the reason the change was made.
- For a delta at Feature level, replace the criteria sections with `ADDED` / `REMOVED User Stories`,
  keeping the same `Why:` requirement. **An `ADDED` user story carries the complete story** — its
  slug, title, the §4 capability line it delivers, and every criterion block in full — for the same
  reason `MODIFIED` carries the complete criterion: application must be mechanical, and Phase 5
  creates the `STORY.md` from nothing but this delta. Its tasks are created by `temper-tasks` after
  application, like any `ADDED` criterion's. A `REMOVED` user story carries only the slug and the
  `Why:`.
- For the PRD delta (`Docs/Functional-Analysis/Changes/DELTA.md`), the sections are `ADDED` /
  `MODIFIED` / `REMOVED Capabilities`. Each entry is the §4 capability line, verbatim as it will
  read (or read, for removals). `Was:` and `Why:` are required on `MODIFIED` and `REMOVED` exactly
  as for criteria.

**Before writing, verify against the target artifact:**

| Section | Must hold |
|---|---|
| `ADDED` | The slug does **not** already exist in the target |
| `MODIFIED` | The slug **does** exist in the target |
| `REMOVED` | The slug **does** exist in the target |

If a check fails, stop and report. A delta that cannot be applied is worse than no delta.

### Phase E — Derive the affected tasks

Never guess this table.

1. From `Plan/INDEX.md`, collect every task belonging to the target story.
2. Open each task file and read its `Implements:` field.
3. A task is affected when its `Implements:` names any criterion in `MODIFIED` or `REMOVED`.
4. For each affected task, sort its slugs into **removed**, **modified** and **untouched** — that
   split is what decides its new status, and what the affected-tasks table must reflect.

**Resolve each task once, from all of its criteria together** — not once per criterion. A task
implements several, and a change usually touches only some of them:

| The task's criteria | Task status now | Result |
|---|---|---|
| **All** of them removed | `done` / `pending-review` | → `obsolete` — nothing it implements is still required |
| Some removed and/or modified, **at least one survives** | `done` / `pending-review` / `in-progress` | → `stale` — part reworked, part removed, the rest untouched |
| Any combination | `pending` | *(none)* — no code exists yet; handled silently at application time |

> **`obsolete` only when the task has nothing left to do.** A task implementing three criteria where
> one was removed is still needed for the other two: that is `stale`. Reporting it as `obsolete`
> would tell the user to decide about deleting code that is still required.

List only tasks that change status.

`ADDED` criteria produce no rows: their tasks do not exist yet and are created by `temper-tasks`
after application.

### Phase F — Ask what happens to what already exists

Criteria describe the **end state**. They never describe the transition into it — and a project that
is already running contains things created under the rule that is about to change.

For every `ADDED` and `MODIFIED` criterion, ask one question:

> **Can something that already exists violate this criterion once it takes effect?**

Skip the question entirely when the project has no completed tasks — nothing has been built, so
nothing can be in violation. Otherwise answer it per criterion:

| Criterion | Example | Can existing data violate it? |
|---|---|---|
| `MODIFIED` — name unique per category → unique system-wide | Two products named "Widget" in different categories | **Yes** — they were legitimate, now they are not |
| `ADDED` — every product must have a category | A thousand products created before the rule | **Yes** — none of them has one |
| `ADDED` — the user can export the catalogue | A capability nobody had before | No — new behaviour, nothing pre-dates it |

**When the answer is yes, it is a question for the user, not a decision for you.** What happens to the
two "Widget" products is a business call — rename one, merge them, block editing until someone
resolves it, or accept them as a historical exception. Surface it and wait; never pick an answer.

`REMOVED` criteria are **not** part of this. There is no criterion left to satisfy, and the code that
implemented it is already surfaced as an `obsolete` task carrying what it used to do. That is where
"what about the orders that already carry a discount?" gets asked.

Record what the user decided in the `DELTA.md`:

```markdown
## Reconciliation

_What happens to things that already exist. Becomes a task implementing the same criterion._

### `product-name-must-be-unique`

Two products currently share a name across categories. The older one keeps the name; the newer one
gets the category appended, and the owner is notified.
```

**No new criterion is created for this.** The requirement did not change — the criterion already
says what must be true. Reconciliation is the *other surface* of that same requirement: the
criterion governs what comes in from now on, reconciliation governs what is already there. So the
task that does it declares `Implements: product-name-must-be-unique`, exactly like the task that
validates new input.

That is what keeps it from dangling. If the criterion changes again later, this task goes `stale`
along with every other task that implements it — automatically, by the mechanism that already
exists. A reconciliation task with `Implements: none` would sit outside the change system forever,
which is the failure this whole design exists to prevent.

Omit the section entirely when nothing needs reconciling.

### Phase G — Register the change in `Plan/INDEX.md`

Add the change to a `## Pending changes` section, creating the section if it does not exist. Place
it directly after `## Features`. **Change nothing else in `INDEX.md`.**

```markdown
## Pending changes

### [change-slug]

[One sentence: what this change does, in business language.]

| Delta | Target |
|---|---|
| Plan/Features/[feature]/User-Stories/[story]/Changes/DELTA.md | criteria |
| Plan/Features/[feature]/Changes/DELTA.md | stories |

Settles spec debt: [the entry line from § Spec debt, verbatim — omit this line when the change
settles none]
```

This section is the registry of work in flight. `spec-delta-apply` deletes it on approval.

**When the change reconciles a `§ Spec debt` entry** — the user asked to reconcile it, or a
target's behaviour is what an entry records — quote that entry verbatim in `Settles spec debt:`.
That line is how `spec-delta-apply` knows to clear the entry when the change applies. Do not
delete the entry yourself — proposing settles nothing.

### Phase H — Self-verification, then the approval report

Before reporting, re-read what you wrote and confirm:

1. Every `MODIFIED` and `REMOVED` slug exists in its target artifact.
2. No `ADDED` slug already exists in its target artifact.
3. Every criterion you wrote follows `workflow/criterion-format` — header, statement, at least one
   labelled scenario.
4. Every `MODIFIED` and `REMOVED` entry has both `Was:` and `Why:`.
5. Every `ADDED` and `MODIFIED` criterion was asked the reconciliation question (Phase F), and every
   `## Reconciliation` entry records an answer the **user** gave.
6. Every `DELTA.md` listed in `INDEX.md § Pending changes` exists on disk, and every `DELTA.md` on
   disk is listed.
7. No `STORY.md`, `FEATURE.md` or task file was modified.

Fix anything that fails before reporting. Never report a proposal you know is inconsistent.

Then emit the report and **stop**:

```
📋 Change proposal — [change-slug]

[One sentence describing the change.]

Targets ([N]):
  [feature-slug] / [story-slug]
    ➕ Added:    [criterion-slug]
    ✏️ Modified: [criterion-slug] — [what changes, one line]
    ➖ Removed:  [criterion-slug] — [why, one line]

Affected tasks ([N]):
  [task-slug]     done → stale     (modified [criterion-slug]; [N] other criteria unchanged)
  [task-slug]     done → obsolete  (implemented only [criterion-slug], now removed)

Existing data to reconcile ([N]):
  [criterion-slug] — [what already exists that violates it, and what was decided]

Files written: [N] DELTA.md · registered in Plan/INDEX.md

Nothing has been applied yet. Reply "approve" to apply this change to the
specification and its tasks, or tell me what to adjust.
```

Omit any block with no entries — never leave an empty heading with a `(0)`.

**Never hide the reconciliation block to make a change look cheaper.** Forty products that need a
name resolved is part of what the user is approving; a gate that shows only the criteria is showing
half the decision.

If the user requests changes: rewrite the affected `DELTA.md`, re-run Phase H, and re-emit the
report. Repeat until approved. **Never apply anything from this skill.**

---

## Absolute rules

- **NEVER apply a delta** — that is `workflow/analyst/spec-delta-apply`, in a later turn.
- **NEVER modify `STORY.md`, `FEATURE.md`, task files, or `INDEX.md` beyond the `## Pending changes` section.**
- **NEVER target an artifact that another pending change already targets** — one change in flight per artifact, always.
- **ALWAYS verify that `MODIFIED` and `REMOVED` slugs exist, and that `ADDED` slugs do not**, before writing.
- **ALWAYS write the complete new criterion in `MODIFIED`** — never a patch, never only the changed line.
- **ALWAYS include `Was:` and `Why:`** on every `MODIFIED` and `REMOVED` — they are the only part that outlives the delta.
- **ALWAYS derive the affected-tasks table from `Implements:`** by opening the task files — never from memory, never by inference from task names.
- **ALWAYS ask the reconciliation question for every `ADDED` and `MODIFIED` criterion** on a project that has completed tasks, and **always show the answer at the gate** — it is part of the cost being approved.
- **NEVER create a criterion for reconciliation work.** The requirement did not change; the task declares the criterion that already exists.
- **ALWAYS create `Changes/` only where a delta is actually written.**
- **ALWAYS stop after the approval report.** Proposing and applying are never the same turn.
- **NEVER leave an empty `ADDED` / `MODIFIED` / `REMOVED` heading.**
