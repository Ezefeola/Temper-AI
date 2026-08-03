# Scenario checkboxes — who marks them, and what `[x]` means

**Item 2 of the backlog** (sdd-comparison / openspec-comparison pass, 2026-08-02).

## The gap

Every scenario of every criterion is written as a checkbox (`- [ ] **Happy** — …`), but nothing in
the pipeline ever wrote a `[x]` and nothing ever read the checkbox state. The scenario *content*
has plenty of readers (implementers read statements, the tester derives tests from scenarios); the
checkbox *state* had neither writer nor reader — a classic orphan.

## The decision (user, 2026-08-02)

**`[x]` means "the user approved the work that implements this criterion", and FRIDAY writes it** —
in the same checkpoint where FRIDAY already writes `pending-review → done` on user approval.

Options considered and rejected:

- **Implementer marks on finishing a criterion** — the implementer's unit of completion is the
  task, not the criterion (marking would just mirror task status into the story); and it is
  self-certification, which the system already forbids for `done`.
- **Tester marks when the scenario's test passes** — a test passing is the tester's evidence, not
  the user's acceptance. The final OK belongs to the person driving the system, so the mark
  belongs to the agent that transcribes that OK: FRIDAY.
- **Remove the checkboxes** — cheapest, but the user chose to make them meaningful instead.

## Mechanics

### Writer — FRIDAY, checkpoint Step G

One criterion is routinely declared by several tasks (backend + testing at minimum; reconciliation
tasks too). Marking on the *first* approval would lie, so the rule is:

> A criterion is marked `[x]` when the user approves the **last** task declaring it — every task
> whose `Implements:` names the criterion is `done`.

At Step G, after setting `done`, FRIDAY:

1. Reads the closed task's `Implements:` — `none` means nothing to mark.
2. For each criterion, checks the sibling tasks of the same work item that declare it (their files,
   located via `Plan/INDEX.md` rows — the Task Index has no `Implements` column by design, and
   nothing grows in the INDEX for this).
3. If all are `done`, flips `- [ ]` to `- [x]` on that criterion's scenarios in the `STORY.md`
   where it lives. For a task under a functional bug, that story is named by the `**Story:**` field
   of the `BUG.md` (re-marking an already-checked box is a no-op — normal for bug rework).

This extends the first narrow exception in FRIDAY's contract (the approval write), not a new one:
same event, same trust model — the implementation agent still never certifies its own work.

### Reset — by construction, no new rule

`spec-delta-apply` replaces a `MODIFIED` criterion **block whole** with the delta's version, and
delta templates carry `- [ ]`. A changed criterion therefore returns to unapproved in the same
change application that marks its tasks `stale`. Nothing unmarks a checkbox in place, ever.

### Readers — wired so the state is not a new orphan

- **`friday-work-status`**: new row in the "where the truth lives" table — "how much of a story
  the user has approved" reads the story's checkboxes; the story file is opened only when the
  question targets it (context economy).
- **`plan-integrity` C14** *(audit only — needs files beyond INDEX+state, so never Level 1)*:
  checkboxes agree with task statuses in both directions. `[x]` with an unfinished declaring task
  is a mark no approval produced; all-`done` with `[ ]` is an approval that never reached the
  story.

### Semantics — single source of truth

`workflow/criterion-format` defines the checkbox meaning, since every consumer of criteria loads
it: `[ ]` = not yet user-approved, `[x]` = FRIDAY-transcribed user approval; the state is
read-only for everyone but FRIDAY at Step G.

## Non-goals

- No `Implements` column in `Plan/INDEX.md`.
- No unmarking path — an open functional bug does not uncheck the criterion it targets.
- No per-scenario granularity of approval — the user approves tasks; scenarios of a criterion are
  marked together.
- FRIDAY does not load `criterion-format` at the checkpoint — Step G's instruction is
  self-contained.

## Files touched

- `assets/skills/workflow/criterion-format/SKILL.md` — checkbox semantics + absolute rules.
- `assets/agents/temper-friday.agent.md` — exception wording (line ~34) + Step G.
- `assets/skills/workflow/friday/work-status/SKILL.md` — reader row.
- `assets/skills/workflow/plan-integrity/SKILL.md` — C14, audit-only.
- `assets/docs/skills-catalog.md` — criterion-format entry mentions the approval checkbox.
