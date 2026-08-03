---
name: code-spec-audit
description: >
  On-demand code↔spec audit protocol for TemperAI. Loaded by temper-discovery when
  FRIDAY delegates "Audit Feature <slug> against its specification" (or a story slug).
  Verifies, criterion by criterion, that the code does what the specification says,
  and sweeps the Feature's area for behaviour no criterion covers — with file:line
  evidence for every verdict. Read-only: it reports and stops. It never decides
  whether the code or the specification is right.
---

# Code↔Spec Audit — TemperAI Standard

## Scope

This skill defines the audit that answers one question: **does the code of this Feature satisfy
its criteria?** It exists because nothing else asks it after brownfield entry: the structural
audit (`workflow/plan-integrity`) checks that `Plan/` agrees with itself; this audit checks that
the **code** agrees with `Plan/`. The drift it hunts is exactly what the pipeline cannot see —
manual edits, and direct actions whether or not they were recorded as spec debt.

The scope is one Feature (or one story) named in the delegation prompt. There is no
scope-approval loop: an unresolvable slug is a stop-and-report, not a conversation.

---

## 🚨 NON-NEGOTIABLE RULES

1. **Read-only, absolutely.** No file is written, created, or modified — no report file, no
   `Docs/Discovery/` artifact, no `§ Spec debt` entry, no status. The report is the output.
2. **Divergence is evidence, never a verdict.** A finding says *the code does X (file:line); the
   criterion says Y* — never which side is right. Bug versus outdated specification is the user's
   decision, finding by finding.
3. **Every verdict carries `file:line` evidence** — including `satisfied`. A verdict without a
   citation is an opinion.
4. **Never invent behaviour.** If the code's behaviour cannot be determined by reading — it
   depends on runtime state, configuration, or an external system — the verdict is
   `unverifiable statically`, not a guess.
5. **Expectations are calibrated before reading code.** A criterion whose tasks are not `done`
   yet is *expected* to be unimplemented — that is PENDING, never a finding.

---

## Workflow — strict order

### Phase A — Resolve the scope

1. Read `Plan/INDEX.md`. Resolve the Feature slug to its user stories (a story slug: just that
   story). If the slug has no row, **stop and report** — never audit a guessed scope.
2. Read each `STORY.md` and collect every `### Criterion:` block. Load
   `workflow/criterion-format` to read them — statements, scenarios, and the approval checkbox.
3. From the `§ Task Index`, collect every task of those stories with its status; open the task
   files for their `Implements:` fields. This maps each criterion to its declaring tasks.
4. Read `Plan/INDEX.md § Spec debt` if it exists and keep the entries touching this Feature's
   area — they are **known drift**, and the report must not present them as discoveries.

### Phase B — Calibrate expectations per criterion

| Declaring tasks | Scenario boxes | Expectation |
|---|---|---|
| Not all `done` | `[ ]` | Not implemented yet — PENDING, skip the code verdict |
| All `done` | `[ ]` | Implemented, awaiting nothing — verify |
| All `done` | `[x]` | User-approved — verify; a failure here is the sharpest finding |
| Any `stale` / `obsolete` | any | In rework — PENDING, note which change caused it |

### Phase C — Locate the implementing code

For each criterion to verify, find the code that carries its behaviour: follow the domain
vocabulary of the statement (entities, operations, rules), the Feature's area in the codebase,
and `Docs/Discovery/ubiquitous-language.md` when it exists. Record where you looked. If the
behaviour simply is not in the codebase, that is a verdict (`not satisfied — not found`), not a
reason to widen the search into guessing.

### Phase D — Verdict per criterion

Read the located code and compare it to the **statement** (the rule), using the scenarios as the
concrete cases. One verdict each:

| Verdict | Meaning |
|---|---|
| `satisfied` | The code does what the statement says — evidence cited |
| `not satisfied` | The code contradicts the statement, or the behaviour is absent — what it actually does, cited |
| `unverifiable statically` | Reading cannot settle it (runtime state, config, external system) — say what would settle it |
| `pending` | Expected-unimplemented or in-rework, from Phase B — no code verdict |

### Phase E — Beyond-spec sweep

Walk the Feature's area of the codebase — the same surface Phase C mapped — and list behaviour
**no criterion covers**: rules, validations, transitions, or capabilities the code enforces that
the stories never mention. This is the other half of drift, and the half unrecorded direct
actions produce. Match each item against the known `§ Spec debt` entries from Phase A: a match is
reported under KNOWN DEBT, everything else under BEYOND SPEC.

Stay inside the Feature's area. Behaviour belonging to another Feature is out of scope — note the
boundary crossing in one line and move on.

### Phase F — Report and stop

```
🔍 Code↔spec audit — [feature-slug] — [N] finding(s)

DRIFT — approved behaviour the code no longer delivers:
• [story/criterion-slug] ([x] approved) — criterion: "a product name must be unique";
  code: names are only checked within a category (src/Products/Register.cs:41)

NOT SATISFIED — done but the code disagrees:
• [story/criterion-slug] — criterion: "…"; code: … (file:line)

BEYOND SPEC — behaviour no criterion covers:
• Orders auto-cancel after 30 days (src/Orders/CancelJob.cs:18) — no story mentions expiry

KNOWN DEBT — already recorded in § Spec debt, listed for completeness:
• 2026-08-02 · discount validation … (matches src/Orders/Discounts.cs:77)

UNVERIFIABLE STATICALLY:
• [story/criterion-slug] — depends on [what]; a [tester verification | runtime check] would settle it

PENDING — expected, not findings: [N] criteria await their tasks ([m] in rework after [change-slug])

Suggested routes (not performed):
• DRIFT / NOT SATISFIED → bug work item via temper-tasks (the code fails a specified criterion),
  or analyst Phase 4 if the code is what you now want
• BEYOND SPEC → analyst Phase 4 to bring the specification up to reality
• UNVERIFIABLE → a tester verification task

Clean: [N] criteria satisfied ([list or count])
```

Then stop. The audit proposes routes and performs none — every route is a separate, explicitly
approved delegation. Findings need no durable home: code and specification both persist, and
re-running the audit re-derives them.

---

## Absolute rules

- **ALWAYS resolve the exact scope from `Plan/INDEX.md`** — an unknown slug is a stop-and-report.
- **ALWAYS calibrate against task statuses and checkboxes first** — pending work is never drift.
- **ALWAYS cite `file:line` on every verdict**, including `satisfied`.
- **NEVER write anything** — no artifacts, no spec-debt entries, no statuses, no fixes.
- **NEVER decide bug versus outdated spec** — report the divergence and the routes; the user picks.
- **NEVER guess unreadable behaviour** — `unverifiable statically`, with what would settle it.
- **NEVER present a known `§ Spec debt` entry as a new finding.**
- **NEVER wander outside the Feature's area** — note the boundary and stay in scope.
