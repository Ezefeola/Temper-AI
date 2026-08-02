# FRIDAY Workflow — Supported TemperAI Model

> This document explains the current supported TemperAI workflow.
> Scope: **FRIDAY-centered model only**.

## 1. What FRIDAY is

FRIDAY is the orchestrator for TemperAI.

It does not implement features, write architecture, or review code itself. Its job is to:

- understand the user's request
- classify the request
- choose the right specialist
- propose a plan
- wait for explicit approval when required
- delegate one specialist at a time
- persist minimal workflow state in `.temper/friday-state.json`
- checkpoint after every specialist completion

## 2. What TemperAI is intended to do

TemperAI is designed for structured software delivery in OpenCode and Claude Code.

The intended usage model is:

1. Start with FRIDAY.
2. Let FRIDAY route the work to specialists.
3. Approve specialist steps explicitly.
4. Progress through requirements, architecture, planning, implementation, and docs in order.
5. Use saved state to continue safely across sessions.

TemperAI is not designed around one giant prompt. It is designed around **workflow contracts**.

## 3. Core operating rules

These are the main rules encoded in the current FRIDAY model:

- FRIDAY never implements specialist work directly.
- FRIDAY delegates exactly **one specialist per session**.
- Reading plus doing is never treated as a trivial action.
- Medium or complex work requires explicit approval before delegation.
- Analyst Phase 1 (PRD), Phase 2 (Features), and Phase 3 (Specs) are separate; none of Phase 2 or Phase 3 can be skipped in the normal flow.
- Normal architecture work happens after analyst specs are complete.
- Implementation normally starts only after tasks and plan artifacts exist.

## 4. End-to-end workflow

### Phase A — Entry through FRIDAY

The user starts with:

```text
/temper-friday
```

FRIDAY then:

1. checks `.temper/friday-state.json` when relevant
2. announces current workflow state
3. classifies the request
4. proposes the leanest valid plan
5. asks for approval if execution is needed

### Phase A.5 — Brownfield discovery (existing codebase, no PRD)

When the request targets an existing codebase and no PRD exists (or no PRD covers the
requested area), FRIDAY delegates to `temper-discovery` **before** the analyst:

- `temper-discovery` runs a scope-approval loop (whole app / area / flow).
- It reverse-engineers the chosen scope AS-IS and writes `Docs/Discovery/` artifacts
  (report, ubiquitous language, coverage audit, open questions).
- FRIDAY then hands those artifacts to `temper-analyst`, whose gap report is reduced
  to the business-intent open questions the code could not answer.

For a greenfield project (no existing code), FRIDAY skips this phase and goes straight
to Phase B.

FRIDAY manages the scope-approval loop using `friday-discovery-communication`.

### Phase B — Functional definition

FRIDAY delegates to `temper-analyst`:

- **Phase 1:** create `Docs/Functional-Analysis/PRD.md`
- **Phase 2:** decompose the PRD into Features under `Plan/Features/` (Feature Map approval loop)
- **Phase 3:** create user stories inside each Feature's `User-Stories/`

FRIDAY manages the analyst's gap, Feature-Map, and ambiguity loops. The Feature-Map loop runs on
saved cycle state. The gap (Phase 1) and ambiguity (Phase 3) loops run on a durable elicitation log
that `temper-analyst` writes: FRIDAY reads the pending questions from it, asks them in batches, and
transcribes the user's answers back into it. Questions and answers are never kept in FRIDAY state.

### Phase C — Architecture

FRIDAY delegates to `temper-architect` to:

- analyze the approved requirements context
- propose architecture decisions
- gather technical clarifications only when needed
- generate architecture documents after confirmation

### Phase D — Tasking

FRIDAY delegates to `temper-tasks` to create task files under `Plan/Features/` and update
`Plan/INDEX.md`, which carries every task with its agent, dependencies, status and location.

This transforms approved design into executable work. `Plan/INDEX.md` is the execution plan —
there is no separate build-plan artifact.

### Phase E — Implementation

FRIDAY delegates task execution to one of:

- `temper-backend`
- `temper-frontend`
- `temper-tester`
- `temper-devops`

These agents resolve task context from `Plan/INDEX.md` and their task files.

### Phase F — Documentation

After implementation:

- `temper-docs` produces final project documentation

## 5. Approval model

FRIDAY requires explicit approval before starting work that creates or modifies artifacts in normal Medium or Complex flows.

Examples of approval words recognized by FRIDAY include:

- `approve`
- `approved`
- `yes`
- `proceed`
- `go ahead`
- `execute`

FRIDAY does not infer approval from vague agreement.

## 6. State model

FRIDAY uses one persistent orchestration file:

```text
.temper/friday-state.json
```

That file stores only the minimum state needed to resume safely, including:

- workflow status
- approved plan
- current step
- active specialist cycle
- next action

FRIDAY does not use that file as a transcript dump, and does not keep counters about the
conversation itself.

## 7. Session continuation model

After a specialist finishes, FRIDAY checkpoints the result and stops.

If a meaningful approved continuation exists, FRIDAY may recommend either:

- `continue here`
- `clean session`

FRIDAY judges that from the conversation in front of it — a long thread, a recovery, or a shift between materially different scopes points to `clean session`. It is a recommendation; the user decides.

## 8. Typical user journey

### New project

1. Start FRIDAY.
2. Describe the product idea.
3. Approve analyst work.
4. Approve specs.
5. Approve architecture.
6. Approve task generation.
7. Approve execution steps as FRIDAY advances through implementation.
8. Review output.
9. Generate final docs.

### Existing project change or bug

1. Start FRIDAY.
2. Describe the change or bug.
3. Let FRIDAY classify whether the request needs analysis, architecture, direct execution, or documentation.
4. Approve the proposed step.
5. Continue step by step.

### Existing project with no PRD (brownfield onboarding)

1. Start FRIDAY.
2. Ask to build a PRD / understand what the app does.
3. FRIDAY routes to `temper-discovery` and shows the detected functional areas.
4. Choose the discovery scope (whole app / area / flow).
5. Discovery produces the `Docs/Discovery/` artifacts.
6. FRIDAY hands them to `temper-analyst`, which asks only the business-intent open questions and generates the PRD.
7. Continue the normal flow (Features, specs, architecture, …), or run discovery again for another area to append via delta analysis.

## 9. What is in scope for supported documentation

This supported workflow documentation covers:

- FRIDAY
- the active TemperAI specialist agents
- the active skills those agents use
- the intended OpenCode usage model

It intentionally excludes legacy orchestrator documentation.

## 10. Related references

- [Active agents](agents.md)
- [Active skills](skills.md)
- [Human-readable skill catalog](../assets/docs/skills-catalog.md)
