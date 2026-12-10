# Sculpting Framework

Turn rough problems into aligned, scoped, implementation-ready vertical slices.

Sculpting is a tool-agnostic operating framework for Product Engineers, packaged as five agent skills. It covers the work that happens before the first commit: framing the right problem, asking the right stakeholder the right questions, cutting scope without losing alignment, and closing technical and compliance unknowns before planning.

Like sculpting a block of stone, delivery is progressive resolution. The skills guide you and your agent through four stages:

1. **Block** — frame the problem without solution words, state the cost of inaction, and start a short Living State Card.
2. **Rough Cut** — compare realistic options, split Hard No-Go from Deferred, and lock sign-off.
3. **Detail** — ground the plan in the codebase and split it into conflict-free vertical slices.
4. **Polish** — hand off to coding and review, guard the No-Go scope, verify rollout, and close the loop on impact.

Small tasks take a **Fast-Track** path: three questions, a one-line No-Go, a single ticket, then build. Pauses, pivots and owner handoffs are handled by a minimal recovery protocol instead of rewriting the plan.

## Included skills

| Skill | Stage | What it does |
| :--- | :--- | :--- |
| `sculpting` | Orchestrator | First-run Context Layer setup, triage, Fast-Track, recovery protocol, and stage routing |
| `sculpting-block` | Block | Solution-free problem framing, Living State Card, async discovery pings |
| `sculpting-rough-cut` | Rough Cut | Realistic options, No-Go vs. Deferred, vendor and data-processing gate, spikes, business rules, sign-off |
| `sculpting-detail` | Detail | Codebase-grounded contracts, vertical slices, single-owner parallelism, capacity confirmations |
| `sculpting-polish` | Polish | Handoff, scope brake, rollout and telemetry checks, release notes, impact closure |

## How to start

Ask your agent to sculpt something, for example: "Let's sculpt a new feature: enterprise customers need Net-30 invoicing with EU VAT reverse-charge."

On the first run, `sculpting` asks four short questions and writes a workspace Context Layer file, `sculpting.context.md`, with team owners, veto holders, the escalation owner, the tools you use and your red lines. It then triages the request into Fast-Track or the four stages and walks you through each gate.

## What it runs and accesses

The skills are plain Markdown instructions. The plugin ships no scripts, hooks or MCP servers and installs nothing. It writes `sculpting.context.md` in your workspace after you answer the first-run questions, and keeps the plan either in a tool you already connected (such as Notion, Linear, Jira, Slack or GitHub, through your own MCP connections) or, in manual mode, in a single local file such as `docs/sculpt-<slug>.md`. It sends nothing anywhere you have not connected yourself.

## License

PolyForm Shield 1.0.0. Copyright © 2026 Samed Kasal. Free to use personally and inside your team; packaging or reselling it as a competing commercial product or service needs a separate commercial license.
