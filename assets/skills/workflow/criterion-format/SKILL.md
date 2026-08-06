---
name: criterion-format
description: >
  Canonical format of an acceptance criterion in TemperAI. Single source of truth for
  the `### Criterion:` block — its identifier, its statement, and its Happy/Edge/Error
  scenarios. Load it whenever you write, read, modify or reference a criterion: writing
  user stories (spec-generator), writing or applying a spec delta (spec-delta,
  spec-delta-apply), declaring what a task implements (temper-tasks), or deriving tests
  from a story (temper-tester). Format only — it does not define any workflow.
---

# Criterion Format — TemperAI Standard

## Scope

This skill defines **what a criterion looks like**. It defines no workflow: when to write one
belongs to `spec-generator`, how to change one belongs to `workflow/analyst/spec-delta`.

A **criterion** is the unit of required behaviour in TemperAI. It is what a user story is made of,
what a task implements, and what a test verifies. It is the smallest thing that can be added,
modified or removed on its own.

Every consumer reads this same definition, so a criterion means exactly one thing across the whole
pipeline.

---

## The criterion block

```markdown
### Criterion: product-name-must-be-unique

A product name must be unique in the system.

- [ ] **Error** — Given a product named "Widget" exists, when the user registers another product named "Widget", then the operation is rejected with a clear message
```

Three parts, all required:

| Part | What it is |
|---|---|
| **Header** | `### Criterion: <slug>` — the identifier. See "Identifier rules" below |
| **Statement** | One or two sentences declaring the required behaviour, in business language |
| **Scenarios** | One or more labelled checkboxes that verify the statement |

The statement carries the rule as an assertion; the scenarios carry the evidence. Both are needed:
an implementation agent reads the statement to know *what to build*, a test agent reads the
scenarios to know *what to verify*. A criterion with scenarios but no statement forces the reader to
infer the rule from examples — never do that.

---

## Scenario labels

Every scenario opens with exactly one label:

| Label | What it covers |
|---|---|
| `**Happy**` | The expected path — the behaviour working as intended |
| `**Edge**` | A boundary or unusual-but-valid condition: minimums, maximums, empty states, exact limits |
| `**Error**` | A business error condition — something the system must reject |

Scenarios are written in Given/When/Then and must be verifiable by a human without reading code:

```markdown
- [ ] **Happy** — Given a valid name and price, when the user registers the product, then the system confirms the registration
- [ ] **Edge** — Given a name of exactly 100 characters, when the user registers the product, then it is accepted
- [ ] **Error** — Given the name is already in use, when the user registers the product, then the operation is rejected with a clear message
```

A criterion needs at least one scenario. It does not need all three labels — a pure constraint may
have only an `**Error**`, a pure capability only a `**Happy**`.

### The checkbox — approval state

The checkbox each scenario opens with means exactly one thing: **whether the user has approved the
work that implements this criterion.**

- `- [ ]` — not yet approved. Every writer writes scenarios this way, always.
- `- [x]` — the user approved every task that declares this criterion in its `Implements:`.

**FRIDAY is the only agent that writes `[x]`**, at exactly one moment: its post-approval checkpoint
(Step F), when the user approves the last `pending-review` task declaring the criterion. No other
agent ever marks or unmarks a checkbox — not the implementer that built the behaviour, not the
tester whose tests pass. For everyone else the checkbox state is read-only.

A checkbox is never unmarked in place. When a criterion changes, `workflow/analyst/spec-delta-apply`
replaces the whole block with the delta's version — written `- [ ]` — so a modified criterion
returns to unapproved by construction, in the same change application that marks its tasks `stale`.

---

## Identifier rules — descriptive slugs, never numbers

1. The criterion ID is a **kebab-case slug that describes the required behaviour** — 2-5 words,
   business language. `product-name-must-be-unique`, not `ac-01` or `criterion-3`.
2. **Never append a number**, for any reason, including disambiguation.
3. **Uniqueness is local to the story.** Two different stories may each hold a criterion named
   `name-must-be-unique`; within one `STORY.md` the slug appears once.

> **This is a deliberate exception to the global-uniqueness rule** that governs features, user
> stories, tasks, bugs and refactors. Those are work items that own a folder, and their slug is a
> path. A criterion is an inline item inside one file, always referenced together with its story,
> so global uniqueness would only force artificially long names. Do not "fix" this by making
> criterion slugs globally unique.

4. A collision **inside the same story** means the name is too vague, not that a suffix is needed.
   If `name-must-be-unique` is taken, the answer is `display-name-must-be-unique` — never
   `name-must-be-unique-2`.
5. Existing IDs are read exactly as written. If one is unclear you may say so and propose a better
   name, but **never rename on your own initiative** — the decision is the user's, and "leave it" is
   a complete answer.

---

## Language — functional only

A criterion describes observable behaviour in the language of the business. It never leaks
implementation.

| ❌ Wrong — technical | ✅ Correct — functional |
|---|---|
| "Returns 400 Bad Request" | "The operation is rejected with a clear error message" |
| "Returns 404 Not Found" | "The product does not exist — the operation is rejected" |
| "Throws ValidationException" | "The operation is rejected" |
| "Returns IReadOnlyList\<ProductDto\>" | "The system returns the list of all products" |

Never write HTTP status codes, type names, class or method names, routes, or layer and folder names
inside a criterion. `spec-generator` holds the full prohibition list for a user story as a whole;
for the criterion itself, this skill is the authority.

**No RFC 2119.** A "must" in a statement is ordinary language, not a normative keyword. TemperAI
does not distinguish `MUST` / `SHOULD` / `MAY`: every criterion in a story is required.

---

## Referencing a criterion

A task declares the criteria it implements by slug, in its `Implements:` field:

```markdown
**Story:** register-new-product
**Implements:** product-name-must-be-unique, register-product-with-valid-data
```

The reference is always resolved **against the `STORY.md` named in the same file** — a criterion
slug alone is meaningless without its story.

**A task never copies the text of a criterion.** The story is the single source of truth; copying
creates two versions that drift apart silently.

---

## Reading rules — for every consumer

1. **Resolve every criterion you were given.** If a slug in `Implements:` has no matching
   `### Criterion:` header in the story, **stop and report** — never reconstruct what it probably
   meant from the slug. A slug describes a criterion; it does not contain it.
2. **The statement is the scope.** Implement what the statement asserts; use the scenarios to check
   yourself. If the statement and a scenario disagree, stop and report the contradiction.
3. **Never invent a scenario** to fill a gap. A criterion that does not say what happens in some
   situation is an incomplete criterion — report it.

---

## Absolute rules

- **ALWAYS write all three parts** — header, statement, and at least one scenario.
- **NEVER put a number in a criterion slug**, and never disambiguate with a numeric suffix.
- **NEVER make criterion slugs globally unique** — uniqueness is local to the story, by design.
- **NEVER copy a criterion's text into a task** — reference it by slug.
- **NEVER leave a criterion without a statement**, forcing the reader to infer the rule from
  examples.
- **NEVER include technical detail** in a statement or a scenario.
- **NEVER mark or unmark a scenario checkbox** — `[x]` is written by FRIDAY alone, when the user
  approves the last task declaring the criterion. Always write new scenarios as `- [ ]`.
- **ALWAYS stop and report** when a referenced criterion does not resolve — never guess.
- **NEVER rename an existing criterion on your own initiative.**
