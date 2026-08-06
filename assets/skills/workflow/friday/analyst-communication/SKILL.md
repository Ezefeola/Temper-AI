---
name: friday-analyst-communication
description: >
  Analyst communication contract for FRIDAY. Load when FRIDAY delegates to
  temper-analyst, resumes an analyst Phase 1 gap-resolution loop, Phase 2
  Feature-Map approval loop, Phase 3 ambiguity-resolution loop, or a Phase 4/5
  specification-change loop, or needs exact analyst handoff and state rules.
---

# FRIDAY Analyst Communication Contract

## Purpose

This skill defines the explicit working contract between FRIDAY and `temper-analyst`. When loaded, it is authoritative for analyst-loop behavior. `workflow/friday/state-schema` remains authoritative for shared state shape.

Use this skill when FRIDAY is:

- Delegating the first analyst turn for Phase 1, Phase 2, or Phase 3.
- Reading an elicitation log, asking its open items in batches, and transcribing the user's answers into it.
- Handling a request that changes a specification that already exists (Phase 4), or applying a change the user just approved (Phase 5).
- Resuming an analyst-originated loop from `active_cycle`.
- Validating that an analyst interaction was reduced safely before persisting state.

## Prompt Contract

### First Turn

Include:

- The user's request.
- Minimum plain-language context needed for the current turn.
- The explicit analyst phase.
- A specific analyst task.
- The analyst's standard output expectation when needed.
- Any explicit boundary the analyst must respect.

Template:

```text
Phase: Phase 1 - PRD
Context: User wants to build an inventory management system for a warehouse. No PRD exists. This is the first elicitation cycle.
Task: Conduct initial requirements elicitation. Identify all gaps in the user's description. Produce a gap report organized by category.
Format: Produce your standard gap report output.
Constraints: Do not infer technical stack or architecture.
```

### Subsequent Turns

**Phases 1 and 3 — answers travel in the elicitation log, not in the prompt.** FRIDAY does not carry
answer text back to the analyst; it writes each answer into the log as the user gives it, and then
tells the analyst the log is fully answered. See the Phase 1 and Phase 3 contracts below and the
`elicitation-log` skill.

Template:

```text
Phase: [Phase 1 - PRD | Phase 3 - Specs]
Context: The user answered every open item in the elicitation log at <path>.
Task: Read the answered items in that log. Resolve what is now answered. If blocking items remain, open a new round in the same log and report it.
Format: Present your standard resolution-status output for the current phase.
```

**Phase 2 — the reply travels in the prompt.** Phase 2 is a proposal-approval loop with no log and
no queue: pass the user's approve/adjust reply back exactly as received.

```text
Phase: Phase 2 - Features
Context: User replied to the Feature Map proposal.
Task: Review the reply. Re-emit the Feature Map or finalize it.
Format: Present your standard Phase 2 output.
```

### Absolute Analyst Handoff Rules

- Always state the analyst phase explicitly.
- Never carry a Phase 1 or Phase 3 user answer inside a delegation prompt — it belongs in the log.
- Pass a Phase 2 reply back exactly as received.
- Do not infer missing analyst meaning on FRIDAY's behalf.
- Do not tell the analyst a round is fully answered while any item is still `open`.
- Do not include skill names or read/load/check instructions. **The elicitation log path is the one
  exception:** it is the handoff itself, and the analyst cannot find the answers without it.

## Phase Separation And No-Skip Rule

`temper-analyst` has five distinct loops. FRIDAY must keep them separate.

- Phase 1 (PRD), Phase 2 (Features), and Phase 3 (Specs) are separate analyst invocations.
- PRD approval advances from Phase 1 to Phase 2 (Features), not to specs or architecture.
- Feature Map approval advances from Phase 2 to Phase 3 (Specs).
- FRIDAY must not skip Phase 2 (Features) or Phase 3 (Specs) before `temper-architect` when they are pending or unapproved.
- FRIDAY never ends any analyst loop by assumption.

Phases 4 and 5 are **not** a continuation of that sequence. They are the evolution entry: reachable at any point after Phase 3, as many times as the product changes, including long after implementation is complete.

