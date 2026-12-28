---
name: sculpting-block
description: Stage 1 of Sculpting Framework (Block — Problem & Value). Use when framing a new feature or initiative before jumping to solutions, initializing the Living State Card, and drafting Template 1 Async Discovery Pings for stakeholders.
---

# Stage 1: `BLOCK` (Problem & Value)

## Input
- Raw request, idea, stakeholder message, or doc/ticket link
- Context Layer (do **not** re-ask facts already recorded in the Context Layer)

## Steps
1. **Write the `Block Brief`** (steps 1 and 2), starting with one paragraph on the user/business pain, without solution words.
2. **State cost of inaction, product impact & success criteria:** What happens if we do nothing? If we do it, which users, existing flows and features are affected? What measurable signal proves this worked?
3. **Start the Unknowns List** — the one place for open questions and assumptions, one line each, not repeated elsewhere. Look for what you do not know about users, current behavior, rules, money and dependencies. Critical means the answer could change direction, scope or contracts:
   `| Unknown | Status | Answer, or how it closes |`
   - **Known** *(say how: read, mocked or tried for real)* / **Decided** *(who, when)* / **Closes in** *(slice or date)* / **Accepted risk** *(by whom)*
   - An outside service counts as Known only after a real call.
4. **Draft Async Discovery Pings (Template 1):** For each stakeholder who holds a missing critical unknown, write a **separate, short** message:
   - 1 sentence of context (why I'm reaching out)
   - Max 3 numbered questions — each stating **which decision the answer changes** and **the answer you recommend**
   - Expected response window
5. **Initialize the Living State Card** at the top of the SSoT doc:
   - **Active Direction & No-Go:** *(in discovery)*
   - **Superseded:** None
   - **Work Type, Owners & Decision Makers** *(add FTE only for a team)*
   - **Next Single Blocker:** *(waiting on discovery answers)*

## Gate → `sculpting-rough-cut`
Do not advance until:
- [ ] Problem is stated in one sentence with zero solution words.
- [ ] "Worth doing?" is an explicit **yes**. A no goes on the card and ends the work.
- [ ] Decision makers are identified and every critical unknown has a status.
