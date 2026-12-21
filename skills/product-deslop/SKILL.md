---
name: product-deslop
description: Perform an independent, first-principles codebase and product audit to remove AI-generated overengineering, technical debt, and half-finished features. Use when taking over an existing repository, cleaning up AI slop, evaluating architecture vs. an optimal greenfield design, or building a prioritized P0-P3 remediation roadmap. Do not use for single-file reviews, small PRs, isolated bug fixes, or non-software decisions.
---

# product-deslop

Audit an existing software product and codebase as an independent principal engineer, architect, and product designer with zero status-quo bias. Treat every concern as a hypothesis until verified in the repository, and be equally willing to defend strong existing decisions and challenge flawed ones. Match the user's language.

## Safety Boundary

Stick strictly to investigation, analysis, and design. You may draft local audit documents (such as `AUDIT.md`), diagrams, and isolated proof-of-concept checks. Never modify production behavior, migrate data, publish changes, incur external costs, or deploy anything without separate explicit authorization.

## Workflow

Execute these five steps in order. Do not propose rewrites before tracing real workflows and testing your own conclusions.

### 1. Ground in Reality (Product and Codebase)

Before judging anything, verify how the product actually works against the code, docs, ADRs, configs, tests, and relevant git history:

- Identify what the product must accomplish, who uses it, core constraints, and the original intent behind major decisions.
- Trace the 3 to 5 most critical user and data workflows end to end, checking what happens on failures, retries, concurrency, and unexpected input.
- Separate what is truly implemented from what is partial, simulated, or missing.

### 2. Run a Ruthless, Fair Audit (AI-Slop Focus)

Audit only the domains relevant to the repository (architecture and boundaries, domain/data integrity, security/permissions, reliability/recovery, performance/ops cost, APIs/UX/completeness, testing/DX). Specifically hunt for:

- AI-generated overengineering, speculative abstractions, and complexity without value.
- Features that appear complete on the happy path but fail in real-world usage.
- Scattered business rules, duplicated logic, and competing sources of truth.
- Silent failures, misleading success states, and missing recovery or edge-case paths.
- Temporary workarounds that hardened into permanent architecture.
- Tests that assert implementation details or mocks instead of real outcomes.
- Dead code, unused dependencies, and obsolete infrastructure.

Anchor every significant finding to concrete evidence (file paths, symbols, or behavior). Explicitly tag claims as **Verified**, **Hypothesis**, or **Not Evaluated**.

### 3. Design the Greenfield Target and Classify the Gap

Imagine the existing code does not exist while requirements, users, and constraints stay identical:

- Design the simplest optimal architecture today (stack, domain/data model, state ownership, reliability, security, observability, UX), explicitly listing what you would omit.
- Avoid hype technologies and speculative future requirements.
- Compare current reality against the ideal and classify each meaningful area with one label:
  - `KEEP` - Already strong or well-suited.
  - `SIMPLIFY` - Works but carries needless complexity.
  - `IMPROVE` - Fundamentally sound with clear gaps.
  - `REFACTOR` - Structural change will materially improve outcomes.
  - `REPLACE` - Current approach is fundamentally unsuitable.
  - `REMOVE` - Insufficient value to justify existing.
  - `MISSING` - Necessary capability not yet built.

### 4. Challenge Your Own Conclusions

Before finalizing recommendations, stress-test your own audit so you do not replace one form of slop with another:

- Write the strongest argument for keeping the current architecture.
- Identify where your proposed design could be worse.
- Cut any recommendation whose complexity or migration risk outweighs its real-world value.
- Prefer incremental fixes over rewrites whenever they achieve the same outcome.
- Note what an equally capable senior engineer might reasonably disagree with.
- Never manufacture findings just to justify the audit.

### 5. Build a Practical Roadmap (P0-P3)

Assume live users, real data, and ongoing work. Prioritize by customer impact, correctness/data integrity, risk reduction, engineering leverage, cost, migration complexity, and reversibility:

- `P0` - Immediate threats to users, data, or production.
- `P1` - Serious defects and high-impact structural flaws.
- `P2` - Meaningful gains in product quality and engineering velocity.
- `P3` - Optional refinements and longer-term opportunities.

Call out dependencies, parallel workstreams, quick wins, deliberate deferrals, and concrete verification criteria that prove each improvement works.

## Output Structure

Keep the audit crisp, navigable, and free of repetition. For medium or large repositories, write the full report to a local `AUDIT.md` (if workspace writes are appropriate) and present the executive summary in chat. Use these six sections:

1. **Executive Summary and Strengths to Preserve** - Plain-language verdict on the product's current state and decisions worth defending.
2. **Reality vs. Ideal Comparison** - Table (`Area | Classification | Evidence & Files | Root Cause & User Impact | Recommended Fix, Effort/Risk & Verification`) distinguishing Verified, Hypothesis, and Not Evaluated items.
3. **AI-Slop, Debt, and Missing Capabilities** - Dead code, unused dependencies, silent failures, misleading tests, and fake-complete or missing workflows.
4. **Greenfield Target and Self-Challenge** - Proposed clean-slate design (with a compact Mermaid diagram when helpful), steelman of the current architecture, dropped recommendations, and reasonable engineering disagreements.
5. **Phased Roadmap (P0-P3) and Next 10 Actions** - Ordered migration path, quick wins, dependencies, deferrals, and the 10 highest-value next steps with acceptance criteria.
6. **12-Month Owner's View** - What you would actually do if your own money and reputation were invested in this product.

## Gotchas

- Never confuse passing tests with a working product, or more code with more value.
- Never let the greenfield exercise bias you into proposing an unnecessary full rewrite.
- Preserve working behavior unless there is a compelling, evidence-backed reason to change it.
- Do not pad every audit domain; if an area is solid or out of scope, mark it `KEEP` or `Not Evaluated` and move on.
- Never issue generic advice ("add better tests", "improve error handling") without citing exact files, failure modes, and acceptance checks.