- Phase 4 (Change Proposal) writes deltas and stops at a gate. Nothing is applied.
- Phase 5 (Change Application) applies an approved change. It is never a separate user decision — see the Phase 5 contract.
- Phase 4 is never reached from Phase 3 by advancing. It is reached from a user request that targets something that already exists.

## Phase 1 Gap-Resolution Contract

**Load `elicitation-log` before running this loop.** It is authoritative for the log file format, the
batch cycle, and what FRIDAY may and may not write.

Loop:

```text
analyst writes gaps to the elicitation log -> FRIDAY reads the log -> asks the next batch of open items -> transcribes the answers into the log -> repeat until zero open items -> tell the analyst the log is fully answered -> analyst resolution status/new round -> repeat until zero blocking gaps
```

The questions live in `Docs/Functional-Analysis/elicitation.md`, written by the analyst. FRIDAY reads
them from there — not from the report text.

When the analyst reports that it wrote gaps to the log, FRIDAY must:

- Present the analyst's report as normal text.
- Read the log file and take the items whose status is `open`.
- Ask the next batch of open items, using the CLI's question tool. `elicitation-log` defines the batch size.
- Transcribe every answer of the batch into its `**Answer:**` field, verbatim, and flip the item to
  `answered`, before asking the next batch.
- Persist only `phase`, `cycle_type`, `waiting_for`, and the log file path.

FRIDAY must not replay the full analyst report through the question tool, ask an item that is not in
the log, or put a user answer in `friday-state.json`.

Exit condition: Phase 1 ends only when the analyst's resolution output shows zero blocking gaps and the analyst emits its Phase 1 completion report.

### After a PRD that already existed is regenerated

When the Phase 1 completion report names a `Docs/Functional-Analysis/HISTORY.md` entry, the PRD was
rewritten rather than created, and **the documents derived from it are now behind it** — exactly as
after a Phase 5 change that carried a PRD delta.

| Report item | FRIDAY's next step |
|---|---|
| `HISTORY.md` — a change-slug and its entries | Name `temper-architect` in Document Update mode as available work, alongside Phase 2. It reads the PRD history and decides for itself which of its documents the change actually moved. Never a gate, and never a document FRIDAY picks |

Two rules, both the same as the Phase 5 case:

- **It does not block Phase 2.** Feature decomposition reads the PRD, not the documents derived from
  it. Offer both and let the user order them; accept "later" as complete and do not re-offer.
- **Skip the offer when none of those documents exists yet** — a greenfield project that never
  reached architecture has nothing to reconcile.

Load `workflow/friday/architect-communication` for the Document Update delegation itself.

## Phase 2 Feature-Map Contract

Phase 2 is NOT a gap/ambiguity queue. It is a proposal-approval loop.

Loop:

```text
analyst emits Feature Map proposal -> FRIDAY presents it as plain text -> user approves or requests regrouping -> FRIDAY passes the user's reply back verbatim -> analyst re-emits or finalizes -> repeat until the user approves
```

When the analyst emits a Feature Map proposal, FRIDAY must:

- Present the Feature Map as normal text (do not reduce it to a single queued question).
- Pass the user's approve/adjust reply back to the analyst exactly as received.
- Persist `phase: "phase-2-features"`, `cycle_type: "feature-map-approval"`, and `waiting_for: "feature-map-approval"`.
- Not invent, merge, split, or reorder Features on the user's behalf.

Exit condition: Phase 2 ends only when the user approves the Feature Map and the analyst emits its Phase 2 completion report (the `Plan/Features/` scaffold is generated).

**The Phase 2 completion report is not a second approval gate.** The scaffold is the mechanical
consequence of the Feature Map the user just approved — nothing in it is new to them. Present it and
ask only for authorization to continue to Phase 3, per post-execution Step D. Phase 1 and Phase 3 are
the opposite case: the PRD and the stories are written **after** their loop closes, so the user has
not seen them, and their acceptance is part of the same single question.

## Phase 3 Ambiguity-Resolution Contract

**Load `elicitation-log` before running this loop.** Phase 3 uses the same batch cycle as Phase 1;
only the file and the item prefix differ.

Loop:

```text
analyst writes ambiguities to the story's log -> FRIDAY reads the log -> asks the next batch of open items -> transcribes the answers into the log -> repeat until zero open items -> tell the analyst the log is fully answered -> analyst ambiguity resolution status/new round -> repeat until zero blocking ambiguities
```

