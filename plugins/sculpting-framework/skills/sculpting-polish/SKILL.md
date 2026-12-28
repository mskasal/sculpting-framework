---
name: sculpting-polish
description: Stage 4 of Sculpting Framework (Polish — Implementation Handoff, Rollout & Closure). Use after Detail (or Fast-Track) is locked to delegate coding/testing/review, enforce the No-Go scope brake, verify rollout, draft release comms, and write the closing note.
---

# Stage 4: `POLISH` (Implementation, Rollout & Closure)

**Goal:** Delegate code execution to engineering skills, protect scope during implementation, ship safely and communicate clearly.

## Input
- Approved `Detail Plan` (Template 4 slices) — or single **Fast-Track Ticket**
- Original success criteria (`Block Brief`) and `Hard No-Go` list (`Rough Cut`)

## Steps
1. **Execution Handoff:** Hand each vertical slice to existing coding, TDD, and code-review workflows/skills.
2. **Scope-Creep Brake:** If new requests surface mid-implementation, check against the `Hard No-Go` / `Deferred` list. Park out-of-scope items for the next cycle; if a genuine pivot is unavoidable, trigger the `Delta & Sign-off Reset` rule on the `Living State Card`.
3. **Rollout Check:**
   - Verify feature flag / progressive rollout control and rollback path.
   - Close the unknowns this slice was meant to close, with a real call or a real device.
4. **Release Communication Draft:** Draft a concise, jargon-free update for stakeholders and affected teams:
   - What shipped
   - What changed for users/teams
   - Any action required (or "none")
5. **Close:** For a Trial, write the answer to its question and whether the code is kept or thrown away. For a Renewal, remove the old version and list what was put back. Otherwise, note who checks the success criteria and when, if anyone will.

## Output
- `Release Summary`: AC verification log, stakeholder release draft, and closing note.

## Done Gate
- [ ] All slice ACs, tests, and code reviews passed.
- [ ] No unknown is still marked `Closes in` for a shipped slice.
- [ ] Stakeholders and affected teams notified.
- [ ] Closing note written.
