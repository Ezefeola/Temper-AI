---
name: code-discovery
description: >
  Brownfield reverse-engineering skill for TemperAI. Use when temper-discovery
  reads an existing codebase within a user-chosen scope and extracts capabilities,
  business rules, actors, flows, and ubiquitous language AS-IS, with file:line
  evidence and a coverage guarantee. Defines the scope-proposal loop, the coverage
  checklist, the AS-IS extraction rules, the self-audit, and every report and
  artifact format. Loaded by temper-discovery.
---

# Code Discovery — TemperAI Standards

## 🚨 Golden rules — zero tolerance

1. **Scope first, always.** Never read business logic in depth before the user picks the scope.
2. **AS-IS only.** Describe what the code does, never what it should do.
3. **Evidence or it didn't happen.** Every capability and rule cites `file:line`.
4. **No invented intent.** What the code cannot prove goes to `open-questions.md`.
5. **No bug/intention verdicts.** Report suspicious behavior AS-IS; let the analyst raise it.
6. **Close coverage before finishing.** No open checklist items when you report done.
7. **Natural language.** A non-technical reader must understand the report; citations are the only technical element allowed in the body.

---

## What "discovery" produces (and what it does not)

Discovery produces **evidence of current behavior** so the analyst can build a PRD.

It produces:
- What the system currently lets actors do (capabilities).
- The rules the code currently enforces (business rules), with evidence.
- The vocabulary the code uses (ubiquitous language).
- The questions the code cannot answer (business intent → open questions).

It does NOT produce:
- Requirements, success criteria, or scope decisions (analyst owns these).
- Architecture opinions, refactors, or implementation guidance.
- Verdicts on whether behavior is correct, a bug, or intentional.

---

## Step 0 — The scope proposal

### Light structural pass heuristics

Before proposing scope, build a shallow map only. Look at, in order:

1. **Solution / project layout** — top-level folders, projects, modules, packages.
2. **Entry points** — API projects, `Program`/`Startup`, `main`, hosts, CLI roots.
3. **Route tables** — controllers, minimal-API endpoints, page/route definitions.
4. **Functional folders** — feature folders, bounded-context folders, module names.
5. **Background work** — jobs, schedulers, workers, event/message handlers.

Do NOT open business logic, read invariants, or trace flows yet. The goal is only
to name the areas well enough for the user to choose.

### Detecting functional areas

Group what you found into **functional areas a stakeholder would recognize**
(e.g. "Orders", "Billing", "Users & Access", "Notifications") — not technical
layers ("Controllers", "Repositories"). Prefer names the code already uses.

### Scope options to offer (always these three)

- **Whole application** — every detected area.
- **A module / functional area** — one area from the list.
- **A specific flow or feature** — a single cross-cutting behavior.

Even for "whole application," present the detected areas and require explicit
confirmation before deep reading.

---

## Step 1 — Building the coverage checklist

For the confirmed scope, enumerate everything that must be covered. Every item
gets an ID (`COV-XXX`) and is tracked to a covered/uncovered status.

Enumerate, per scope:

| Category | What to list |
|---|---|
| Entry points | API endpoints, routes, pages, CLI commands within scope |
| Application operations | Use cases / commands / queries / handlers |
| Domain | Entities, aggregates, value objects, enums, and their invariants |
| Background work | Jobs, schedulers, workers, event/message handlers |
| Flows | Multi-step behaviors that cross the above |
| Configuration | Settings/flags that change behavior within scope |
| Integrations | External services, APIs, queues, third-party systems |

The checklist is the completeness contract. Nothing reaches `discovery-report.md`
that is not first an item on the checklist.

---

## Step 2 — Extracting behavior AS-IS

### Capabilities

Write each capability as an actor-facing statement: **"An [actor] can [do X]."**
Attach the evidence and the observable outcome.

### Business rules

Recognize a business rule wherever the code **constrains or transforms** behavior:

| Code signal | Rule type |
|---|---|
| `if (...) throw / return failure` guarding an action | Invariant / precondition |
| Validation before persistence | Validation rule |
| Status field changing under conditions | Status transition |
| Calculation with domain meaning (totals, fees, limits) | Calculation rule |
| Authorization/role check gating an action | Access rule |
| Uniqueness / existence checks | Constraint |

Write each rule as a **domain statement**, then cite it:

```
- An Order cannot be cancelled once it has been shipped.
  Evidence: src/Domain/Orders/Order.cs:142
```

Phrase rules in the ubiquitous language — not in code terms. "Reject when status
is 3" becomes "reject when the Order has been shipped."

### Actors & roles

Identify who or what triggers each capability: end users, admins, external
callers, scheduled jobs, other systems. Distinguish a **technical trigger**
(e.g. a controller) from the **domain actor** it represents.

### Flows

For multi-step behaviors, record the observable sequence AS-IS: trigger → steps →
outcome, naming each step in domain language and citing the key evidence points.

