# Code↔spec audit — on-demand verification that the code satisfies its criteria

**Item 4 of the backlog** (gap G4 in `docs/sdd-comparison.md`, decided 2026-08-02).

## The gap

`temper-discovery` reconstructs the truth once, at brownfield entry. After that, nothing ever
compares the code against the criteria again — and the two sources of drift the pipeline cannot
see keep accumulating: manual edits, and direct actions (recorded as spec debt or not). The
structural audit (`plan-integrity` Level 2) checks that `Plan/` agrees with itself; nothing checks
that the **code** agrees with `Plan/`.

## The decision (user, 2026-08-02)

An **on-demand, read-only audit**, owned by **`temper-discovery` in a new mode**, covering **both
halves of drift**: criteria the code no longer satisfies, and behaviour in the Feature's area that
no criterion covers (beyond-spec — exactly what unrecorded direct actions and manual edits
produce).

Why discovery and not the tester: the work is reading domain code and citing `file:line` evidence
without inventing intent — discovery's exact discipline. The identity tension ("never report the
system as it should be") resolves cleanly: an audit finding is *"the code does X (evidence); the
criterion says Y"* — evidence of divergence, never a verdict on which side is right. Bug (code
wrong) versus outdated spec (code right) stays the user's call, finding by finding, exactly as
discovery's bug-vs-intention rule already demands.

## The circuit

1. **Trigger — on demand only.** The user asks; FRIDAY delegates `Audit Feature <feature-slug>
   against its specification` (a story slug also works). Mirror of `Audit Plan/ integrity`:
   one-shot session, no scope-approval loop — the scope is in the prompt.
2. **Protocol — new skill `workflow/code-spec-audit`**, loaded by discovery in this mode. Resolve
   Feature → stories → criteria; calibrate expectations from task statuses and scenario checkboxes
   (a criterion whose tasks are still `pending` is *expected* to be unimplemented — PENDING, not a
   finding; a `[x]`-approved criterion the code fails is the sharpest finding there is); locate
   the implementing code; verdict per criterion with evidence; sweep the area for beyond-spec
   behaviour, cross-checking `§ Spec debt` so known, recorded drift is listed as known — never as
   a new discovery.
3. **Report and stop — read-only.** No artifact is written: audit findings are re-derivable (code
   and spec both persist; re-running is cheap), unlike reconciliation entries or spec debt, which
   is why those get durable homes and this does not. Verdicts: satisfied / not satisfied /
   not implemented yet / unverifiable statically (needs runtime or tests) / beyond spec.
4. **Findings route through the existing circuits, per the user's call:** code wrong → bug work
   item (temper-tasks triage already has the case "specified by a criterion the code does not
   satisfy"); code right → analyst Phase 4 change; unverifiable → tester verification task.
   FRIDAY presents the report and the user picks — the audit itself proposes routes and performs
   none.

## Non-goals

- No scheduled or automatic runs — on demand only, the item's own framing.
- No fixes, no artifacts, no `Docs/Discovery/` output in this mode — report only.
- The audit never writes `§ Spec debt` — that section keeps its single writer (FRIDAY at
  direct-action close). Deferred findings simply get re-derived next run.
- No verdict on bug-vs-intention — divergence is evidence; the user decides direction.

## Files touched

- `assets/skills/workflow/code-spec-audit/SKILL.md` — new: the protocol and report format.
- `assets/agents/temper-discovery.agent.md` — the audit mode: trigger, branch, identity carve-out.
- `assets/skills/workflow/friday/discovery-communication/SKILL.md` — routing + prompt contract for
  the audit mode.
- `assets/agents/temper-friday.agent.md` — discovery routing-table row covers the audit.
- `assets/docs/skills-catalog.md` — new skill entry.