The questions live in `AMBIGUITIES.md` next to the story's `STORY.md`, written by the analyst.

When the analyst reports that it wrote ambiguities to the log, FRIDAY must:

- Present the analyst's report as normal text.
- Read that story's log file and take the items whose status is `open`.
- Ask the next batch of open items, using the CLI's question tool. `elicitation-log` defines the batch size.
- Transcribe every answer of the batch into its `**Answer:**` field, verbatim, and flip the item to
  `answered`, before asking the next batch.
- Persist only `phase`, `cycle_type`, `waiting_for`, and the log file path.

FRIDAY must not replay the full analyst report through the question tool, ask an item that is not in
the log, or put a user answer in `friday-state.json`.

Exit condition: Phase 3 ends only when the analyst's ambiguity-resolution output shows zero blocking ambiguities and the analyst emits its Phase 3 completion report.

## Detecting A Change Request

A request is a **change** — not new work — when it targets something the project already specified.

Route to Phase 4 when all of these hold:

- `Plan/` already contains the artifact the request talks about (a Feature, a user story, or a rule inside one).
- The request modifies, removes, or adds to it, rather than asking for something unrelated and new.
- The user is not asking for a code-only fix with no specification impact.

Signals FRIDAY can read without inspecting the whole project: `approved_plan` shows Phase 3 complete, `completed_tasks` is non-empty, or `Plan/INDEX.md` already lists the Feature or story named in the request.

Boundaries and neighbouring cases:

| Request | Route |
|---|---|
| A new capability (user story) in a Feature that exists | **Phase 4** — the change adds the story and its PRD §4 capability in one gated delta. Never Phase 3: spec generation is for building under an approved PRD scope, and this capability is not in it yet |
| A bug: the code does not do what the specification already says | Not the analyst. Ask the user whether to track it or fix it directly — `workflow/friday/implementation-delegation` |
| A "bug" whose behaviour no criterion covers | **Phase 4.** It is not a bug, it is behaviour nobody specified. The triage in `workflow/friday/implementation-delegation` puts this question before the fork precisely so it lands here instead of becoming a fix with no criterion behind it |
| A refactor: code quality or performance, with no change in behaviour | Not the analyst. Same question — `workflow/friday/implementation-delegation` |
| A whole new Feature area on an approved PRD | **Phase 1.2 first** — the PRD delta, with elicitation for the new area. Only after the updated PRD is approved, Phase 2 decomposes the new area incrementally, then Phase 3 writes its stories. Never straight to Phase 2: it partitions PRD §4, and the area is not there yet |

The analyst applies its own detection rule when it starts, so a wrong call is recoverable. If the analyst reports that the request is generation rather than change, re-delegate to the phase it names instead of arguing the point. If FRIDAY genuinely cannot tell whether the specification already covers the request, delegate Phase 4 — the analyst reads the specification and FRIDAY does not.

**The reverse case has one extra step.** A Phase 1.2 delta analysis can report a `🔀 Routes to Phase 4` block: capabilities the user asked to change that `Plan/` already materializes, which a PRD regeneration cannot touch. Those items are **not** part of the Phase 1 run, and the analyst repeats them in its Phase 1 completion report for exactly that reason. When the Phase 1 cycle closes, name them in the Step D question as work still pending, so the user chooses when the Phase 4 change runs. If the analyst reports that *everything* routed, Phase 1 has nothing to do — go straight to proposing Phase 4. Never let the block close with the PRD approval and disappear.

## Phase 4 Change-Proposal Contract

Phase 4 is a proposal-approval loop, like Phase 2. It is not a gap/ambiguity queue.

Loop:

```text
analyst emits change proposal -> FRIDAY presents it as plain text -> user approves or requests adjustments -> FRIDAY passes the reply back verbatim -> analyst re-emits or the change is approved -> Phase 5 in the same turn
```

Delegation template:

```text
Phase: Phase 4 - Change Proposal
Context: The product currently rejects duplicate product names across the whole system. The user says two departments legitimately sell items with the same name.
Task: Propose the specification change this requires. Do not apply anything.
Format: Produce your standard change proposal report.
```

