---
name: plan-integrity
description: >
  Canonical integrity checklist for the Plan/ tree, and the two read-time checks built on it.
  Load it in three moments: FRIDAY loads it whenever it reads Plan/INDEX.md and runs the
  Level 1 INDEX check on that same read — silent when clean, announced only on findings;
  temper-tasks loads it in Phase 6 to self-verify what it just wrote; and temper-tasks loads
  it again when FRIDAY delegates a full Plan/ integrity audit (Level 2, read-only report).
  Detects what the pipeline never writes but reality produces: manual edits, bad merges,
  sync conflicts, dead sessions, and statuses stuck without the event that unblocks them.
---

# Plan Integrity — TemperAI Standard

## Scope

This skill is the single source of truth for **what a healthy `Plan/` tree looks like**. Every
writer in the pipeline already validates what it writes; this skill exists because nothing in the
pipeline validates what it *reads*, and the states that break `Plan/` are exactly the ones no agent
writes: a `STORY.md` edited by hand, a task file lost to a bad merge or a sync conflict, a session
that died mid-task, a decision the user was asked once and never again.

It defines one canonical checklist and two read-time checks built on it:

| Level | Who runs it | Cost | When |
|---|---|---|---|
| **Level 1 — INDEX check** | FRIDAY | Free — no reads beyond what FRIDAY already has open | Every time FRIDAY reads `Plan/INDEX.md` for any reason |
| **Level 2 — full audit** | `temper-tasks`, delegated by FRIDAY with user approval | A specialist session | On signals, and before each Feature's first implementation task |

The checklist also runs at **write time**: `temper-tasks` Phase 6 verifies what it just generated
against it before reporting completion. Two checks carry different expectations at write time —
see "Dual semantics" below.

---

## 🚨 NON-NEGOTIABLE RULES

1. **Detection never fixes.** Level 1 announces and proposes; Level 2 reports and stops. Repairs
   are separate, explicitly approved work — never a side effect of noticing.
2. **Level 1 reads nothing beyond `Plan/INDEX.md` and `.temper/friday-state.json`.** If a finding
   needs a task file opened to classify it, that is what the Level 2 offer is for.
3. **Silent when clean.** A Level 1 pass with no findings produces no output at all — no
   "integrity check passed" line, nothing.
4. **A Level 2 audit is read-only.** It changes no file, renames nothing, and deletes nothing —
   even when the fix looks obvious.
5. **Pending work is not a violation.** A legitimate `§ Pending reconciliation` entry, a `stale`
   task queued for rework, a `pending-review` awaiting the user — these are reported as pending,
   never as breakage. The audit distinguishes broken from waiting.

---

## Level 1 — INDEX check (FRIDAY)

Runs on the same read, every time FRIDAY opens `Plan/INDEX.md` — resuming a workflow, preparing a
delegation, answering a status question. It is not a separate step and never a reason to open the
file when nothing else requires it.

### Checks

**Referential — from the INDEX alone:**

- **L1** No ID appears twice anywhere in the INDEX — across the Task Index and every work-item
  section. A duplicate slug is ambiguous identity: every reference to it points at two things.
- **L2** Every `Dependencies` entry names an ID that has a row.
- **L3** No malformed row — a task row missing its `Location`, `Agent`, or `Status` value.

**Stuck statuses — cross-checked against `.temper/friday-state.json` (already loaded per
`friday-state-schema`):**

- **L4** A task `in-progress` with no matching active work in state is a dead session. Its
  dependents will never pass readiness until it is resolved.
- **L5** A task `pending-review` that state does not track as awaiting approval is a forgotten
  review.
- **L6** An `obsolete` task is a decision the user was asked once, when the change was applied.
  If it is still there while new work is being delegated, re-surface it — per the obsolete-task
  format in `workflow/friday/implementation-delegation`, quoting what it implemented.
- **L7** A `stale` task sitting while newer tasks of the same Feature get delegated is rework
  being overtaken. Remind — the user may still choose the order, but not by omission.

### On findings

Announce in one compact block, then propose the **smallest** next action and wait:

```
⚠️ Plan integrity — [N] finding(s) on Plan/INDEX.md

• [L4] create-product-entity is in-progress but no active work is tracked — likely a dead session
• [L6] apply-order-discount is obsolete since 2026-08-14 (product-discounts) — still awaiting your decision

Suggested next action: [recover the dead session | decide the obsolete task | run a full Plan/ audit]
```

The right proposal depends on the finding: a stuck status usually needs a recovery or a user
decision, not an audit; a duplicate ID or broken reference — something Level 1 cannot classify
further — is what the Level 2 offer is for. FRIDAY never edits `Plan/` to fix a finding.

---

## Level 2 — full audit (`temper-tasks`)

A full walk of the `Plan/` tree against the canonical checklist, producing a report and changing
nothing. FRIDAY delegates it with the prompt `Audit Plan/ integrity` — nothing more; the audit
always covers the whole tree.

### When FRIDAY offers it

- **On signal:**
  - a Level 1 finding it cannot classify from the INDEX alone;
  - an implementation agent stopped on a broken `Plan/` reference;
  - a recovery that touched `Plan/` just completed.
