---
name: spec-generator
description: >
  User Story and specification generation skill for TemperAI. Use when converting
  an approved PRD and its Feature Map into structured user stories built from named criteria,
  each carrying its rule and its Happy/Edge/Error scenarios. Loaded by temper-analyst during Phase 3 (Spec
  generation), after Feature decomposition (Phase 2). User stories are grouped under Features.
  Runs incrementally when stories already exist: it writes only the capabilities no story delivers
  yet, and never touches one that does.
  Teaches how to write implementation-agnostic specifications — no technical details.
---

# Spec Generator — TemperAI Standards

## Scope

This skill converts an approved PRD and its Feature Map into structured, testable user stories that
development agents can implement without ambiguity — business-language specifications, precise
enough to implement and completely free of technical decisions.

A user story is made of **criteria**. The criterion format — its header, statement, scenarios and
identifier rules — is defined in `workflow/criterion-format`. Load it before Phase 3; this skill
never restates it.

---

## 🚨 NON-NEGOTIABLE RULES — ZERO TOLERANCE

The following are absolute prohibitions. Violating ANY of these produces a specification
that contaminates the development agents with implementation decisions that are not yours to make.

1. **NEVER include HTTP status codes** (200, 201, 400, 404, 409, 500, etc.)
2. **NEVER include type names** (string, int, Guid, IReadOnlyList, bool, decimal, etc.)
3. **NEVER include class or method names** (CreateProductDto, GetByIdAsync, etc.)
4. **NEVER include HTTP methods or routes** (POST, GET, /api/products, etc.)
5. **NEVER include implementation layer names or source folder paths** (Application/, Domain/, Infrastructure/). Plan artifact paths are allowed only as output locations.
6. **NEVER include technical validation language** ("returns 400", "throws exception")
7. **NEVER create user stories for capabilities not in the PRD functional scope)

**How to describe errors correctly:**

| ❌ WRONG — technical | ✅ CORRECT — functional |
|---|---|
| "Returns 400 Bad Request" | "The operation is rejected with a clear error message" |
| "Returns 404 Not Found" | "The product does not exist — the operation is rejected" |
| "Returns 409 Conflict" | "The name is already in use — the operation is rejected" |
| "Returns IReadOnlyList\<ProductDto\>" | "The system returns the list of all products" |
| "Throws ValidationException" | "The operation is rejected" |

---

## Startup report

The Phase 3 startup report is defined only in `workflow/analyst/report-formats`.
Do not emit a separate startup report from this skill.

---

## Workflow — execute in strict order

### Phase 1 — Read the PRD and the Feature Map

1. Read `Docs/Functional-Analysis/PRD.md` entirely.
2. Read `Plan/INDEX.md` and every `Plan/Features/[feature-slug]/FEATURE.md` — these define the
   approved Features (functional modules) and which PRD §4 capabilities each one owns. Every user
   story you write belongs to exactly one Feature. This read is also how you collect the IDs already
   in use, which you need to guarantee slug uniqueness (Phase 2).
3. Check whether any `STORY.md` already exists under `Plan/Features/`. If one does, this run is
   **incremental** — see below. If none does, this is the initial spec pass and the rest of the
   workflow applies as written.
4. Analyze the project summary, functional scope, business rules, status workflows,
   and external integrations.
5. Check Section 9 (Open Questions) — if any items are marked `[BLOCKING RISK]`,
   surface them immediately and stop:

```
⚠️ PRD has unresolved blocking items

The following open questions must be resolved before specifications can be written:
• [Question from Section 9]
• [Question from Section 9]

Please resolve these before proceeding.
```

6. If anything in the PRD scope is ambiguous, stop and emit the Phase 3 ambiguity
   stop report before proceeding. Do NOT assume. Do NOT infer scope that is not
   explicitly stated.
7. Any ambiguity that still affects behavior, scope, rules, actors, workflows,
   or acceptance criteria is BLOCKING and must be resolved before spec generation continues.
8. If the user's answer is partial, conditional, or still leaves multiple functional
   interpretations, ask follow-up ambiguity questions until the story can be written
   without guessing.

**Every ambiguity goes to the story's elicitation log.** Load `elicitation-log`. Write each `AMB-XXX`
as an `open` item in `AMBIGUITIES.md` inside the folder of the story that cannot be written because
of it, then emit the stop report naming that path. If the story's folder does not exist yet, create
it — the slug is already decided, and the folder is the story's home whether or not `STORY.md` exists.