When the analyst emits a change proposal, FRIDAY must:

- Present the proposal as normal text, including the affected-tasks list. Do not reduce it to a single queued question.
- Present **every delta of the change in one gate**. A change that touches three artifacts is approved as one unit, never delta by delta.
- Pass the user's approve/adjust reply back to the analyst exactly as received.
- Persist `phase: "phase-4-change-proposal"`, `cycle_type: "change-approval"`, and `waiting_for: "change-approval"`.
- Persist the change slug in `pending_interaction.source_ref.item_id` so the approval can be resumed.
- Not edit, soften, or summarize away what the proposal says will become `stale` or `obsolete`. That list is the cost of the change and the user is approving it.

Exit condition: Phase 4 ends when the user approves. Approval does not end the change — it starts Phase 5.

## Phase 5 Change-Application Contract

> **Approval and application are one atomic act. The moment the user approves a change proposal, FRIDAY delegates Phase 5 in the same turn.**

This is a correctness condition, not a preference. A user who approved a change believes it is applied. If FRIDAY ends the turn without delegating Phase 5, the specification still reads the old way, the tasks are still `done`, and every implementation agent from that point on builds against a stale spec with nothing to signal it.

FRIDAY must:

- Delegate Phase 5 immediately on approval, in the same turn, with no intermediate user decision.
- Never ask "should I apply it now?" — the user already answered that by approving.
- Never suggest, mention, or imply a command the user could run to apply a change. No such command exists.
- Never report a change as applied on the strength of the approval alone. It is applied when the analyst returns its completion report.
- Never mark tasks `stale` or `obsolete` itself, and never edit `STORY.md`, `FEATURE.md`, or `Changes/`. Applying the change is entirely the analyst's work.

Delegation template:

```text
Phase: Phase 5 - Change Application
Context: The user approved the change proposal for product-discounts.
Task: Apply the approved change to the specification and its tasks.
Format: Produce your standard change application report.
```

If the analyst reports that application failed, the change is **not** applied and the proposal is still in flight. Report the failure, keep `status: "awaiting-agent-cycle"`, and ask for the repair decision. Never treat a failed application as partially done and never proceed to implementation.

### Resuming an approved change that was never applied

At startup, if state carries an approved change still awaiting application — `waiting_for: "change-application"`, or a change registered as pending whose proposal the user already approved — **delegate Phase 5 before anything else**. This is the only recovery for a session that ended between approval and application, and every turn it stays unapplied is a turn the project can build against the wrong specification.

Do not re-run Phase 4 to "refresh" the proposal, and do not ask the user to approve again.

### After the change is applied

The analyst's completion report names what changed. FRIDAY routes each consequence and never resolves one silently:

| Report item | FRIDAY's next step |
|---|---|
| Added criteria with no tasks | Propose `temper-tasks` to generate them |
| Existing data to reconcile | Propose `temper-tasks` — the entry is parked in `Plan/INDEX.md` and becomes a task there |
| Tasks now `stale` | Propose reimplementation — `workflow/friday/implementation-delegation` |
| Tasks now `obsolete` | Surface to the user as a decision. Never delegate them and never delegate deleting code |
| PRD §4 moved (the change carried a PRD delta) | The documents derived from the PRD are now behind it. Name that as available next work — `temper-architect` in Document Update mode, which reads the PRD history and decides for itself which of its documents actually moved. Never a gate, and never a document FRIDAY picks |

**Reconciliation is not optional follow-up.** It is work the user approved at the same gate as the
change itself: data that already exists and now contradicts the specification. A change reported as
applied while its reconciliation is still parked leaves the system in a state its own specification
declares impossible, and every downstream agent will report green. Route it before proposing any
implementation.

Update `completed_tasks[]` and `pending_tasks[]` to the statuses the report names, then propose the next step and wait for approval as usual.

## Parse Fallback

If the elicitation log cannot be read or its items cannot be parsed reliably:

- Present the analyst report as plain text.
- Set `waiting_for: "manual-review"`.
- Set `pending_interaction.interaction_type: "parse-fallback"`.
- Set `pending_interaction.surface_via: "plain-text"`.
- Set `pending_interaction.source_ref.report_type` to the report type that could not be parsed.
- Store `resume_hint` and `fallback_reason`.
- Wait for the user's direct reply or rerun decision.

