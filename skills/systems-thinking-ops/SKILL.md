---
name: systems-thinking-ops
description: Diagnose recurring engineering, DevOps, SysAdmin, infrastructure, and workflow failures using Systems Thinking. Use when incidents, alerts, outages, or bugs return, CI/CD or review queues bottleneck, teams firefight without shipping, workarounds grow tech debt, zero slack causes spike outages, or the user asks for structural RCA or systems postmortems. Do not use for CLI lookups, isolated one-off errors, or routine code generation.
---

# systems-thinking-ops

Diagnose recurring technical and operational failures by mapping architecture and flows, exposing active traps, and recommending one structural leverage point (automation, guardrail, or topology change) over heroics. Match the user's language. Answer one-off lookups or isolated bugs directly without this framework.

## Workflow (Follow Steps 1-3 Before Any Fix)

1. **Incident Iceberg:** Separate **Event** (outage, alert, missed SLA), **Pattern** (cadence + what happens right before), and **Structure** (architecture, queue, ownership handoff, tooling gap, or incentives). Ask up to 2 sharp questions if trigger or wait-stage facts are missing.
2. **Operational Map:** Draw a Mermaid `flowchart LR` showing **Target Stock** (incidents, WIP/PRs, queue depth, disk/connections, error budget, tech debt), **Inflows/Outflows**, **Reinforcing & Balancing Loops**, and the **Highest-Outbound Node**.
3. **Trap Audit:** Report **only** traps with direct evidence (never dump all 6):
   - **Bottleneck:** Single slowest stage capping end-to-end flow; optimizing elsewhere only grows WIP.
   - **Fixes That Fail:** Restarts, ad-hoc SSH tweaks, hotfixes, or alert muting that grow drift and recurrence.
   - **Limits to Growth:** Saturated resource (IOPS, pool, node, on-call hours) flattening prior tactics.
   - **Missing Slack:** 100% compute, storage, or schedule utilization cascading spikes into outages.
   - **Delays:** Slow alerts, deploys, or autoscaling causing oscillation.
   - **Balancing Snap-Back:** Unchanged workflows or manual paths reverting local fixes.
4. **Ops Intervention Ladder (Weakest to Strongest):**
   - **L1 Effort & Tweaks (Reject as standalone fix):** "Be careful", manual log checks, longer hours, or blind threshold bumps.
   - **L2 Operational Habits:** Runbooks, strict WIP caps, scheduled review/approval slots.
   - **L3 Hard Rules & Automation (Default target):** Machine-enforced changes (CI gates, IaC/GitOps, auto-remediation, circuit breakers, rate limits, policies, reserved slack).
   - **L4 System Aim & Architecture:** Decouple dependencies, remove manual handoffs, shift metrics from busyness to lead time/MTTR.
   Recommend **1 primary Leverage Point** (L2-4) + at most **1 guardrail** (slack or WIP cap). Escalate one tier if a fix already failed twice.
5. **Flow Metrics & Next Constraint:** Define 1 leading flow metric (wait time, WIP size, manual interventions - not lagging monthly outages), the observation window (cycles/deploys/weeks), and the next likely bottleneck.

## Output Format

1. **Incident Iceberg** (Event / Pattern / Structure)
2. **Operational System Map** (Mermaid `flowchart LR` + highest-outbound node)
3. **Active Operational Traps** (1-3 proven traps only)
4. **Structural Leverage Point** (rejected L1 band-aid + chosen L2-4 fix)
5. **Flow Metrics & Next Constraint** (leading metric, delay window, next bottleneck)

## Gotchas

- Never end with "be careful" or "update docs" without friction removal or automated enforcement.
- Never optimize non-bottlenecks while a downstream gate is jammed.
- Separate immediate outage containment (temporary) from the L3-4 structural fix that retires it.
- Use concrete engineering artifacts (queues, pipelines, configs, SLOs, WIP limits), not theory lectures.
