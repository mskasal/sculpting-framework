<p align="center">
  <img src="https://sculpting.dev/icon.png" alt="Sculpting Framework" width="128" height="128" />
</p>

<h1 align="center">Sculpting Framework</h1>

<p align="center">
  <strong>Turn rough problems into aligned, scoped, implementation-ready vertical slices.</strong><br/>
  An end-to-end, tool-agnostic AI agent plugin &amp; skill set for Product Engineers.
</p>

<p align="center">
  <code>v1.1.1</code><!-- x-release-please-version --> &nbsp;&middot;&nbsp; <a href="https://sculpting.dev">sculpting.dev</a> &nbsp;&middot;&nbsp; <a href="LICENSE">PolyForm Shield 1.0.0</a> &nbsp;&middot;&nbsp; <code>SKILL.md</code> &amp; <code>MCP</code>
</p>

---

## Why Sculpting?

AI coding assistants and spec-driven dev tools already handle writing code, TDD, and code reviews. For modern **Product Engineers**, the real bottleneck is everything **before** the first commit:

- Framing the right problem before jumping to solutions
- Asking the right stakeholder the right 3 questions at the right time
- Cutting scope ruthlessly (**Hard No-Go** vs. **Deferred**) without losing alignment
- Closing technical/compliance unknowns *before* sprint planning
- Handling real-world chaos: delayed decisions, mid-flight pivots, 1-week P0 pauses, and owner handoffs

Like sculpting a block of stone, software delivery is not waterfall — it is **progressive resolution**. **Sculpting** guides you and your AI agent from raw block to polished release in four crisp stages, without AI slop or enterprise ceremony.

```text
  [ Raw Idea / Problem ]
            │
            ▼   1. BLOCK       — Problem without solution words, cost of inaction,
            │                    Template 1 Async Discovery Pings, Living State Card
            ▼   2. ROUGH CUT   — Realistic options (Anti-Strawman), No-Go vs. Deferred,
            │                    Pre-Detail Spike (Template 5), Outside Rules Gate,
            │                    Business Rules (Template 3) & Sign-off Lock (Template 2)
            ▼   3. DETAIL      — Codebase-grounded contracts, Vertical Slices (Template 4),
            │                    Conflict-free parallelism & 1-line capacity confirmations
            ▼   4. POLISH      — Handoff to coding/TDD/review skills, No-Go scope brake,
                                 progressive rollout, release comms & closing note
```

---

## Key Features

- **Zero Bureaucracy on Small Tasks (`Fast-Track`):** ≤2-day, single-service micro-features skip heavy templates and move in **1 async turn** (3 questions + 1-line No-Go → single ticket → build).
- **Anti-Slop & Anti-Over-Engineering:** Zero framework jargon in outgoing team messages. No strawman options just to fill tables.
- **Minimal Recovery Protocol (1 Card + 2 Rules):**
  - **Living State Card:** A single 10–15 line SSoT pinned at the top of your doc for instant post-pause catch-up and cold owner handoffs.
  - **Assumption + Expiry:** Unblock delayed stakeholders on *no-regret* work while locking irreversible investments.
  - **Delta & Sign-off Reset:** Handle pivots, 5+ day pauses, or owner handoffs with a concise delta — never rewrite the RFC.
- **Tool-Agnostic Core:** Works with MCP-connected tools (Notion, Linear, Jira, Slack, GitHub), webhooks/CLI, or plain manual handoffs via a one-time **Context Layer**.
- **Product Impact First:** Before any solution, the plan asks which users, existing flows and features the change affects, and each option is compared on it.
- **Unknowns List:** Every open question and assumption sits in one list, each marked known, decided, closing in a slice, or accepted as a risk. An outside service counts as known only after a real call.
- **Trials and Revamps:** A trial starts from one question and the result that answers it. A revamp starts from what must stay the same.
- **Light for One Person:** When one person decides and builds, sign-off logs, capacity confirmations and the meeting fallback are skipped.
- **Empirically Stress-Tested:** v1.0 went through **7 multi-agent simulations**, and v1.1 was compared with v1.0 across **11 more scenarios** ([see validation log](docs/simulations.md), including what did not work).

