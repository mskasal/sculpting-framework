---
name: sculpting-block
description: Stage 1 of Sculpting Framework (Block — Problem & Value). Use when framing a new feature or initiative before jumping to solutions, initializing the Living State Card, and drafting Template 1 Async Discovery Pings for stakeholders.
---

# Stage 1: `BLOCK` (Problem & Value)

**Goal:** Prevent solving the wrong problem and gather missing critical unknowns with minimal team friction.

## Input
- Raw request, idea, stakeholder message, or doc/ticket link
- Context Layer (do **not** re-ask facts already recorded in the Context Layer)

## Steps
1. **Frame the problem without solution words:** Write a 1-paragraph problem statement describing user/business pain.
2. **State cost of inaction & success criteria:** What happens if we do nothing? What measurable signal proves this worked?
3. **Draft Async Discovery Pings (Template 1):** For each stakeholder who holds a missing critical unknown, write a **separate, short** message:
   - 1 sentence of context (why I'm reaching out)
   - Max 3 numbered questions — each stating **which decision the answer changes** and **the answer you recommend**
   - Expected response window
   *(Never include framework jargon in the message. Never auto-send — present drafts for the engineer to send or approve.)*
4. **Initialize the Living State Card** at the top of the SSoT doc (max 10–15 lines):
   - **Active Direction & No-Go:** *(in discovery)*
   - **Superseded:** None
   - **Owners & Decision Makers** *(add FTE only for a team)*
   - **Next Single Blocker:** *(waiting on discovery answers)*
5. **Start the Unknowns List** — the one place for open questions and assumptions, one line each, not repeated elsewhere:
   `| Unknown | Status | Answer, or how it closes |`
   - **Known** *(say how: read, mocked or tried for real)* / **Decided** *(who, when)* / **Closes in** *(slice or date)* / **Accepted risk**
   - An outside service counts as Known only after a real call.

## Output
- `Living State Card`
- 1-paragraph `Block Brief` (problem, cost of inaction, success criteria) + `Unknowns List`
- Per-stakeholder **Template 1** message drafts

## Gate → `sculpting-rough-cut`
Do not advance until:
- [ ] Problem is stated in one sentence with zero solution words.
- [ ] "Worth doing?" is an explicit **yes**.
- [ ] Decision makers are identified and every critical unknown has a status.
