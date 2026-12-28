# Sculpting Framework

Turn rough problems into aligned, scoped, implementation-ready vertical slices.

Sculpting is a tool-agnostic operating framework for Product Engineers, packaged as five agent skills. It covers the work that happens before the first commit: framing the right problem, asking the right stakeholder the right questions, cutting scope without losing alignment, and closing technical and compliance unknowns before planning.

Like sculpting a block of stone, delivery is progressive resolution. The skills guide you and your agent through four stages:

1. **Block** — frame the problem without solution words, state the cost of inaction, and start a short Living State Card.
2. **Rough Cut** — compare realistic options, split Hard No-Go from Deferred, and lock sign-off.
3. **Detail** — ground the plan in the codebase and split it into conflict-free vertical slices.
4. **Polish** — hand off to coding and review, guard the No-Go scope, verify rollout, and write a short closing note.

Open questions and assumptions sit in one Unknowns List, so nothing unclear reaches the build unnoticed. Trials start from the one question they answer, and revamps from what must stay the same. When one person decides and builds, the team sign-off steps are skipped.

Small tasks take a **Fast-Track** path: three questions, a one-line No-Go, a single ticket, then build. Pauses, pivots and owner handoffs are handled by a minimal recovery protocol instead of rewriting the plan.

## Included skills

| Skill | Stage | What it does |
| :--- | :--- | :--- |
| `sculpting` | Orchestrator | First-run Context Layer setup, triage, Fast-Track, recovery protocol, and stage routing |
| `sculpting-block` | Block | Solution-free problem framing, Living State Card, async discovery pings |
| `sculpting-rough-cut` | Rough Cut | Realistic options, No-Go vs. Deferred, outside rules gate, spikes, business rules, sign-off |
| `sculpting-detail` | Detail | Codebase-grounded contracts, vertical slices, single-owner parallelism, capacity confirmations |
| `sculpting-polish` | Polish | Handoff, scope brake, rollout checks, release notes, closing note |

## How to start

Ask your agent to sculpt something, for example: "Let's sculpt a new feature: enterprise customers need Net-30 invoicing with EU VAT reverse-charge."

On the first run, `sculpting` asks four short questions and saves your answers as the workspace Context Layer: team owners, veto holders, the escalation owner, the tools you use and your red lines. It then triages the request into Fast-Track or the four stages and walks you through each gate.

## What it reads, writes and sends

The skills are plain Markdown instructions, with no code of their own. After the first-run questions, Sculpting saves the Context Layer, including the names of team owners and veto holders, as a file in your workspace. It keeps each plan either in a tool you already connected yourself, such as Notion, Linear, Jira, Slack or GitHub, or in one local document in your workspace. It sends nothing to any service you have not connected yourself.
