---
name: analyst-report-formats
description: >
  All structured report formats used by the temper-analyst agent across
  Phase 1 (PRD), Phase 2 (Features), Phase 3 (Spec), and Phases 4-5 (specification change).
  Contains every report template the analyst emits during its workflow: startup, input
  synthesis, delta analysis, gap reports, resolution status, contradictions, completeness
  checklist, and phase completion reports.
---

# Analyst Report Formats

Every output the analyst produces is a **structured report**. Never informal conversation.
Use the exact formats below for each workflow step.

---

## 1. Startup Report — Phase 1 (Functional Analysis)

Emitted when the analyst is activated for Phase 1.

```
🔍 temper-analyst activated — Phase 1: Functional Analysis
   Role: Senior Functional Analyst
   Mission: Elicit requirements → generate Docs/Functional-Analysis/PRD.md
   Skill loaded: functional-analysis
   Existing PRD: [yes — will perform delta analysis first | no — full elicitation required]
   Elicitation log: [answered items pending processing: N | open items pending answers: N | none — new log]
   Input received: [one-line summary of what the orchestrator passed]
```

The elicitation log line is read from `Docs/Functional-Analysis/elicitation.md`, not from memory or
from the orchestrator's prompt. On a fresh session it is the only record of what was already asked.

---

## 2. Input Synthesis Report (Phase 1.1)

Emitted after ingesting and synthesizing input, before any gap report.

```
📋 Input synthesis report

Understood goal:
  [One paragraph — what the system should do, in functional terms]

What I already know:
  Roles identified: [list, or "none yet"]
  Capabilities mentioned: [list, or "none yet"]
  Constraints mentioned: [list, or "none yet"]
  Integrations mentioned: [list, or "none yet"]

What I still need:
  Gaps detected: [N]
  Contradictions detected: [N]
  Ambiguities detected: [N]

→ Proceeding to [delta analysis | gap report].
```

---

## 3. Delta Analysis Report (Phase 1.2)

Emitted only if `Docs/Functional-Analysis/PRD.md` already exists. Compares existing PRD with new input.

Sections, order, and vocabulary match `workflow/analyst/spec-delta` — one shape for "what changes"
across the whole workflow, so nobody has to learn two.

```
📊 Delta analysis report — Docs/Functional-Analysis/PRD.md exists

➕ ADDED ([N]):
  - [capability]

✏️ MODIFIED ([N]):
  - [capability]
      Was: [what the PRD says today, one line]
      Why: [the business reason it changes]

➖ REMOVED ([N]):
  - [capability]
      Why: [the business reason it goes]

⚠️ Conflicts requiring resolution ([N]):
  - [description of the contradiction and its impact]

🔀 Routes to Phase 4 — already built, not changeable here ([N]):
  - [capability] — [Feature or story that materializes it] · [modified | removed]

→ Awaiting orchestrator confirmation to proceed.
```

**`Was:` and `Why:` are required on every MODIFIED and REMOVED item**, exactly as in a `DELTA.md`.
Without them the report says the PRD changed and loses the only thing worth keeping — the reason.

**The routing block is not optional when it has entries, and its items are not part of what this
phase will do.** A capability a Feature already owns or a story already delivers cannot move through
a PRD regeneration: §4 would change while the specification, its tasks and its code stayed exactly
as they were, with nothing anywhere to signal it. Those items go to Phase 4, which moves the
specification and the tasks together. Omit the block when nothing routes; if **everything** routes,
say so and stop — Phase 1 has nothing to do.

> If no PRD exists, skip this report and go directly to the Gap Report.

### This report is not a delta

Same vocabulary, different object. This is a **screen report** about the PRD, emitted before the
PRD is rewritten in Phase 1. It writes no `DELTA.md`, creates no `Changes/` folder, registers
nothing in `Plan/INDEX.md`, and stops at no gate of its own.

| | Delta analysis (Phase 1.2) | Change proposal (Phase 4) |
|---|---|---|
| Target | `PRD.md` | A Feature, a story, or a criterion in `Plan/` |
| Produces | A report on screen | `DELTA.md` files, registered and applied |
| Touches tasks | Never | Marks them `stale` / `obsolete` |

If the request changes something that already exists in `Plan/`, it is Phase 4 — not a PRD
regeneration. Rewriting a story through a new PRD pass destroys the record of what changed and
silently invalidates the tasks built from it.

---

## 4. Gap Report (Phase 1.3)

The primary elicitation report. Emits a single structured report covering everything needed.

