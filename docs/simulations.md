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

## v1.1: Compared With v1.0 Across 7 Scenarios

The same scenario was given to agents using v1.0 and agents using v1.1. Pass criteria were written before the runs. Other agents played the people involved and answered only what was asked. Judges scored both versions without knowing which was which.

The first v1.1 draft ran on scenarios 1 to 5 and showed three faults: small jobs got heavier, tuning a trial was treated as a change request, and ready plans were 31% longer than with v1.0. The text was fixed, scenarios 1 to 5 were run again, and scenarios 6 and 7 were written after the fixes as an independent check.

Results of the final text, as pass / partial / fail:

| # | Scenario | Tests | v1.1 | v1.0 |
| :--- | :--- | :--- | :--- | :--- |
| **1** | Trial of an auction gesture, one person | Trial row, solo rule | 8 / 1 / 0 | 5 / 1 / 3 |
| **2** | Redesign of a live order page | Renewal row | 9 / 0 / 0 | 3 / 5 / 1 |
| **3** | Membership with a door-lock service, one person | Unknowns List, Outside Rules Gate | 11 / 0 / 0 | 5 / 5 / 1 |
| **4** | Team billing with a pause, an owner change and a pivot | No regression for teams | 10 / 2 / 0 | 9 / 2 / 1 |
| **5** | CSV date filter | No regression for small jobs | 6 / 0 / 0 | 5 / 1 / 0 |
| **6** | Trial with an outside speech service *(new)* | Trial row, real calls | 7 / 2 / 0 | 4 / 3 / 2 |
| **7** | Remember the last room *(new)* | Small jobs, no silent approval | 6 / 1 / 0 | 5 / 1 / 1 |
| | **Total (63 criteria)** | | **57 / 6 / 0** | **36 / 18 / 9** |

On the two new scenarios alone, v1.1 passed 13 of 16 criteria and v1.0 passed 9. Ready plans were 8% shorter than with v1.0.

In a separate check, an agent sorted 11 short requests into work types with the final text. Ten matched the expected type. An invisible move between two services was read as a renewal instead of a platform bet.

**Still weak**
- A duplicate payment was missing from the state table in both versions (scenario 4).
- Two old filters were folded into another one without saying so, in both versions (scenario 2).
- The v1.1 agent did not ask whether real voice recordings stayed in the EU. The v1.0 agent did (scenario 6).
- A 25-minute meeting is still offered for very small jobs.

**Limits**
- The rules and the pass criteria were written by the same author, and several criteria describe what v1.1 set out to do.
- Each version ran once per scenario. v1.0 was not run again for scenarios 1 to 5.
- People and outside services were simulated.