---

## Included Skills

| Skill | Stage | Responsibility |
| :--- | :--- | :--- |
| **`sculpting`** | Orchestrator | First-time Context Layer onboarding, Triage, Fast-Track, Minimal Recovery Protocol, and stage routing |
| **`sculpting-block`** | Stage 1 — Block | Solution-free problem framing, Living State Card initialization, and Template 1 Async Discovery Pings |
| **`sculpting-rough-cut`** | Stage 2 — Rough Cut | Realistic options, Hard No-Go vs. Deferred, Outside Rules Gate, Pre-Detail Spike (Template 5), Templates 2 & 3, and 25-min Meeting Fallback |
| **`sculpting-detail`** | Stage 3 — Detail | Codebase-grounded contracts, Template 4 Vertical Slices, single-owner parallelism check, and 1-line capacity confirmations |
| **`sculpting-polish`** | Stage 4 — Polish | Handoff to coding/review skills, No-Go scope brake, rollout verification, release comms, and closing note |

---

## Installation

Sculpting follows the open **`SKILL.md`** and marketplace plugin standards, so it works out of the box across major AI coding environments.

The commands below use the `release` branch, which always holds the latest published version.

### Antigravity
Clone this repository and install the plugin folder:
```bash
git clone -b release https://github.com/mskasal/sculpting-framework.git && \
agy plugin install ./sculpting-framework/plugins/sculpting-framework
```
To update, refresh the clone first, then install again:
```bash
git -C sculpting-framework fetch origin && git -C sculpting-framework checkout release && \
git -C sculpting-framework pull && agy plugin install ./sculpting-framework/plugins/sculpting-framework
```

### Claude Code
Add it from the Claude plugin directory, or install it from this repository's marketplace:
```bash
/plugin marketplace add mskasal/sculpting-framework#release
/plugin install sculpting-framework@sculpting-framework-marketplace
```

### Codex
```bash
codex plugin marketplace add mskasal/sculpting-framework --ref release
codex plugin add sculpting-framework@sculpting-framework-marketplace
```
To update, run `codex plugin marketplace upgrade`.

### Cursor / Other `SKILL.md` Agents
Install via `skills` CLI or copy `plugins/sculpting-framework/skills/` into `.cursor/skills/` or `.claude/skills/`:
```bash
npx skills add mskasal/sculpting-framework#release
```
To update, run `npx skills update`.

---

## Quick Start

1. **Start a new feature:**
   > *"Let's sculpt a new feature: enterprise customers need Net-30 invoicing with EU VAT reverse-charge."*
2. On your first run, **`sculpting`** asks 4 quick questions to create your workspace **Context Layer** (`sculpting.context.md`) — team owners, veto holders, escalation owner, tool adapters, and red lines.
3. The agent automatically triages the work into **Fast-Track** or **Block → Rough Cut → Detail → Polish** and guides you through each gate.

---

## Documentation
- The current rules are the five [skills](plugins/sculpting-framework/skills) themselves.
- [Empirical Validation Log](docs/simulations.md)
- [Sculpting Framework v1.0 Specification](docs/framework-v1.0.md) (kept as a record)

## How the Framework Stays Small
1. A new rule comes only from a gap seen in real work.
2. The five skills together stay at or under 2,428 words, the size of v1.0. Adding means making room. CI checks this.
3. A new rule that changes no decision in the next three projects is removed.

## License
[PolyForm Shield 1.0.0](LICENSE) — Copyright © 2026 [Samed Kasal](https://github.com/mskasal).  
Free to use personally and internally within your team. Packaging, reselling, or redistributing this framework or derivative skill sets as a competing commercial product/service is not permitted without a separate commercial license.