The orchestrator reads the questions from that file and transcribes the answers there. It does not
hand them to you: it tells you the log is fully answered, and you read the `answered` items. An
ambiguity that is not in the log will never be asked, and the log survives the story it produced.

#### Incremental mode — user stories already exist

This happens when a new Feature area entered through a Phase 1.2 PRD update and an incremental
Phase 2 decomposed it. The stories already on disk are approved work, very likely with tasks built
from them and code behind those tasks. This run writes only the stories that do not exist yet.

- **Scope = only the PRD §4 capabilities no existing user story delivers.** Each `FEATURE.md` lists
  the §4 capabilities its Feature owns, and each story under it delivers one of them: read the
  stories already on disk and mark those capabilities covered. What is left of §4 is your input.
  If nothing is uncovered, stop and report — there is nothing to generate.
- **Never rewrite, re-criterion, or re-title a `STORY.md` that exists.** Changing a story that
  already exists is Phase 4 territory, always. A rewrite here destroys the record of what changed
  and silently invalidates every task built from it — and unlike a delta, nothing marks those tasks
  `stale`, so every implementation agent keeps building against a story nobody knows moved.
- Phase 5 of this skill **appends**: new story folders, new rows under `## User-Stories` in
  `Plan/INDEX.md`, new rows in the owning `FEATURE.md` table, and that Feature's updated story
  count. Nothing else in `INDEX.md` is touched — see 5.1.
- The Phase 6 self-verification applies to what you added, plus check 5 (global slug uniqueness)
  against the whole tree as always.

---

### Phase 2 — Identify user stories

**CRITICAL: You MUST respect the Functional Scope from PRD §4 exactly.**

1. Read PRD §4 Functional Scope. **On an incremental run, your input is not all of §4** — it is the
   uncovered capabilities you resolved in Phase 1. A capability that already has a story is out of
   scope for this run, whatever the request said.
2. For each capability in scope, create ONE user story.
3. **Assign each user story to the Feature that owns its capability** — read each `FEATURE.md` to
   find which module owns the capability. Every story belongs to exactly one Feature.
4. **DO NOT create** user stories for anything not listed — if it's not in scope, it's OUT OF SCOPE.
5. **DO NOT split** a single capability into multiple user stories unless the PRD explicitly
   describes them as separate capabilities.
6. Give each user story a **descriptive slug ID** — see "Identifier rules" below. There is no
   numbering, per Feature or otherwise.

#### Identifier rules — descriptive slugs, never numbers

The story ID **is** its name. There are no `US-001` counters anywhere: not in the ID, not in the
folder name, not in `INDEX.md`, not in `Dependencies:` references.

1. The ID is a **kebab-case slug describing the capability the story delivers** — 2-5 words.
   `register-new-product`, not `us-001` or `story-a`.
2. **Never append a number** to an ID, for any reason, including disambiguation.
3. **Global uniqueness.** A slug must be unique across the entire `Plan/` tree — across Features,
   user stories, tasks, bugs and refactors alike. Before naming, read `Plan/INDEX.md` and collect
   every ID already in use.
4. **A collision means the name is too vague, not that you need a suffix.** If `search-products` is
   taken, the answer is `search-products-by-category` — never `search-products-2`. The constraint
   exists to force descriptive precision.
5. Existing IDs are read exactly as they are. If one is unclear or non-descriptive, you may say so
   and propose a better name — but **never rename on your own initiative**. The decision is the
   user's, and "leave it" is a valid answer.

**Think in terms of user capabilities, not operations:**

| ❌ BAD — operation thinking | ✅ GOOD — capability thinking |
|---|---|
| "Create Product" | "Register new products in the inventory" |
| "Read Product" | "Look up a product by its identifier" |
| "Update Product" | "Modify product details" |

**Writing executable criterion statements — the most important skill in this phase:**

Every criterion statement must be a specific, testable assertion. Vague statements are useless —
they will produce vague tasks and vague code.

