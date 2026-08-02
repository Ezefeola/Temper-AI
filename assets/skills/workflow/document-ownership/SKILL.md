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
