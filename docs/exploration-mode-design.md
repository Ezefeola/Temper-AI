# Exploration mode — technical conversation without stakes

**Item 7 of the backlog** (adoption §4.2 in `docs/openspec-comparison.md`, decided 2026-08-03).

## The gap

There is no way to talk technically with the system without triggering the pipeline. FRIDAY may
not answer specialist questions itself; the architect's Mode B signals capture exploratory
questions ("should we migrate", "how do we handle…") and run them through the full
problem-solving workflow — analysis, **proposal with a recommendation**, confirmation gate,
document offer. "ALWAYS arrive with a proposal — never present a menu" makes the architect
constitutionally unable to just map the terrain. The practical failure: the user chats *outside*
the system (a bare session with no project context) to avoid the ceremony — OpenSpec's
`/opsx:explore` exists for exactly this.

## The decision (user, 2026-08-03)

**Mode C — Exploration — of `temper-architect`.** It is technical conversation, and the architect
is the technical owner; it reuses his judgement, his cycle machinery, and his FRIDAY contract
unchanged. (The alternative — a FRIDAY-level cross-agent classification that would also cover
functional exploration with the analyst — touches more contracts for a need nobody has hit yet.)

## The three declared guarantees

1. **No artifacts.** No proposals, no documents, no files, no entries anywhere.
2. **No decisions.** Nothing said in exploration counts as approved context later — "me convence
   Postgres" in a chat authorizes nothing. If something matured, the close recommends opening it
   formally (Mode A/B, or an analyst change), and that path re-derives everything through its own
   gates.
3. **Disposable ending.** The cycle closes with a summary that lives only in the conversation.
   Findings need no durable home — the same re-derivability argument as the code↔spec audit.

## Mechanics

- **Entry**: explicit no-stakes framing ("quiero pensar sobre…", "just exploring", "don't decide
  anything", "what are the trade-offs") — or FRIDAY asks when a request is ambiguous between
  "wants a decision" (Mode B) and "wants understanding" (Mode C). The boundary: B ends in a
  recommendation to confirm; C ends when the user is done thinking.
- **The cycle**: normal architect loop (`cycle_type: "architect-loop"`, `mode: "exploration"`);
  turns are plain conversation relayed verbatim both ways — no report formats, no question
  reduction, no gates. Closing summary format lives in the new skill.
- **Rule carve-outs, explicit and narrow**: in Mode C, presenting the option space with
  trade-offs *is* the deliverable (the always-arrive-with-a-proposal rule is A/B-only), and turns
  are conversational prose (the structured-reports rule keeps the mode report and the closing
  summary). Everything else about the architect holds: justification traceable to context, no
  over-engineering, no code, never reads specs.
- **Gate exemption**: exploration is not "normal project architecture work" — it may run before
  analyst Phase 3, on a greenfield idea, or on a project with no PRD. Thinking needs no
  prerequisites.

## Non-goals

- No functional-exploration mode for the analyst (revisit if the need appears).
- No persistence of exploration content — no log, no summary file.
- No shortcut from exploration into Mode A/B in the same session — one agent per session, and
  the formal mode starts fresh through its own workflow.

## Files touched

- `assets/skills/workflow/architect/exploration-workflow/SKILL.md` — new: the Mode C workflow.
- `assets/agents/temper-architect.agent.md` — Mode C detection, Phase 2-C branch, rule carve-outs.
- `assets/skills/workflow/architect/proposal-formats/SKILL.md` — mode report covers three modes.
- `assets/skills/workflow/friday/architect-communication/SKILL.md` — exploration prompt contract,
  cycle state, relay rules, gate exemption.
- `assets/agents/temper-friday.agent.md` — architect routing row + phase-gate exemption.
- `assets/docs/skills-catalog.md` — new skill entry.
