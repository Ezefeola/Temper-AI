---
name: feature-decomposition
description: >
  Feature (functional module) decomposition skill for TemperAI. Use when converting
  an approved PRD into functional modules (Features) that group user stories. Loaded by
  temper-analyst during Phase 2 (Feature decomposition), between PRD approval (Phase 1)
  and user story generation (Phase 3). Produces a Feature Map proposal, then the
  Plan/Features/ scaffold with one FEATURE.md per module. Implementation-agnostic —
  no technical decisions.
---

# Feature Decomposition — TemperAI Standards

## Scope

This skill splits an approved PRD's functional scope into **Features** — coherent functional modules
of the system. A Feature is the unit a human would call "a module": inventory, ordering, billing,
user management. Each Feature later owns a set of user stories; each user story later owns tasks.

It produces the Feature Map proposal and, once approved, the `Plan/Features/` scaffold. It writes no
user stories (that is `spec-generator`), no tasks, and no code.

A Feature is a **functional** boundary, not a technical one. It usually maps closely to a bounded
context, but layers, services, databases and patterns are never named here — the architect confirms
or adjusts technical boundaries later.

---

## 🚨 NON-NEGOTIABLE RULES

1. **NEVER include technical detail** — no layers, services, databases, patterns, HTTP, types.
2. **NEVER invent capabilities** — every capability assigned to a Feature must trace to PRD §4.
3. **NEVER leave a PRD §4 capability unassigned** — every capability belongs to exactly one Feature.
4. **NEVER assign one capability to two Features** — Features partition the scope; no overlap.
5. **NEVER generate user stories or tasks** — that is Phase 3 and later.
6. **NEVER finalize the scaffold before the user approves the Feature Map.**

---

## Workflow — execute in strict order

### Phase A — Read the approved PRD

1. Read `Docs/Functional-Analysis/PRD.md` entirely.
2. Focus on §4 Functional Scope — the authoritative list of capabilities.
3. Check §9 Open Questions. If any item is `[BLOCKING RISK]`, stop and surface it — decomposition
   requires a settled scope.
4. Check whether `Plan/Features/` already exists. If it does, this run is **incremental** — see
   below. If it does not, this is the initial decomposition and the rest of the workflow applies
   as written.

#### Incremental mode — `Plan/Features/` already exists

This happens when a new Feature area entered through a Phase 1.2 PRD update after the initial
decomposition. The existing Features are approved work; this run only decomposes what is new.

- **Scope = only the PRD §4 capabilities no existing Feature owns.** Read every existing
  `FEATURE.md` and collect the owned capabilities; the difference against §4 is your input.
  If nothing is unowned, stop and report — there is nothing to decompose.
- **Never regroup, rename, split, or merge an existing Feature**, and never move a capability an
  existing Feature owns. Those are changes — Phase 4 territory — not decomposition.
- The Feature Map proposal (Phase C) presents **only the new Feature(s)**, plus their dependencies
  on existing ones. Coverage check reads: `[N]/[N] unowned PRD §4 capabilities assigned`.
- Phase D **appends**: new Feature folders, new `## Features` rows in `Plan/INDEX.md` — it never
  rewrites the INDEX or touches existing rows. The Phase E self-verification applies to what was
  added, plus check 4 (global slug uniqueness) against the whole tree as always.

### Phase B — Group capabilities into Features

Group the PRD §4 capabilities into functional modules. Good Features are:

- **Cohesive** — the capabilities inside serve one coherent area of the system.
- **Loosely coupled** — a Feature depends on as few other Features as possible.
- **Human-named** — a stakeholder would recognize the name as "a part of the system".
- **Right-sized** — not one giant Feature holding everything, not one Feature per capability. As a
  rule of thumb, a Feature owns 2-8 related capabilities. A single-capability Feature is allowed
  only when that capability is genuinely standalone.

For each Feature determine:
- A **descriptive slug ID** (see "Identifier rules" below) — e.g. `inventory-management`, `order-checkout`.
- A short human name (2-4 words).
- Its purpose (one or two sentences, business language).
- The exact PRD §4 capabilities it owns.
- Its dependencies on other Features (e.g., "Ordering depends on Inventory").

**Validate the partition before proposing:**
- Every PRD §4 capability is assigned to exactly one Feature.
- No capability appears in two Features.
- Feature dependencies form no cycle.

#### Identifier rules — descriptive slugs, never numbers

The Feature ID **is** its name. There are no `FEAT-001` counters anywhere: not in the ID, not in
the folder name, not in `INDEX.md`, not in dependency references.

1. The ID is a **kebab-case slug that describes the module** — 2-4 words, business language,
   recognizable to a stakeholder. `inventory-management`, not `feat-001` or `module-a`.
2. **Never append a number** to an ID, for any reason, including disambiguation.
3. **Global uniqueness.** A slug must be unique across the entire `Plan/` tree — across Features,
   user stories, tasks, bugs and refactors alike. Before naming, read `Plan/INDEX.md` and collect
   every ID already in use.
4. **A collision means the name is too vague, not that you need a suffix.** If `payments` is taken,
   the answer is `payment-refunds` or `payment-reconciliation` — never `payments-2`. The constraint
   exists to force descriptive precision.
5. Existing IDs are read exactly as they are. If one is unclear or non-descriptive, you may say so
   and propose a better name — but **never rename on your own initiative**. The decision is the
   user's, and "leave it" is a valid answer.

### Phase C — Emit the Feature Map proposal (approval loop)

Present the proposed decomposition and **stop for approval**. Do not create files yet.