- **At the fixed point: before delegating the first implementation task of a Feature** — every
  task of that Feature still `pending`. This is the last cheap moment to catch a criterion no task
  covers. Offer, don't insist:

```
About to start implementation of [feature-slug]. Want a Plan/ integrity audit first?

• Audit first — temper-tasks walks the whole Plan/ tree and reports anything broken or uncovered.
• Proceed — start the first task now.
```

Declining is a complete answer. Do not re-offer for the same Feature unless a signal appears.

### The canonical checklist

This is the single list. `temper-tasks` Phase 6 runs it at write time over what it just wrote; the
audit runs it over the whole tree.

- **C1** No ID contains a number — not in `INDEX.md`, not in a file name, not in a
  `Dependencies:` or `Work Item ID:` line.
- **C2** Every `Location` in `INDEX.md` resolves to a file that exists on disk.
- **C3** Every `Dependencies:` entry — in `INDEX.md` and in each task file — names a slug that
  exists in `INDEX.md`, and the dependency graph has no cycle.
- **C4** Every `Work Item ID:` names a story, bug, or refactor slug that exists in `INDEX.md`.
- **C5** No slug is used twice anywhere in `Plan/` — and every task file on disk has its row in
  `INDEX.md`. An orphan file with no row is work no delegation will ever reach.
- **C6** Every slug in an `Implements:` field resolves to a `### Criterion:` header in the
  `STORY.md` of that task's `Work Item ID` (for a task under a functional bug: in the `STORY.md`
  named by the `**Story:**` field of its `BUG.md`, and that field is present). Load
  `workflow/criterion-format` to read them.
- **C7** Every criterion of every story appears in at least one task's `Implements:` — an
  unassigned criterion is behaviour nobody will build. More than one task per criterion is not a
  duplicate (new-input surface vs reconciliation surface).
- **C8** No task file contains a `Business Rules`, `Acceptance Criteria`, or
  `Related Plan Elements` section — that content belongs to the criteria.
- **C9** The `status:` field of every task file matches its `Status` column in `INDEX.md`.
- **C10** `§ Pending reconciliation` — see dual semantics below.
- **C11** `§ Pending changes` — every listed `DELTA.md` exists on disk, and every `Changes/`
  folder on disk belongs to a listed change. `Changes/` folders live under `Plan/` and under
  `Docs/Functional-Analysis/` (the PRD delta); both count. *(Audit only — `temper-tasks` does not
  write this section.)*
- **C12** Every `stale` or `obsolete` task carries its `Stale since:` / `Obsolete since:` block.
  A stale task without one is a change applied incompletely — the rework has no scope.
- **C13** PRD §4 and `Plan/` agree: every §4 capability is owned by exactly one Feature, and every
  user story delivers a capability §4 lists. A capability no Feature owns is scope nobody will
  build; a story the PRD does not cover means a change moved the specification without moving the
  PRD. *(Audit only.)*
- **C14** Scenario checkboxes agree with task statuses, both ways: every criterion whose scenarios
  are `[x]` has all of its declaring tasks `done`, and every criterion whose declaring tasks are
  all `done` has its scenarios `[x]`. A checked box with an unfinished task is a mark no approval
  produced; an unchecked box with everything `done` is an approval that never reached the story.
  *(Audit only.)*
- **C15** `§ Spec debt` — every entry has its date and its behaviour description, and no pending
  change's `Settles spec debt:` line names an entry that is absent from the section. Entries
  themselves are legitimate pending work, never breakage — report them under PENDING. *(Audit
  only.)*

### Dual semantics — write time vs audit time

| Check | Write time (Phase 6) | Audit time |
|---|---|---|
| **C10** | The section must be empty or gone — every entry became a task | An entry is legitimate pending work **unless** its task already exists (then it is a duplicate about to happen — report as broken) |
| **C11** | Not run | As stated |

Everything else means the same thing in both moments.

### The audit report

Group findings by what they cost, most severe first, each with its evidence and the smallest fix —
proposed, not performed:

```
🔍 Plan/ integrity audit — [N] finding(s)

BROKEN — an agent that touches this stops mid-session:
• [C3] verify-payment-rejection depends on create-payment-entity — no such row in INDEX.md
• [C6] Implements: order-total-includes-tax in apply-cart-rules — no such criterion in place-order/STORY.md

DRIFT — will mislead the next reader:
• [C9] create-product-entity is pending-review in its file, in-progress in INDEX.md

PENDING — legitimate work waiting on someone:
• [C10] § Pending reconciliation: 1 entry awaiting temper-tasks
• obsolete: apply-order-discount awaiting user decision (since 2026-08-14 · product-discounts)

Suggested fixes (not applied):
• [C3] restore or regenerate the missing task, or correct the dependency
• ...

Clean checks: C1, C2, C4, C5, C7, C8, C11, C12, C13, C14, C15
```

Then stop. Fixing anything — even a one-character status sync — is separate work the user
approves, delegated to the agent that owns the artifact.