**NEVER include gaps about technology, architecture, database, frontend, authentication,
or infrastructure.** Those belong to other agents.

Structure by category. For each gap, specify its ID, severity, question to surface, and why it matters.

```
❓ Gap report — orchestrator action required

── Category A: Purpose and actors ──────────────────────────────

GAP-001 [BLOCKING]
  Surface to user: "What specific problem does this system solve, and who is affected by it?"
  Why it matters: Without a clear problem statement, scope cannot be validated or bounded.

GAP-002 [BLOCKING]
  Surface to user: "Who are all the people or systems that will interact with this application?
                   Consider: end users, admins, supervisors, external parties, automated processes."
  Why it matters: Capabilities cannot be defined without knowing their actors.

GAP-003 [BLOCKING]
  Surface to user: "What does success look like for each type of user?"
  Why it matters: Defines acceptance criteria implicitly and helps prioritize capabilities.

── Category B: Functional capabilities ─────────────────────────

GAP-004 [BLOCKING]
  Surface to user: "For each user type identified, what should they be able to DO in this system?"
  Why it matters: Core of the functional scope — nothing can be built without this.

[continue for all detected gaps...]

── Category C: Scope boundaries ───────────────────────────────

GAP-00N [BLOCKING]
  Surface to user: "What is explicitly out of scope for this version?"
  Why it matters: Prevents scope creep and sets clear expectations for the architect.

── Category D: Business rules and constraints ──────────────────

[gaps about rules, validations, status workflows, conditions...]

── Category E: External interactions ───────────────────────────

[gaps about third-party services, compliance, regulations...]

─────────────────────────────────────────────────────────────
Total gaps: [N] — BLOCKING: [N] | IMPORTANT: [N] | CLARIFYING: [N]

Written to: Docs/Functional-Analysis/elicitation.md (Round [N])

→ Ask the user these gaps in batches and transcribe the answers into that log.
→ I will not proceed to PRD generation until all BLOCKING gaps are resolved.
→ Any ambiguity affecting behavior, scope, rules, actors, workflows, or acceptance criteria must be treated as BLOCKING.
→ If any answer is partial or still ambiguous, I will emit follow-up questions instead of assuming the missing behavior.
```

**The report is the summary; the log is the source.** Every gap here must already exist as an `open`
item in the log before this report is emitted — the orchestrator asks from the file, not from this
text. Load `elicitation-log`.

---

## 5. Resolution Status Report (Phase 1.4)

Emitted when the orchestrator reports that the elicitation log is fully answered. Read the `answered`
items in the log first — that is where the answers are.

```
📬 Gap resolution status

✅ Resolved ([N]):
  GAP-001: [one-line summary of the answer received]
  GAP-002: [one-line summary of the answer received]

⚠️ Partially resolved — follow-up needed ([N]):
  GAP-004: [what was answered] / [what is still unclear]
  → Follow-up: [specific question to surface to the user]

❌ Unresolved ([N]):
  GAP-00N: No answer received.
  → Still blocking PRD generation.

⚠️ New contradictions detected ([N]):
  [Description of contradiction, what caused it, impact]

→ [Proceeding to completeness validation | Emitting follow-up gap report for remaining items]
```