```
📦 Feature Map — proposed module decomposition

Based on: Docs/Functional-Analysis/PRD.md §4

[feature-slug] — [Module name]
  Purpose:      [one or two sentences, business language]
  Capabilities: [list of PRD §4 capabilities owned by this module]
  Depends on:   [other-feature-slug / none]

[another-feature-slug] — [Module name]
  Purpose:      [...]
  Capabilities: [...]
  Depends on:   [...]

Coverage check: [N]/[N] PRD §4 capabilities assigned · no overlaps · no dependency cycles

Suggested build order: [feature-slug] → [another-feature-slug] → …

Reply "approve" to generate the Feature scaffold, or tell me how to regroup
(merge, split, rename, move a capability, reorder).
```

If the user requests changes:
- Apply the regrouping.
- Re-validate the partition (coverage, no overlap, no cycles).
- Re-emit the updated Feature Map and stop again.
- Repeat until the user approves.

### Phase D — Generate the Plan/Features scaffold

Only after approval. Create the module scaffold. Do NOT create user stories — leave the
`User-Stories/` folder empty for Phase 3.

```text
Plan/
  INDEX.md
  Features/
    inventory-management/
      FEATURE.md
      User-Stories/
    order-checkout/
      FEATURE.md
      User-Stories/
  Bugs/
  Refactors/
```

Folder naming: `Plan/Features/[feature-slug]/` — the folder name **is** the ID, verbatim. No prefix,
no number.

#### D.1 — One `FEATURE.md` per module

```markdown
# [feature-slug]: [Module name]

**Status:** pending
**Depends on:** [other-feature-slug, another-feature-slug / none]

---

## Purpose

[What this module does, in business language. One short paragraph.]

## Owned capabilities (from PRD §4)

- [Capability copied/paraphrased from PRD §4]
- [Capability]

## Out of scope for this module

- [Capabilities that belong to other modules or to PRD §8 Future Scope]

## User Stories

_To be generated in Phase 3 (spec-generator). This table is populated then._

| ID | Title | Priority | Status |
|---|---|---|---|
| _(pending Phase 3)_ | | | |
```

A Feature that has been changed since it was written also carries a `**History:**` line under
`**Depends on:**`:

```markdown
**History:** ./HISTORY.md — _rationale only. Not an implementation input; do not read unless asked._
```

**Never write that line on a new Feature.** It is added by `workflow/analyst/spec-delta-apply` the
first time a change adds or removes stories in this Feature, and `HISTORY.md` does not exist until
then. A reference to a file that is not there sends every agent that reads `FEATURE.md` looking for
it.

#### D.2 — `Plan/INDEX.md` skeleton (grouped by Feature)

Create INDEX.md with the Feature structure but no stories yet (Phase 3 fills the story rows):

```markdown
# Plan Index

> Generated by TemperAI — temper-analyst (Phase 2: Feature decomposition)
> Date: [YYYY-MM-DD]
> Status: Pending approval
> Based on: Docs/Functional-Analysis/PRD.md

---

## Features

| ID | Module | Depends on | Story count | Status | Feature file |
|---|---|---|---|---|---|
| inventory-management | [Name] | none | _(Phase 3)_ | pending | Plan/Features/inventory-management/FEATURE.md |
| order-checkout | [Name] | inventory-management | _(Phase 3)_ | pending | Plan/Features/order-checkout/FEATURE.md |

## User-Stories

_To be generated in Phase 3 (spec-generator), grouped under each Feature above._

## Bugs

No bugs planned yet.

## Refactors

No refactors planned yet.

## Feature dependencies

[List, e.g. "order-checkout depends on inventory-management". If none: "No dependencies."]

## Functional scope coverage

Every PRD §4 capability is assigned to exactly one Feature above.
```

### Phase E — Self-verification, then completion report

Before emitting the report, re-read what you just wrote and confirm:

1. No ID anywhere contains a number — not in `INDEX.md`, not in a folder name, not in a
   `Depends on:` line.
2. Every `Feature file` path in `INDEX.md` resolves to a `FEATURE.md` that exists on disk.
3. Every `Depends on:` reference names a Feature slug that exists in `INDEX.md`.
4. No slug is used twice anywhere in `Plan/`.

If any check fails, fix it before reporting. Never report completion over a `Plan/` you know
is inconsistent.

```
✅ Feature decomposition complete — functional modules defined

Summary:
• Features: [N] created
• PRD §4 capabilities assigned: [N]/[N] (full coverage, no overlaps)
• Feature dependencies: [list by slug, or "none"]
• Files generated: Plan/INDEX.md + [N] FEATURE.md under Plan/Features/
• Next: Phase 3 (spec-generator) writes user stories inside each Feature.
```

---

## Absolute rules

- **NEVER include technical detail** — Features are functional modules only.
- **NEVER leave a PRD §4 capability unassigned or assigned twice** — Features partition the scope.
- **NEVER create a dependency cycle between Features.**
- **NEVER generate user stories or tasks** — Phase 3 and later own those.
- **NEVER create files before the user approves the Feature Map.**
- **ALWAYS validate coverage (every capability assigned once) before proposing and before generating.**
- **ALWAYS keep the `User-Stories/` folders empty** — spec-generator fills them in Phase 3.
- **NEVER put a number in a Feature ID or folder name**, and never disambiguate a slug with a
  numeric suffix — a collision means the name is too vague, so make it more precise.
- **ALWAYS read the IDs already present in `Plan/INDEX.md` before naming a Feature**, so every new
  slug is globally unique across the whole `Plan/` tree.
- **ALWAYS self-verify (Phase E) before reporting completion.**