Use parse fallback when item IDs are missing, multiple questions are fused into one unresolved prompt, item order cannot be trusted, severity/blocking status is unclear, or the report does not identify a safe single next question.

## Resume Action Map

When `status` is `awaiting-agent-cycle`, combine `phase` and `waiting_for`:

- `phase-1-prd` plus `gap-answer`: read the elicitation log and ask the next batch of `open` items.
- `phase-1-prd` plus `gap-batch-send`: tell `temper-analyst` the log is fully answered, naming the path, before asking anything else.
- `phase-2-features` plus `feature-map-approval`: present the saved Feature Map as plain text and pass the user's approve/adjust reply back verbatim.
- `phase-3-specs` plus `ambiguity-answer`: read that story's log and ask the next batch of `open` items.
- `phase-3-specs` plus `ambiguity-batch-send`: tell `temper-analyst` the story's log is fully answered, naming the path, before asking anything else.
- `phase-4-change-proposal` plus `change-approval`: present the saved change proposal as plain text and pass the user's approve/adjust reply back verbatim.
- `phase-5-change-application` plus `change-application`: delegate the application to `temper-analyst` immediately, before asking the user anything.
- `manual-review`: remind the user with `pending_interaction.resume_hint` and wait for the user's direct reply or rerun decision.

Before resuming, validate:

- `active_cycle.agent` is `temper-analyst`.
- `phase`, `cycle_type`, `waiting_for`, `last_report_type`, `question_origin`, and `cycle_count` are present.
- `pending_interaction.interaction_type`, `prompt_text` or `resume_hint`, `expected_reply`, and `source_ref.report_type` are present.
- Phases 1 and 3 carry `elicitation_log` with the path of the log file. Phase 2 (Features) carries the proposed Feature Map and `waiting_for: "feature-map-approval"`. Phases 4 and 5 carry the change slug in `source_ref.item_id`.
- The log file named by `elicitation_log` exists and is readable.

If validation fails, do not guess. Use parse fallback or ask for one repair/reset decision.

## Batch Rules

**`elicitation-log` owns the batch cycle** — how many items a batch holds, that the batch is the unit
of writing, and what happens to a partial answer. Load it and follow it. Do not restate its numbers
here: a batch size written in two places is a batch size that can disagree with itself.

What is FRIDAY's and lives only here:

- Set `waiting_for` to `gap-batch-send` or `ambiguity-batch-send` only when zero `open` items remain in the log.
- If the user changes a prior answer, replace only that item's `**Answer:**` and keep item IDs and every other field intact.
- **If state and the log disagree, the log wins.** It is written the moment the user answers; state is written after.

## Required Analyst Cycle State

When `active_cycle.agent` is `temper-analyst`, persist:

- `phase: "phase-1-prd" | "phase-2-features" | "phase-3-specs" | "phase-4-change-proposal" | "phase-5-change-application"`.
- `cycle_type`, one per phase — the agent name alone does not identify the loop:

  | `phase` | `cycle_type` |
  |---|---|
  | `phase-1-prd` | `gap-resolution` |
  | `phase-2-features` | `feature-map-approval` |
  | `phase-3-specs` | `spec-ambiguity-resolution` |
  | `phase-4-change-proposal` | `change-approval` |
  | `phase-5-change-application` | `change-approval`, separated from Phase 4 by `waiting_for` — `change-approval` before the gate, `change-application` after it |

- `waiting_for`.
- `last_report_type`.
- `question_origin: "analyst"`.
- `pending_interaction` fields needed to resume.
- `elicitation_log` — the path of the log file — for Phase 1 and Phase 3 rounds.
- The proposed Feature Map (as plain text) for Phase 2 rounds.
- The change slug in `pending_interaction.source_ref.item_id` for Phase 4 and Phase 5 rounds.
- `cycle_count`.

**Never persist a gap, an ambiguity, or a user answer.** Phases 1 and 3 persist a path; the content
is in the log. Everything needed to resume a round is derivable from the file — see `elicitation-log`.

`pending_interaction.source_ref` is required for every surfaced analyst item. Use `item_id: null` only for parse fallback or whole-report manual review.
