---
name: friday-discovery-communication
description: >
  Discovery communication contract for FRIDAY. Load when FRIDAY delegates to
  temper-discovery, runs the scope-approval loop for a brownfield existing
  codebase, or hands the resulting Discovery artifacts to temper-analyst for
  PRD generation or delta update.
---

# FRIDAY Discovery Communication Contract

## Purpose

This skill defines the explicit working contract between FRIDAY and
`temper-discovery`. When loaded, it is authoritative for discovery-loop behavior.
`workflow/friday/state-schema` remains authoritative for shared state shape.

Use this skill when FRIDAY is:

- Detecting a **brownfield entry**: the user targets an existing codebase and no
  PRD exists (or no PRD covers the requested area).
- Delegating the first `temper-discovery` turn.
- Running the **scope-approval loop** (present detected areas → user picks scope).
- Handing completed Discovery artifacts to `temper-analyst`.

## When to route to temper-discovery

Route to `temper-discovery` before `temper-analyst` when ALL of these hold:

- The work targets an existing codebase (not greenfield).
- No `Docs/Functional-Analysis/PRD.md` exists, OR it exists but does not cover the
  requested functional area.
- The user needs functional understanding, a PRD, or specs derived from what the
  code already does.

Do NOT route to `temper-discovery` when the PRD already covers the area, the
project is greenfield, or the user only needs technical/architecture exploration
(use `temper-architect` or `explore`).

## Prompt Contract

### First Turn

Include:

- The user's request.
- The fact that this is a brownfield existing codebase with no PRD (or no PRD for
  the target area).
- The instruction to run its Step 0 scope proposal first.
- The explicit boundary: AS-IS only, never write the PRD.

Template:

```text
Mode: Brownfield discovery
Context: Existing codebase. No PRD exists for the requested area. The user wants to understand what the system currently does so a PRD can be built.
Task: Run your scope proposal (Step 0). Present the detected functional areas and stop for the user's scope choice.
Constraints: Report AS-IS only. Do not judge bug vs. intention. Do not write or modify the PRD.
```

### Subsequent Turn (after the user picks a scope)

Pass the user's scope choice back verbatim.

```text
Mode: Brownfield discovery
Context: The user chose the discovery scope below.
Scope: [whole application | area "<name>" | flow "<name>"] — exactly as the user stated it.
Task: Run the full discovery for this scope: inventory, AS-IS extraction with file:line evidence, coverage self-audit, and generate the Docs/Discovery artifacts. Emit your completion report.
Constraints: Do not exceed the approved scope without reporting the dependency first. AS-IS only. Do not write the PRD.
```

### Absolute Discovery Handoff Rules

- Always instruct the scope proposal (Step 0) before any deep reading.
- Pass the user's scope choice back exactly as received.
- Do not infer or widen the scope on the user's behalf.
- Do not ask the user technical implementation questions during this loop.
- Do not include skill names, file-load, or read/check instructions in the prompt.

## Scope-Approval Loop

The discovery loop is a **proposal-approval loop**, not a gap/ambiguity queue.

Loop:

```text
temper-discovery emits scope proposal -> FRIDAY presents detected areas as plain text -> user picks whole app / area / flow -> FRIDAY passes the choice back verbatim -> temper-discovery runs discovery and emits its completion report
```

When `temper-discovery` emits a scope proposal, FRIDAY must:

- Present the detected areas as normal text (do not reduce them to one queued question).
- Surface the three scope options (whole app / area / flow) for the user to choose.
- Pass the user's scope choice back to `temper-discovery` exactly as received.
- Persist `phase: "discovery"`, `cycle_type: "scope-approval"`, and
  `waiting_for: "scope-approval"`.
- Not pick, merge, or narrow the scope on the user's behalf.

Exit condition: the discovery cycle ends only when `temper-discovery` emits its
completion report and the `Docs/Discovery/` artifacts exist.

## Handoff to temper-analyst

After discovery completes, FRIDAY delegates to `temper-analyst` (Phase 1) using
`friday-analyst-communication`. The Discovery artifacts are the analyst's input:

- Prime the analyst with the existence and location of `Docs/Discovery/` as the
  functional input (in plain language — no load/read instructions in the prompt).
- The analyst carries code-proven behavior into the PRD and only asks the user the
  `open-questions.md` items (business intent) as its gap report.
- If a `Docs/Functional-Analysis/PRD.md` already exists (incremental scope), the
  analyst enters through its Phase 1.2 delta analysis and appends the new area.

FRIDAY never lets `temper-discovery` write or update the PRD, and never collapses
discovery and analyst work into one specialist session.

## Required Discovery Cycle State

When `active_cycle.agent` is `temper-discovery`, persist:

- `phase: "discovery"`.
- `cycle_type: "scope-approval"`.
- `waiting_for: "scope-approval" | "discovery-run"`.
- `last_report_type: "scope-proposal" | "discovery-completion"`.
- `question_origin: "discovery"`.
- The proposed area list and the user's chosen scope (as plain text) — no queue.
- `cycle_count`.

## Parse Fallback

If the scope proposal cannot be parsed into clear area options:

- Present the proposal as plain text.
- Set `waiting_for: "manual-review"`.
- Set `pending_interaction.interaction_type: "parse-fallback"` and
  `surface_via: "plain-text"`.
- Store `resume_hint` and `fallback_reason`.
- Wait for the user's direct scope reply or a rerun decision.
