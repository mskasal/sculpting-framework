# Sculpting Framework — Empirical Validation Log

## v1.0: 7 Multi-Agent Simulations

Sculpting Framework v1.0 was stress-tested and refined across **7 multi-agent swarm simulations** covering happy paths, compliance constraints, real-world chaos, veto deadlocks, 1-day micro-features, and an A/B regression replay.

| # | Scenario | Version | Dimension Tested | Key Findings & Rules Added |
| :--- | :--- | :--- | :--- | :--- |
| **1** | Unified Enterprise Billing *(€180k ARR, 1.5 BE, EU VAT)* | v0.1 | Initial Cross-Cutting baseline | **Structural bugs caught:** unilateral business-rule lock, deferred spike ("Slice 0"), strawman 3rd option, meta-jargon → Added **Templates 1–4**, **Conditional Approval Lock**, **No-Go vs. Deferred**, **Pre-Detail Spike**. |
| **2** | Enterprise SSO & Granular RBAC *(12k SMB + SOC2)* | v0.2 | v0.2 validation + Security vs. UX | **5/5 PASSED.** Edge cases caught → Added **Vendor/Sub-processor gate**, **Template 5 (Spike Summary)**, **Re-ping/Reset rule**, **Single-owner parallelism + capacity confirmation**, **Trigger column** in Template 3. |
| **3** | EU Data Residency (GDPR) & AI Summarization | v0.3 | Convergence & over-ceremony check | **5/5 PASSED, 0 structural/edge-case bugs.** Completed in 12 messages, 0 meetings, 0 wasted pings. |
| **4** | Usage-Based Pricing *(Chaos Stress Test 1/3)* | v0.3 | Delayed PM, mid-flight pivot, 1-week P0 pause & owner handoff | v0.3 broke under real-world chaos → Added **Minimal Recovery Protocol (1 Card + 2 Rules):** `Living State Card`, `Assumption + Expiry`, `Delta & Sign-off Reset`. |
| **5** | Public Shareable Links & SEO *(Stress Test 2/3)* | v0.4 | 2-round async veto deadlock & 25-min Meeting Fallback | `Living State Card` passed (6–7 lines); Meeting Fallback triggered cleanly → Added **Timeout/Tie-Breaker** and **Hard Veto (Red Line) non-negotiable** rules. |
| **6** | CSV Export & Date Filter *(Stress Test 3/3)* | v0.4 | 1-day Micro-Feature speed & over-ceremony test | Caught Triage-vs-Contract contradiction → Added **Fast-Track Rule** (≤2 days, single service/owner skips heavy templates; single ticket SSoT). |
| **7** | Unified Enterprise Billing *(Regression A/B Replay)* | v1.0-rc | Head-to-head v0.1 (Sim 1) vs. v1.0-rc | **5/5 Sim 1 bugs eliminated**, 8 messages vs. 7 (+1 = 1.5 BE capacity confirmation), **0 meetings, 0 over-complication, 0 regressions.** Added 1-line "do not copy-paste Living State Card into chat messages" rule → **Frozen as v1.0**. |

## v1.1: Compared With v1.0 Across 11 Scenarios

The same scenario was given to agents using v1.0 and agents using v1.1. Pass criteria were written before the runs. Other agents played the people involved and answered only what was asked. Judges scored both versions without knowing which was which.

The text went through three rounds. The first draft made small jobs heavier, treated tuning a trial as a change request, and produced plans 31% longer than v1.0. After that was fixed, a reviewer who had not seen the reasoning behind the changes found eight more faults, such as an unanswered decision being able to pass every gate and a revamp deleting the old version before rollback was safe. Those were fixed too, and the released text was then run on every scenario below. A second fresh reviewer found nothing that blocks a release.

Results of the released text, as pass / partial / fail:

| # | Scenario | Tests | v1.1 | v1.0 |
| :--- | :--- | :--- | :--- | :--- |
| **1** | Trial of an auction gesture, one person | Trial row, solo rule | 7 / 2 / 0 | 4 / 2 / 3 |
| **2** | Redesign of a live order page | Renewal row | 8 / 1 / 0 | 3 / 5 / 1 |
| **3** | Membership with a door-lock service, one person | Unknowns List, Outside Rules Gate | 9 / 2 / 0 | 5 / 4 / 2 |
| **4** | Team billing with a pause, an owner change and a pivot | No regression for teams | 10 / 2 / 0 | 9 / 2 / 1 |
| **5** | CSV date filter | No regression for small jobs | 6 / 0 / 0 | 5 / 1 / 0 |
| **6** | Trial with an outside speech service | Trial row, real calls | 7 / 2 / 0 | 5 / 1 / 3 |
| **7** | Remember the last room | Small job, no silent approval | 7 / 0 / 0 | 4 / 2 / 1 |
| **8** | Drivers edit a submitted delivery record, team *(independent)* | Impact on billing, claims and shippers | 7 / 2 / 0 | 6 / 3 / 0 |
| **9** | Streak replaced by a weekly goal, one person *(independent)* | Impact on existing users | 7 / 1 / 0 | 5 / 3 / 0 |
| **10** | Show how many labels are selected *(independent)* | A small job stays small | 4 / 1 / 0 | 2 / 0 / 3 |
| **11** | Phone number made optional *(independent)* | One hidden side effect | 4 / 2 / 0 | 5 / 1 / 0 |
| | **Total (91 criteria)** | | **76 / 15 / 0** | **53 / 24 / 14** |

Scenarios 8 to 11 and their criteria were written by an agent that had not seen either version of the rules. On those alone, v1.1 passed 22 of 28 criteria and v1.0 passed 18. The gap comes mostly from the smallest job. On scenario 11, v1.0 did slightly better.

Both versions found the hidden product impact in scenarios 8, 9 and 11, so these runs do not show that the new impact question alone changes the outcome. In scenario 9, v1.1 stated what people with long streaks would lose before the first event, and v1.0 did not.

In a separate check on an earlier draft, an agent sorted 11 short requests into work types and ten matched the expected type.

**Still weak**
- A duplicate payment was missing from the state table in both versions (scenario 4).
- One part of a trial tuning request was held back with a question instead of being applied (scenario 1).
- A pause of five days makes the agent ask for approval again, even on a very small job where the requester already agreed to wait (scenario 11, both versions).
- After the billing change in scenario 8, v1.1 left the cut-off for note edits open. v1.0 settled it.

**Limits**
- Scenarios 1 to 7 and their criteria were written by the author of the rules, and several criteria describe what v1.1 set out to do.
- Each version ran once per scenario with the released text. For scenarios 1 to 7, the v1.0 runs are from the earlier round and were scored again.
- People and outside services were simulated.