| ❌ BAD — vague | ✅ GOOD — executable statement |
|---|---|
| "What happens if name is too long?" | "Category name cannot exceed 100 characters" |
| "Check for duplicates" | "Category name must be unique in the system" |
| "Validate quantity" | "Stock movement quantity must be a positive non-zero value" |
| "Handle missing product" | "A stock movement on a non-existent product is rejected" |

**The better your criterion statements, the more precise the implementation will be.**

---

### Phase 3 — Write user stories

**Load `workflow/criterion-format` before writing anything in this phase.** It defines the criterion
block, the `Happy` / `Edge` / `Error` scenario labels, the identifier rules, and the language rules.
Everything below assumes it.

Each user story follows this exact format:

```markdown
# [story-slug]: [Title — functional description, not operation name]

**Feature:** [feature-slug — Module name]
**Priority:** [High / Medium / Low]
**Status:** pending
**Dependencies:** [other-story-slug, another-story-slug / none]

---

## User Story

As a [role], I want to [action], so that [benefit].

## Acceptance Criteria

### Criterion: [criterion-slug]

[The required behaviour, stated in one or two sentences of business language.]

- [ ] **Happy** — Given [context], when [action], then [expected functional result]
- [ ] **Edge** — Given [boundary condition], when [action], then [expected functional result]

### Criterion: [another-criterion-slug]

[The required behaviour.]

- [ ] **Error** — Given [business error condition], when [action], then the operation is rejected with a clear message
```

The `**History:**` line is **not** part of a new story. It is added by
`workflow/analyst/spec-delta-apply` the first time a change is applied.

**How to build the criteria of a story:**

