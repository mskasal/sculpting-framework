---
name: sculpting
description: End-to-end Product Engineer operating framework (Block → Rough Cut → Detail → Polish). Use when starting a feature, product initiative, trial, revamp or platform bet, resuming after a pause, handling a stakeholder handoff or mid-flight decision reversal, or triaging work size into Fast-Track vs. full sculpting.
---

# Sculpting — Product Engineer Orchestrator

Sculpting turns ambiguous problems into aligned, scoped, implementation-ready vertical slices through progressive resolution: **Block → Rough Cut → Detail → Polish**. Its job is to find what is not known, get questions answered and decisions made before code starts. It does not judge whether the product will succeed.

## Core Rules (Always On)
- **Zero meta-jargon in team messages:** Never mention "Triage", "Block gate", "SSoT", or template names in outgoing stakeholder messages.
- **Tool-agnostic adapters:** Use whatever the Context Layer configures (MCP, webhooks/CLI, or manual prompts to the engineer).
- **Hard Vetoes (Red Lines) are non-negotiable:** Red lines from the Context Layer are never negotiated via variations; exceptions go to the escalation owner.
- **Never auto-send:** Every outgoing message is a draft for the engineer to send or approve.
- **Meetings are last resort:** Default to async.
- **Keep the plan short:** Say each thing once. Check gates, do not copy them into the plan. Leave out sections that do not apply.

## Step 0: Context Layer Check (First-Time Onboarding)
Before starting work, check if the workspace has a `sculpting.context.md` (or configured Context Layer doc). If missing, ask the engineer 4 brief questions once and save it:
1. **Product & Architecture:** Main services/repos and known domain constraints (data model limits, current RBAC, critical tech debt).
2. **Team, Veto & Escalation Map:** Key owners (PM, Design, Backend/Infra, Security/Legal), who holds veto power, **escalation / tie-breaker owner**, and baseline quarterly capacity.
3. **Tool Adapters:** Docs hub, issue tracker, chat channel, repos, and coding/review skills (or `manual`).
4. **Red Lines:** Non-negotiable constraints (SLA, GDPR/SOC2, security, zero-downtime).

- **Git & Manual-Mode Policy:** In public/open-source repos, keep `sculpting.context.md` local (add to `.gitignore` or `.git/info/exclude`) unless the team explicitly wants shared context committed. When `manual` mode is used without an external docs hub, store the project's SSoT doc locally (e.g., `docs/sculpt-<slug>.md` or in-thread) rather than inventing ad-hoc files.

## Step 1: Internal Triage (Do Not Send to Stakeholders)
Classify the incoming request using 2 questions:
1. **Blast Radius:** Single service & team / Multi-service or multi-team / Greenfield?
2. **Nature of Work:** New value, a trial, a redesign or rewrite of something live, or a technical/platform bet?

| Work Type | Path |
| :--- | :--- |
| **1. Micro-Feature / Tweak** *(≤2 days, 1 service, 1 owner, no new vendor/schema break)* | **Fast-Track** (below) |
| **2. Focused Feature** | 4 stages, light |
| **3. Cross-Cutting Feature** | 4 stages, heaviest on Rough Cut & Detail |
| **4. 0-to-1** | 4 stages, heaviest on Block |
| **5. Technical / Platform Bet** | 4 stages, business case in Block, migration/rollback in Rough Cut |
| **6. Trial (POC)** | Block: which one question, and what result answers it? Rough Cut only for options or outside services. Then one slice, no rollout or migration plan. Changes to the numbers and rules being tried are just made, no paperwork; work that does not serve the question is parked |
| **7. Renewal (Revamp)** | 4 stages. Block: what must stay the same? Rough Cut: list every current function with its new place, or who decided to drop it, plus migration/rollback. A changed flow gets its own decision and slice |

**One person decides and builds?** Skip the Sign-off Log, capacity confirmations and meeting fallback. A decision they make is the approval, written on the card or ticket. Put the open questions to them directly.

## Fast-Track Rule (Micro-Feature / Tweak)
- **Skip:** The card, the Unknowns List and every stage before `sculpting-polish`.
- **Execute:** Draft one short async message combining **max 3 questions** (stating which decision each answer changes) + **1-line No-Go**. Silence is not approval. Once approved, write one **Vertical Slice Ticket** (Scope + any existing flow or user it affects + No-Go + Rollback + Testable AC) as the SSoT and go to `sculpting-polish`.
- **Escalation Valve:** If discovery uncovers cross-service dependencies, a new vendor/GDPR issue, or >1 decision maker in conflict, abort Fast-Track and upgrade to **Focused Feature**.

## Minimal Recovery Protocol (Delay, Reversal, Pause & Handoff)
- **Living State Card (SSoT):** Pinned at the top of the project doc (max 10–15 lines, fields in `sculpting-block`). In chat, share only a link or a 1-line delta. Once building starts, the issue tracker or PRs hold progress; the card changes only when direction, No-Go or a decision changes.
- **Delayed Stakeholder (`Assumption + Expiry`):** Log one assumption + expiry date in the Unknowns List. Proceed only on reversible (*no-regret*) work; hold irreversible investments (infra, vendors, migrations). Define what happens at expiry (*assumption stands* or *25-min fallback*). Silence never approves a sign-off or red line.
- **Pivot, 5+ Day Pause, or Owner Handoff (`Delta & Sign-off Reset`):** Never rewrite the RFC from scratch. Append a short **Change Delta** (what changed + timeline/capacity impact) to the card, mark the replaced text in the plan as superseded, and reset affected stakeholders' or incoming owners' approvals and FTE commitments to `Re-confirm` *(approvals never transfer across owners)*.

## Load by Stage
- Start → `sculpting-block`
- Block passed → `sculpting-rough-cut`
- Rough Cut passed → `sculpting-detail`
- Detail passed, or Fast-Track ticket approved → `sculpting-polish`