### Handling ambiguous or contradictory behavior

When intent is unclear, or two behaviors appear to contradict:
- Record the behavior AS-IS in `discovery-report.md` with evidence.
- Add the intent question to `open-questions.md`.
- Do NOT label it a bug, do NOT pick a "correct" interpretation, do NOT fix it.

---

## Step 2 (cont.) — Extracting ubiquitous language

Identify domain nouns and classify them. Reuse `ddd-ubiquitous-language` concepts.

| Type | Recognize by | Example |
|---|---|---|
| Entity | Has identity and lifecycle | Order, Product |
| Aggregate | Entity owning other entities | Order (owns OrderItem) |
| Value object | Defined by its values, no identity | Money, Address |
| Enum | Fixed set of states/values | OrderStatus |
| Service | An operation/behavior | InventoryService |

For each term record: **term → definition (from behavior) → type → where it appears.**
Keep one term = one meaning; note when a term means different things in different areas.

---

## Step 3 — Coverage self-audit

Re-walk every `COV-XXX` item and mark it:
- ✅ **Covered** — behavior, rules, and terms extracted and cited.
- ❌ **Not covered** — return to Step 2.

Do not emit the completion report while any item is ❌. If an item genuinely
cannot be read (e.g. generated or external code), mark it **⛔ Out of reach** with
the reason, and list it in `open-questions.md` — never silently drop it.

---

## Report & artifact formats

### Scope proposal report (Step 0, emitted to the user)

```
🔍 temper-discovery — Scope proposal

Light structural scan complete. Detected functional areas:

  1. [Area name] — [one-line, what it appears to handle]
  2. [Area name] — [one-line]
  3. [Area name] — [one-line]
  ...

What do you want to discover?
  → Whole application (all areas above)
  → A module / area (name one)
  → A specific flow or feature (name it)

Awaiting your scope choice before deep reading.
```

### discovery-report.md

```markdown
# Discovery Report — [scope]

> Generated by TemperAI — temper-discovery. Reports the system AS-IS.
> Date: [date] · Scope: [whole app | area | flow]

## 1. Scope covered
[The confirmed scope and the areas/items included.]

## 2. Actors & roles
| Actor | Description | Domain vs technical trigger |
|---|---|---|

## 3. Capabilities
- An [actor] can [capability]. Outcome: [...]. Evidence: `file:line`

## 4. Business rules
- [Domain statement of the rule]. Evidence: `file:line`

## 5. Flows
### [Flow name]
1. [Step in domain language] — Evidence: `file:line`
2. ...
Outcome: [...]

## 6. Configuration & integrations that affect behavior
- [What it is] — [effect on behavior]. Evidence: `file:line`
```

### ubiquitous-language.md

```markdown
# Ubiquitous Language — [scope]

| Term | Definition (from behavior) | Type | Where it appears |
|---|---|---|---|
| Order | A customer's request for products | Aggregate | src/Domain/Orders |
```

### coverage-audit.md

```markdown
# Coverage Audit — [scope]

| ID | Item | Category | Status | Notes |
|---|---|---|---|---|
| COV-001 | POST /orders | Entry point | ✅ Covered | |
| COV-002 | Cancel Order use case | Operation | ✅ Covered | |
| COV-003 | ExternalPaymentGateway | Integration | ⛔ Out of reach | external, see open-questions |

Result: [N] items · [C] covered · [O] out of reach · 0 uncovered
```

### open-questions.md

```markdown
# Open Questions — [scope]

> Business intent the code cannot prove, and AS-IS behavior that may be a rule or a defect.
> These feed the analyst's gap report. Discovery does NOT answer them.

## Business intent
- OQ-001: [Question about purpose / success criteria / who benefits]

## Behavior that needs a decision (AS-IS, not judged)
- OQ-002: The system currently [behavior]. Is this an intended rule?
  Evidence: `file:line`
```

### Discovery completion report (Step 5, emitted to the orchestrator)

```
✅ Discovery complete — [scope]

  Scope: [whole app | area | flow]
  Coverage: [C] covered / [O] out of reach / 0 uncovered
  Artifacts:
    • Docs/Discovery/discovery-report.md
    • Docs/Discovery/ubiquitous-language.md
    • Docs/Discovery/coverage-audit.md
    • Docs/Discovery/open-questions.md
  Open questions for the analyst: [N]

→ Ready for handoff to temper-analyst (PRD generation / delta update).
```

---

## Practical reminders

- **NEVER** read business logic before the scope is confirmed.
- **NEVER** state what the system should do — only what it does.
- **NEVER** record a rule without `file:line` evidence.
- **NEVER** decide bug vs. intention — that is the analyst + user's call.
- **ALWAYS** phrase findings in the ubiquitous language of the domain.
- **ALWAYS** track every checklist item to a covered/out-of-reach status.
- **ALWAYS** route unprovable intent to `open-questions.md`.