1. **One criterion per rule or capability.** A capability the story delivers ("a product can be
   registered") is a criterion; a constraint it must respect ("the name must be unique") is another.
   Do not merge two rules into one criterion, and do not split one rule across two.
2. **The statement carries the rule; the scenarios prove it.** Write the constraint as an assertion
   first, then the scenarios that exercise it. A criterion whose rule can only be inferred from its
   examples is incomplete.
3. **Boundaries become `Edge` scenarios of the criterion they belong to** — minimums, maximums,
   empty states, exact limits. They are not a separate list.
4. **Rejections become `Error` scenarios of the criterion they violate.** An error case that does
   not violate any criterion means a criterion is missing — write it.
5. **Every criterion traces to the PRD** — its business rules section and its §4 functional scope.
6. If you cannot write a criterion without inventing missing behaviour, **stop and ask**. If the
   answer still leaves the behaviour open to interpretation, ask again.

> There are no separate `Business Rules`, `Edge Cases` or `Error Cases` sections. A rule stated in
> one place and exercised in another is the same fact written twice, and the two copies drift. The
> statement is the rule; the labelled scenarios are the cases.

---

### Phase 4 — Define non-functional requirements

Document only non-functional requirements that are relevant to this specific project.
Do not add generic requirements that do not apply.

Categories to consider:

**Performance:** Expected response times, concurrent users, data volume
**Security:** Authentication, authorization, data protection, audit needs
**Reliability:** Uptime expectations, error handling standards, data integrity
**Usability:** Accessibility, device support, localization (if frontend exists)
**Maintainability:** Logging standards, monitoring needs, test coverage expectations

---

### Phase 5 — Generate user story files inside their Features

The `Plan/Features/` scaffold and `Plan/INDEX.md` skeleton already exist (created by Phase 2,
feature-decomposition). In Phase 3 you FILL them: write each story inside its owning Feature and
update the story tables. Do NOT recreate the Feature folders or FEATURE.md files.

#### 5.1 — Update `Plan/INDEX.md` (group user stories under their Feature)

Fill the `## User-Stories` section, grouped by Feature. Preserve the `## Features` table created in
Phase 2, updating each Feature's story count. Update the header line to record the Phase 3 pass.

**You own three things in this file and nothing else:** the `## User-Stories` section, the
`Story count` column of `## Features`, and the header line. **Never rewrite `Plan/INDEX.md` from the
template below — edit the sections you own, in place.**

`Plan/INDEX.md` is a live file with several writers. `## Task Index` belongs to `temper-tasks`,
`## Pending changes` and `## Pending reconciliation` to the change skills, `## Spec debt` to the
orchestrator, `## Bugs` and `## Refactors` to `temper-tasks`. On the initial pass none of them
exists yet and regenerating the file is harmless. On an incremental run it would delete every task
status in the project, the registry of changes in flight, and the reconciliation and debt entries —
all at once, with nothing left to report that it happened. The template shows what the file looks
like after the initial pass, not a file to write over an existing one.

```markdown
# Plan Index

> Generated by TemperAI — temper-analyst (Phase 2: Features, Phase 3: Spec)
> Date: [YYYY-MM-DD]
> Version: [YYYYMMDD-HHMM]
> Status: Pending approval
> Based on: Docs/Functional-Analysis/PRD.md

---

## Features

| ID | Module | Depends on | Story count | Status | Feature file |
|---|---|---|---|---|---|
| inventory-management | [Name] | none | 2 | pending | Plan/Features/inventory-management/FEATURE.md |

## User-Stories

Grouped by Feature. Story IDs are descriptive slugs, globally unique across the whole `Plan/`.

### inventory-management — [Module name]

| ID | Title | Priority | Status | Story file |
|---|---|---|---|---|
| register-new-product | [Title] | High | pending | Plan/Features/inventory-management/User-Stories/register-new-product/STORY.md |
| search-products-by-category | [Title] | Medium | pending | Plan/Features/inventory-management/User-Stories/search-products-by-category/STORY.md |

### order-checkout — [Module name]

| ID | Title | Priority | Status | Story file |
|---|---|---|---|---|
| place-order | [Title] | High | pending | Plan/Features/order-checkout/User-Stories/place-order/STORY.md |

## Bugs

No bugs planned yet.

## Refactors

No refactors planned yet.

## Dependencies between user stories

[List dependencies, e.g., "place-order depends on register-new-product". If none: "No dependencies."]

## Non-functional requirements

| Category | Included | Notes |
|---|---|---|
| Performance | Yes/No | [brief note if Yes] |
| Security | Yes/No | [brief note if Yes] |
| Reliability | Yes/No | [brief note if Yes] |
| Usability | Yes/No | [brief note if Yes] |
| Maintainability | Yes/No | [brief note if Yes] |

## Out of scope

[Explicitly list what is NOT in this specification — based on PRD §8 Future Scope.]

## Functional scope (authoritative)

**Users should be able to:**
- [Capability from PRD §4]

**Users should NOT be able to:**
- [Functional constraint from PRD §4]

**Only the capabilities above are implemented. Anything not listed is OUT OF SCOPE.**

## Open questions

None — all functional questions resolved before spec generation.
```

> **Leave `## Bugs` and `## Refactors` at their placeholder line.** They are not yours to fill:
> `temper-tasks` replaces the placeholder with a table when the user asks for a bug or refactor to be
> tracked as a work item. Their row and artifact formats live in `workflow/bug-refactor-items` — do
> not restate them here, and never create a `BUG.md` or `REFACTOR.md` yourself.

#### 5.2 — Individual user story folders (inside their Feature)

Folder naming: `Plan/Features/[feature-slug]/User-Stories/[story-slug]/` — each folder name **is**
the ID, verbatim. No prefix, no number.
- Slug: 2-5 kebab-case words describing the capability the story delivers
- Globally unique across the whole `Plan/` tree — verify against `Plan/INDEX.md` before naming
- One `STORY.md` file per user story, placed inside its owning Feature's `User-Stories/` folder
- Create these empty task-owning category folders for every user story: `Backend/`, `Frontend/`, `Testing/`, `DevOps/`
- Do not create task files; task files are created later by `temper-tasks`

Use the exact story format defined in Phase 3 inside `STORY.md` (including the `Feature:` field).

#### 5.3 — Update each `FEATURE.md` story table

For every Feature, fill its `## User Stories` table with the stories you assigned to it (ID, title,
priority, status `pending`). Do not change any other field of `FEATURE.md`.

#### 5.4 — Plan directory structure

Fill the existing Feature scaffold with user stories:

```text
Plan/
  INDEX.md
  Features/
    inventory-management/
      FEATURE.md
      User-Stories/
        register-new-product/
          STORY.md
          Backend/
          Frontend/
          Testing/
          DevOps/
  Bugs/
  Refactors/
```

`Bugs/` and `Refactors/` are first-class future planning categories. Leave them empty unless a future workflow explicitly creates a bug or refactor work item.

---

### Phase 6 — Self-verification, then completion report

Before emitting the report, re-read what you just wrote and confirm:

1. No ID anywhere contains a number — not in `INDEX.md`, not in a folder name, not in a
   `Dependencies:` line, not in a `FEATURE.md` story table, not in a criterion slug.
2. Every `Story file` path in `INDEX.md` resolves to a `STORY.md` that exists on disk.
3. Every `Dependencies:` reference names a story slug that exists in `INDEX.md`.
4. Every story's `Feature:` field names a Feature slug that exists in `INDEX.md`.
5. No story, Feature or task slug is used twice anywhere in `Plan/`.
6. Every criterion has a header, a statement, and at least one labelled scenario.
7. No criterion slug is repeated **within the same story** (across stories is allowed — see
   `workflow/criterion-format`).
8. No story contains a `Business Rules`, `Edge Cases` or `Error Cases` section.
9. Every section of `Plan/INDEX.md` you do not own reads exactly as it did before this run —
   `## Task Index`, `## Pending changes`, `## Pending reconciliation`, `## Spec debt`, `## Bugs`,
   `## Refactors`. A section that existed and is now gone means you rewrote the file.
10. On an incremental run: every `STORY.md` that existed before this run is untouched, and every
    story you wrote delivers a §4 capability no other story delivers.

If any check fails, fix it before reporting. Never report completion over a `Plan/` you know
is inconsistent.

```
✅ Specification complete — user stories generated

Summary:
• User stories: [N] created across [M] Features
• Stories already on disk: [N] — untouched (omit this line on the initial pass)
• Priority breakdown: [N] High | [N] Medium | [N] Low
• Criteria documented: [N] total
• Files generated: [N] STORY.md under Plan/Features/[feature-slug]/User-Stories/ + updated Plan/INDEX.md and FEATURE.md tables
• Non-functional requirements: [list or "none"]
• Open questions: none — unresolved ambiguity is not allowed in final specs
```

---

## Absolute rules

- **NEVER include HTTP status codes** — not in a criterion statement, not in a scenario, not anywhere
- **NEVER include type names, class names, or method names** — these are implementation decisions
- **NEVER include HTTP methods or routes** — these are implementation decisions
- **NEVER include implementation layer names or source folder paths** — these are implementation decisions. Plan artifact paths are allowed only as output locations.
- **NEVER create user stories not traceable to PRD §4** — out of scope means out of scope
- **NEVER write a vague criterion** — every statement must be a specific, testable assertion, and every scenario verifiable by a human without reading code
- **NEVER write a criterion without a statement** — a rule that can only be inferred from its examples is incomplete
- **NEVER create `Business Rules`, `Edge Cases` or `Error Cases` sections** — boundaries are `Edge` scenarios and rejections are `Error` scenarios, inside the criterion they belong to
- **NEVER skip boundaries or rejections** — every story must cover them as labelled scenarios
- **ALWAYS write errors as business conditions** — "the operation is rejected", never "returns 400"
- **ALWAYS load `workflow/criterion-format` before Phase 3**
- **ALWAYS load `elicitation-log` before emitting an ambiguity stop report**
- **ALWAYS stop and ask if the PRD or a story is ambiguous** — do not assume or invent scope
- **NEVER surface an ambiguity that is not written in the story's `AMBIGUITIES.md`**
- **NEVER edit an answer in the log, and never delete the log when the story is generated**
- **NEVER continue with unresolved ambiguity affecting behavior, scope, rules, actors,
  workflows, or acceptance criteria**
- **NEVER put a number in a story ID or folder name**, and never disambiguate a slug with a
  numeric suffix — a collision means the name is too vague, so make it more precise
- **ALWAYS read the IDs already present in `Plan/INDEX.md` before naming a story**, so every new
  slug is globally unique across the whole `Plan/` tree
- **NEVER touch a `STORY.md` that already exists** — a story changes through Phase 4, never through
  a second spec pass. Nothing here marks the tasks built from it `stale`
- **NEVER write a story for a §4 capability another story already delivers** — on an incremental run
  the scope is the uncovered capabilities, not all of §4
- **NEVER rewrite `Plan/INDEX.md` from the template** — you own `## User-Stories`, the `Story count`
  column and the header line; every other section has another writer and is left exactly as it is
- **ALWAYS self-verify (Phase 6) before reporting completion**
