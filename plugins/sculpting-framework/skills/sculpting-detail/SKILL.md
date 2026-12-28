---
name: sculpting-detail
description: Stage 3 of Sculpting Framework (Detail — Technical Plan, Vertical Slices & Parallel Capacity). Use after Rough Cut has unconditional sign-off and spike evidence to lock data/API contracts, produce Template 4 vertical slices, and verify conflict-free parallelism.
---

# Stage 3: `DETAIL` (Technical Plan, Team & Work Breakdown)

## Input
- Unconditionally approved `Rough Cut Pitch / RFC` *(Templates 2 & 3 approved if used)*
- Unknowns List and Spike Summary *(if a spike ran)*
- Actual codebase/repositories + `Living State Card`

## Steps
1. **Evidence-Based Technical Contract:** Inspect the actual codebase and lock:
   - Data model / migrations (additive & backwards-compatible where required)
   - API / event contracts
   - **Carry forward every single edge case and constraint** from Template 5 (Spike Summary) into the contract or ACs.
2. **Vertical Slicing (Template 4):** Break the work into independently testable, deployable end-to-end slices (never horizontal-only layers unless strictly gated). For each slice:
   - **Slice:** *(end-to-end working increment)*
   - **Owner & Dependency:** *(explicit owner + upstream dependency)*
   - **Flag / Rollout Control & Rollback:** *(progressive rollout mechanism + clean revert path)*
   - **Testable Acceptance Criteria (AC):** *(objective pass/fail checks, including affected existing flows)*
3. **Capacity–Parallelism Check (two or more technical owners):**
   - **Single-Owner Rule:** Never assign the same owner to two parallel tracks.
   - Identify the single synchronization point(s) (e.g., Day 1 contract lock).
   - **1-Line Capacity Confirmation:** Request a 1-line timeline/FTE confirmation from each technical owner before locking the plan.
   - **One owner:** Skip this check. The approved Rough Cut is the approval to build; post the slices as an FYI.
4. **Update Card & Issue Tracker:** Export the Template 4 slices to the team's issue tracker.

## Gate → `sculpting-polish`
Do not advance until:
- [ ] Every slice is independently understandable, testable, and has objective ACs.
- [ ] Every open unknown is closed by a named slice or accepted as a risk.
- [ ] With several owners: none double-booked, each confirmed capacity in 1 line.
