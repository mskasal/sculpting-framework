---
name: sculpting-rough-cut
description: Stage 2 of Sculpting Framework (Rough Cut — Solution Space, Scope & Alignment). Use after Block is approved to compare realistic options (Anti-Strawman), split Hard No-Go vs. Deferred, run Pre-Detail Spikes (Template 5), clear the Outside Rules Gate, align business rules (Template 3), lock Sign-off (Template 2), or run the 25-min Conflict Resolution Meeting Fallback.
---

# Stage 2: `ROUGH CUT` (Solution Space, Scope & Alignment)

## Input
- Approved `Block Brief` & discovery answers
- Existing service/architecture constraints from the Context Layer

## Steps
1. **Compare realistic options (Anti-Strawman):** Present only viable options (2 is fine, never invent a dead one) with crisp trade-offs, including which existing users, flows and features each one affects.
2. **Split Out-of-Scope:** Explicitly separate:
   - **Hard No-Go:** Will not build.
   - **Deferred:** Out of v1, but schema/contracts intentionally keep the door open for v2.
3. **Outside Rules Gate:** For a new vendor, assign a **cost owner** and a **Legal/Security (DPA / sub-processor) owner**. Read the provider's current terms, not a summary. If you sell to or contact people, ask what consumer and contact law applies in their country.
4. **Pre-Detail Spike (Template 5):** Never defer external approvals or 3rd-party technical unknowns to "Slice 0" in Detail. Time-box 1–2 days and record: **Validated**, **Eliminated**, **New Edge Cases & Constraints** *(must carry into Detail contracts)*, **Contract / Cost Impact**. What cannot be tried before building goes to the Unknowns List with a closing date.
5. **Business Rule & State Machine Micro-Contract (Template 3):** For flows with payments, permissions, or state transitions, align edge cases jointly across Product and Engineering:
   `| State / Event | Trigger (Manual / Automatic) | System Behavior | User / Access Impact | Alert / Manual Action |`
   Always ask: what if this was already happening when the system starts, and what does the user see when there is nothing yet?
6. **Decision & Sign-off Log (Template 2), when more than one person decides:**
   `| Decision Maker | Status (Approved / Conditional / Veto / Re-confirm) | Caveat / Condition | Closure Rule & Owner |`
   - **Re-ping & Reset Rule:** If closing a caveat does not alter another stakeholder's scope/UX/security, re-ping only the caveat owner.
7. **Optional Fallback — 25-Min Conflict Resolution Meeting:** Trigger **only** after 2 deadlocked async rounds or an expired Assumption Deadline.
   - **Input:** Single deadlocked decision + 2 realistic options + decision makers.
   - **Timeout / Tie-Breaker:** If unresolved at 25 min, the escalation owner from the Context Layer makes a single binding call *(or the red line/veto holds and scope is cut)*.

## Gate → `sculpting-detail` (Strict Lock)
Do not advance until:
- [ ] Single direction, Hard No-Go, and Deferred lists are locked and on the card.
- [ ] **Conditional Approval Lock:** Zero open caveats, vetoes, or `Re-confirm` entries in Template 2.
- [ ] Outside Rules Gate: cost and legal owners said yes (if applicable).
- [ ] Spike logged *(N/A for pure static/UI work with no external risk)*; every critical unknown is `Known`, `Decided` or an `Accepted risk`, unless only building can answer it.