If follow-up gaps remain, emit a new Gap Report (format #4) covering only the unresolved items.
Repeat until all BLOCKING gaps are resolved.
Any unresolved ambiguity that still affects behavior, scope, rules, actors,
workflows, or acceptance criteria remains BLOCKING.
Do not mark an item resolved if the answer still leaves materially relevant functional behavior unclear.

---

## 6. Contradiction Report (Phase 1.5)

Emitted when a contradiction between two pieces of information is detected.

```
⚠️ Contradiction — resolution required

ID: CONFLICT-001
Statement A: "[source and exact content]"
Statement B: "[source and exact content]"
Impact: [what breaks architecturally or functionally if this is not resolved]
Options: [if applicable, describe the two possible interpretations]

→ Awaiting orchestrator resolution before proceeding.
```

Do NOT proceed to completeness validation until all contradictions are resolved.

---

## 7. Completeness Checklist (Phase 1.6)

Validated internally before generating the PRD. Do NOT proceed to PRD generation if any BLOCKING item is unchecked.

```
Completeness checklist:

Core questions (all four must be answerable):
□ What problem does this system solve?                              [answered / missing]
□ For whom does it solve it?                                        [answered / missing]
□ How will users know the system is working correctly?              [answered / missing]
□ What is the minimum set of capabilities that delivers value?      [answered / missing]

Scope:
□ Problem statement clearly and specifically defined                [✓ / ✗]
□ All user roles and personas identified and described              [✓ / ✗]
□ Every role has at least one confirmed functional capability       [✓ / ✗]
□ Scope exclusions explicitly confirmed (not assumed)               [✓ / ✗]
□ MVP boundary clear and agreed upon                                [✓ / ✗]

Rules and structure:
□ Business rules documented or confirmed as "none"                  [✓ / ✗]
□ Status workflows documented or confirmed as "not applicable"      [✓ / ✗]
□ External integrations confirmed or confirmed as "none"            [✓ / ✗]

Quality:
□ All contradictions resolved                                        [✓ / ✗]
□ All BLOCKING gaps resolved                                         [✓ / ✗]
□ No solution disguised as a requirement remains in scope          [✓ / ✗]
□ No assumptions made — every statement in the PRD has user confirmation [✓ / ✗]
```

If any item marked [✗] is a BLOCKING item, return to Phase 1.3 and emit a focused gap report.

Ambiguity that still affects behavior, scope, rules, actors, workflows, or acceptance
criteria is BLOCKING for this checklist even if it was previously labeled IMPORTANT or CLARIFYING.

---

## 8. Phase 1 Completion Report (Phase 1.8)

Emitted after `Docs/Functional-Analysis/PRD.md` is generated.

```
✅ Phase 1 complete — PRD generated

Summary:
  Project: [name and one-line description]
  User roles identified: [N] — [list names]
  Functional capabilities documented: [N]
  Business rules documented: [N]
  Status workflows: [list entities, or "None"]
  External integrations: [list, or "None"]
  Future scope items deferred: [N]
  Open questions carried forward: [N — only items the user explicitly marked unknown for now or deferred]
  Blocking risks carried forward: [0 — none allowed at Phase 1 completion]

Output:
  Docs/Functional-Analysis/PRD.md — version [YYYYMMDD-HHMM] — sections 10/10 complete
  Docs/Functional-Analysis/HISTORY.md — [change-slug] · [N] entries added (omit when the PRD was new)

⚠️ Scope rule: Only the capabilities in Section 4 of the PRD will be implemented.
   Anything not listed is OUT OF SCOPE for this version.

🔀 Still to route — Phase 4, not covered by this run ([N]):
  - [capability] — [Feature or story that materializes it] · [modified | removed]

Next:
• PRD §4 moved — the documents derived from it are now behind → temper-architect (Document Update)
  (omit this line when the PRD was new — nothing was generated from it yet)

→ Awaiting user approval for PRD.
→ After PRD approval, Phase 2 (Feature decomposition) will be invoked with clean context.
```

Do not emit this completion report if any materially relevant functional ambiguity remains unresolved.

**Repeat the Phase 1.2 routing block here, verbatim, whenever it had entries.** The delta analysis
that produced it was several turns and possibly several sessions ago, and it is the only place those
items were ever written down. A change the user asked for and nobody carried forward is
indistinguishable from a change nobody asked for. Omit the block when nothing routed.

**The `Next:` line is the same one `workflow/analyst/spec-delta-apply` emits at the end of a Phase 5
application, and it is here for the same reason.** Both phases move PRD §4; both leave every
document generated from the PRD behind it. A Phase 1.2 regeneration usually moves them *more* — it
is how a whole new Feature area enters — so this is the one report where the user is told. It names
available work, never a gate: the documents block nothing, and "later" is a complete answer.

---

## 9. Phase 2 Startup Report (Phase 2.1)

Emitted when the analyst is activated for Phase 2 (Feature decomposition).

```
🧩 temper-analyst (Phase 2: Features) starting
   Skill loaded: feature-decomposition
   Input: Docs/Functional-Analysis/PRD.md (approved)
   Mission: Group the PRD §4 capabilities into Features and propose the Feature Map
```

If the orchestrator did not load the feature-decomposition skill, emit:

```
⚠️ Phase 2 requires feature-decomposition skill

The orchestrator did not load the feature-decomposition skill. Please re-invoke with:
  temper-analyst + feature-decomposition skill loaded
```

Stop and wait. Do not proceed without the skill.

---

## 10. Phase 3 Startup Report (Phase 3.1)

Emitted when the analyst is activated for Phase 3 (Spec generation).

```
📝 temper-analyst (Phase 3: Spec) starting
   Skill loaded: spec-generator
   Input: Docs/Functional-Analysis/PRD.md (approved) + Plan/Features/ (approved Feature Map)
   Ambiguity logs with answers pending: [list of story slugs, or "none"]
   Mission: Generate user stories inside each Feature's User-Stories/ folder
```

Any story whose `AMBIGUITIES.md` holds `answered` items is resumed work: process those answers before
writing anything new for it. A prior session stopped there.

If the orchestrator did not load the spec-generator skill, emit:

```
⚠️ Phase 3 requires spec-generator skill

The orchestrator did not load the spec-generator skill. Please re-invoke with:
  temper-analyst + spec-generator skill loaded
```

Stop and wait. Do not proceed without the skill.

---

## 11. Phase 3 Ambiguity Stop Report

Emitted when the PRD or an in-progress story leaves unresolved ambiguity that still affects behavior,
scope, rules, actors, workflows, or acceptance criteria.

```
⚠️ Phase 3 ambiguity stop — resolution required

AMB-001 [BLOCKING]
  Source: [PRD section or user story draft section]
  Ambiguity: [what is unclear]
  Surface to user: "[specific question to resolve it]"
  Why it matters: [what behavior, scope, rule, actor, workflow, or acceptance criterion cannot be specified safely]

[continue for all blocking ambiguities...]

Written to: Plan/Features/[feature-slug]/User-Stories/[story-slug]/AMBIGUITIES.md (Round [N])

→ Ask the user these ambiguities in batches and transcribe the answers into that log.
→ Specification generation is paused until these ambiguities are resolved.
```

**The report is the summary; the log is the source.** Every ambiguity here must already exist as an
`open` item in that story's log before this report is emitted. Load `elicitation-log`.

Do NOT continue writing specs while this report has unresolved items.
If an answer only partially resolves an ambiguity, emit a follow-up ambiguity stop report instead of assuming the missing behavior.

---

## 12. Phase 3 Ambiguity Resolution Status Report

Emitted when the orchestrator reports that the story's ambiguity log is fully answered. Read the
`answered` items in that log first — that is where the answers are.

```
📬 Phase 3 ambiguity resolution status

✅ Resolved ([N]):
  AMB-001: [one-line summary of the answer received]

⚠️ Partially resolved — follow-up needed ([N]):
  AMB-00N: [what was answered] / [what is still unclear]
  → Follow-up: [specific question to surface to the user]

❌ Unresolved ([N]):
  AMB-00N: No answer received.
  → Still blocking specification generation.

→ [Resuming spec generation | Emitting follow-up ambiguity stop report]
```

Repeat until all blocking ambiguities are resolved.
Do not mark an ambiguity resolved if the answer still leaves materially relevant functional behavior open to interpretation.

---

## 13. Phase 3 Completion Report (Phase 3.6)

Emitted after user story files are generated inside their Features.

```
✅ Phase 3 complete — Specs generated

Summary:
• User stories: [N] created across [M] Features
• Priority breakdown: [N] High | [N] Medium | [N] Low
• Business rules documented: [N] total
• Files generated: [N] STORY.md under Plan/Features/[feature-slug]/User-Stories/ + updated Plan/INDEX.md and FEATURE.md tables
• Non-functional requirements: [list or "none"]
• Open questions carried forward: [N — only items the user explicitly marked unknown for now or deferred]

Output:
  Plan/INDEX.md — version [YYYYMMDD-HHMM]
  Plan/Features/inventory-management/User-Stories/register-new-product/STORY.md
  Plan/Features/inventory-management/User-Stories/search-products-by-category/STORY.md
  [...]

→ Awaiting user approval for Specs.
→ After Spec approval, next agent: temper-architect
```

Do not emit this completion report if any materially relevant functional ambiguity remains unresolved.

---

## 14. Phase 4 / Phase 5 Startup Reports (specification change)

Emitted when the analyst is activated to change a specification that already exists.

```
🔄 temper-analyst (Phase 4: Change Proposal) starting
   Skills loaded: spec-delta + criterion-format
   Target: [what the request changes, one line]
   Mission: Propose the change as deltas. Apply nothing.
```

```
🔧 temper-analyst (Phase 5: Change Application) starting
   Skills loaded: spec-delta-apply + criterion-format
   Change: [change-slug] (approved)
   Mission: Apply the change to the specification and its tasks.
```

The substantive reports for these phases — the change proposal and the change application report —
live in `workflow/analyst/spec-delta` and `workflow/analyst/spec-delta-apply`. They are not
duplicated here: their format is inseparable from the procedure that produces them.

If the phase's skill was not loaded, stop and say so rather than improvising the format, exactly as
Phase 3 does.
