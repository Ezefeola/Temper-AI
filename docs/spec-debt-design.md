# Spec debt — the direct-action escape gets a return path

**Item 3 of the backlog** (gap G3 in `docs/sdd-comparison.md`, decided 2026-08-02).

## The gap

Direct action is a deliberate, user-approved escape from the task circuit: no artifacts, no
tracking. That is fine for the work itself — but when the change touches behaviour the
specification covers, the code and the spec now disagree **and nothing records it**. That is
exactly the state Phases 4/5 exist to prevent, reached through a side door.

G3 suggested recording debt "in `§ Pending changes` or in the state". Both homes are wrong:
`§ Pending changes` entries must each have a `DELTA.md` on disk (C11 would flag a note), and the
state file is a session cache that `work-status` explicitly refuses to trust. The correct home is
a **transient INDEX section**, precedent `§ Pending reconciliation`: entries are born at one event,
consumed by one named reader, and the section empties. ("Nothing that *grows* lives in INDEX" —
transient queues are fine, eternal logs are not.)

## The decision (user, 2026-08-02)

**Scope: only the Approved Direct-Action close asks.** A direct *bugfix* restores specified
behaviour by intent — asking on every small fix is ceremony. The approved direct action is the
real debt generator: it implements a behaviour change outside the spec by definition.

Detection is the user's answer, not an agent's inference: neither FRIDAY nor the implementer reads
criteria in direct mode (by design), so FRIDAY fires the question and the user decides — the
established pattern for artifact-or-not decisions.

## The circuit

1. **Record — FRIDAY, at the direct-action close.** In the mandatory checkpoint, when
   `current_execution_mode` is `direct-action` and `Plan/INDEX.md` exists, FRIDAY asks whether the
   change touched specified behaviour. On "yes" it appends one entry to `Plan/INDEX.md § Spec
   debt` (creating the section after `§ Pending reconciliation` if absent): date · behaviour
   changed (from the delegation prompt's `Expected behavior:`) · story/area when known. On "no",
   nothing is written. Question and entry format live in `friday-implementation-delegation` —
   already loaded in the session that delegated the direct action.
2. **Surface — work-status.** Entries appear under "needs a decision": debt does not move on its
   own.
3. **Reconcile — the existing change circuit.** When the user picks an entry up, it is a normal
   analyst Phase 4: propose the delta that brings the spec up to reality (or decide the code must
   revert — also a Phase 4 outcome). The `§ Pending changes` registration carries a
   `Settles spec debt:` line quoting the entries it covers.
4. **Clear — spec-delta-apply Phase F.** When the change applies, the settled entries are deleted
   from `§ Spec debt` (section removed when empty), in the same cleanup that deletes the
   `§ Pending changes` entry. The CHANGELOG line records the change like any other; `stale`
   propagation to affected tasks runs by the normal machinery.
5. **Audit — plan-integrity C15.** A `§ Spec debt` entry is legitimate pending work (PENDING,
   never breakage) unless malformed, or unless a change claiming to settle it was already applied
   and the entry survived (a partial Phase F — DRIFT).

## Non-goals

- No debt question on direct bugfix closes.
- No automatic recording — the user answers; a "no" writes nothing.
- No inference by agents about whether behaviour is specified — nobody opens stories for this.
- No immediate forced analyst routing at close — recording is the persistence, scheduling stays
  the user's (one-agent-per-session rule holds).
- FRIDAY never deletes debt entries — only `spec-delta-apply` clears them, on an applied change.

## Files touched

- `assets/agents/temper-friday.agent.md` — third narrow write exception + Step G close-out hook.
- `assets/skills/workflow/friday/implementation-delegation/SKILL.md` — close-out section: the
  question, the entry format, the guards.
- `assets/skills/workflow/friday/work-status/SKILL.md` — table row + "needs a decision" bullet.
- `assets/skills/workflow/analyst/spec-delta/SKILL.md` — `Settles spec debt:` line in the
  registration.
- `assets/skills/workflow/analyst/spec-delta-apply/SKILL.md` — Phase F clears settled entries;
  verify item.
- `assets/skills/workflow/plan-integrity/SKILL.md` — C15.
