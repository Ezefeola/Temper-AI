---
name: document-ownership
description: >
  Single definition of which agent generates which project document, and the
  rule that keeps them from duplicating each other. Load this skill whenever an
  agent is about to generate, extend, or update a document under Docs/ or a
  README, so it writes only what it owns and links to the rest.
---

# Document Ownership

## Scope

This skill answers one question: **for a given document, who writes it, and what must everyone else
do instead of writing it.**

It does not define what any document contains. Each producer's own skill owns its templates —
`workflow/architect/document-templates` for the architect, `workflow/docs/document-templates` for the
docs agent.

## The ownership table

Every project document has exactly one producer. There are no shared documents.

| Document | Producer | What it is |
|---|---|---|
| `Docs/Application/Architecture/architecture-decision.md` | `temper-architect` | ADR — full reasoning, trade-offs, alternatives |
| `Docs/Application/Architecture/backend-config.md` | `temper-architect` | machine-readable backend stack contract |
| `Docs/Application/Architecture/frontend-config.md` | `temper-architect` | machine-readable frontend stack contract |
| `Docs/Application/Domain/domain-model.md` | `temper-architect` | entities, aggregates, events, relationships |
| `Docs/Application/Domain/DDD-Vocabulary.md` | `temper-architect` | domain terms and definitions |
| `Docs/Application/System/system-architecture.md` | `temper-architect` | bounded contexts, components, integrations |
| `Docs/API.md` | `temper-architect` | endpoint reference, extracted from the built backend |
| `README.md` (project root) | `temper-docs` | project setup and orientation |
| `Docs/ARCHITECTURE.md` | `temper-docs` | developer guide — code conventions, testing, deployment |
| `Docs/SYSTEM.md` | `temper-docs` | business overview — purpose, users, flow |
| `Docs/CHANGELOG.md` | `temper-docs` | version history |
| `Docs/Functional-Analysis/PRD.md` | `temper-analyst` | product requirements |
| `Docs/Functional-Analysis/elicitation.md` | `temper-analyst` + orchestrator | elicitation log |

A document not in this table has no owner yet. Do not invent one — report it and stop.

## Link, never duplicate

**If a section you are about to write would restate content another agent owns, replace it with a
link and one line of summary.**

This is what keeps the tree a single source of truth. Two documents describing the same thing do not
stay equal: one gets updated and the other becomes a confident, wrong answer that nobody knows is
wrong.

The rule is symmetric. It binds the architect as much as the docs agent — neither may absorb the
other's content "for completeness".

## When a document's source moves — the `Generated from PRD` line

Four documents in the table are extracted **from the PRD** — and from nothing else:

| Document | Producer |
|---|---|
| `Docs/Application/Domain/DDD-Vocabulary.md` | `temper-architect` |
| `Docs/Application/Domain/domain-model.md` | `temper-architect` |
| `Docs/Application/System/system-architecture.md` | `temper-architect` |
| `Docs/SYSTEM.md` | `temper-docs` |

**The architect never reads specs** — `ddd/documents` states it as its extraction rule, and the docs
agent works the same way. So a change to a criterion, however large, does not move these documents:
criteria live below PRD §4 granularity and were never in them. What moves them is **the PRD moving**
— a Phase 5 change carrying a PRD §4 delta, or a Phase 1.2 regeneration.

Each of the four carries the change it was generated from, directly under its title:

```markdown
**Generated from PRD:** product-discounts · 2026-08-14
```

`initial` instead of a slug means the PRD had not changed yet when the document was written. A
document with no such line at all was written before this convention — treat it as `initial`.

That line is the whole mechanism. **A document is behind when its line names something older than
the newest entry of `Docs/Functional-Analysis/HISTORY.md`.** Nothing is queued, nothing is tracked,
and nothing can drift out of sync with reality: the answer is derived from two files that already
exist, at the moment someone asks.

**This rests entirely on that history recording every move of PRD §4** — both the two phases that
write it, Phase 1.2 regeneration and Phase 5 application, and every kind of item, *including pure
additions that have no rationale to record*. It is the one place the PRD's history is not only about
*why the product is like this*, and it is written down in both writers
(`temper-analyst` Phase 1.7, `workflow/analyst/spec-delta-apply` Phase D) because it is the kind of
rule that looks like an inconsistency and invites being tidied away.

A change absent from that file is a change this mechanism cannot see: every document keeps a line
that still looks current, the update pass reports nothing to do, and the drift is invisible on both
sides. Whole new Feature areas — the most common reason the PRD is regenerated at all — are nothing
but additions, so leaving them out would blind the mechanism exactly where the documents move most.

**Deciding whether a PRD change actually changes a document is the producer's judgment, not a
mechanical mapping.** A removed capability that no entity ever backed leaves `domain-model.md`
exactly right; a new capability naming a new concept moves both domain documents. Only the agent
that owns the document and can read it is in a position to tell — which is why the architect has a
mode for it (`workflow/architect/document-update-workflow`) instead of a queue telling it what to
think.

**Finding a document still correct is a complete outcome.** Its `Generated from PRD` line still
advances to the current change: it *is* synced through it, having been checked against it.

The rest of the table never carries the line, because the PRD is not their source:
`Docs/ARCHITECTURE.md` is a developer guide (conventions, testing, deployment), the stack contracts
answer to the proposal, `Docs/API.md` derives from built code and has its own trigger below, and an
`architecture-decision.md` records a decision at a moment — it is superseded, never outdated.

## `Docs/API.md` is one document, and the architect writes it

It is the only endpoint reference in the project, and it has three readers with different needs:

- **`temper-frontend`** reads it to build against real routes, payload shapes, and error conditions.
- **A developer** reads it to call the API.
- **`temper-docs`** links to it from `README.md` and `Docs/ARCHITECTURE.md`. It never regenerates it.

It is produced by `temper-architect` **from the built backend code**, not from the specification.
An endpoint reference that documents what was specified rather than what was built is wrong exactly
when it matters — after implementation drifted. That is also why the docs agent cannot own it: the
docs agent does not read code.

### The question is automatic; the answer is the user's

When the backend exposing a set of endpoints is complete and frontend work that consumes them is
next, the orchestrator **raises the choice**. What is never acceptable is that the decision depends
on someone remembering to bring it up — by the time the frontend is running, it is too late.

There are two valid answers, and no default in either direction:

| Choice | What happens |
|---|---|
| **Generate `Docs/API.md`** | `temper-architect` extracts the endpoint reference from the built backend. `temper-frontend` builds against the file, and it stays as durable documentation for everyone else |
| **No document** | `temper-frontend` reads the endpoint contract **directly from the built backend code**, for the endpoints its task actually needs. Nothing is written |

A full endpoint reference earns its cost when the API is a deliverable other people consume. It is
pure overhead when the frontend needs three routes it can read for itself.

**There is no third answer.** Whichever path is chosen, the contract comes from the built backend —
`temper-frontend` never infers routes, payload shapes, or error conditions from a user story. A
guessed contract is a second, unwritten specification that nothing can be checked against.

> **Why this is written down:** the project used to carry two endpoint documents — an
> `api-contracts.md` from the architect and a `Docs/API.md` from the docs agent — built from
> different sources, with no rule connecting them. The declared consumer of the first one never read
> it. One file with named readers replaces both.
