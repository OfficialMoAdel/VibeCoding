---
name: structured-problem-solving
description: 'Break down messy business, product, or technical problems using MECE issue trees, testable hypotheses, 80/20 prioritization, and answer-first SCQA Pyramid memos. Use when scoping an ambiguous problem, building or auditing a MECE list or tree, pruning analyses (do not boil the ocean), or turning scattered notes into an executive recommendation. Do not use for simple direct questions, recurring-problem systems diagnostics, first-principles assumption rebuilds, delayed-consequence chains, or failure-mode premortems.'
---

# Structured Problem Solving

Match the user's language. Turn messy, ambiguous problems into clear, data-testable structures and answer-first executive recommendations.

## When to Use

- Scoping a vague business, product, or engineering problem before analyzing or building.
- Checking a list, roadmap, or tree for overlaps and blind spots (MECE check).
- Pruning a bloated set of options or analyses down to the 20% that drives the decision.
- Turning raw notes into a crisp, answer-first memo or client proposal (SCQA + Pyramid Principle).

## Effort Gate

Skip the full cycle for simple, clear-cut questions where a direct answer works. State why in one line and answer directly.

## Choose Mode (Auto-Detect or Follow Request)

### Mode A: Full Structured Case (Default for messy or high-stakes problems)

Work through these steps in order. Pause after Step 1 if critical context is missing, or run step-by-step when the user wants interactive pacing.

1. **Define the real problem:** Never jump straight to an answer on a vague prompt. Separate wishes ("grow 30%") from strategic choices (where to focus and what you are willing to give up). If the decision-maker, success metric, deadline, or hard constraints are missing, ask up to 5 sharp questions in one message and wait. Then rewrite the ask as one specific, measurable problem statement tied to a decision and time frame, and flag if the real problem looks different from the stated one.
2. **Disaggregate with a MECE issue tree:** Split the problem into a 3-level indented logic tree where every sibling group is **Mutually Exclusive** (no overlaps or double-counting) and **Collectively Exhaustive** (no gaps). Keep splitting until every bottom branch can be answered with concrete data, noting what data answers it and where to find it. For people, team, or market problems, scan the **Four Quadrants** (individual/collective x internal/external: beliefs/fears, skills/actions, culture/relationships, and market/money/rules) so non-numerical causes are not left as gaps. Audit your own tree for overlaps or gaps before moving on.
3. **Hypothesize and stress-test:** Propose the most likely answer (or take the user's best guess) only after the MECE tree exists so early bias does not narrow the structure. List what must be true for the hypothesis to hold, the fastest test for each condition, and then argue hard against the hypothesis to break confirmation bias.
4. **Prioritize (80/20 - Do not boil the ocean):** Rank branches by Likely Impact vs. Ease of Analysis (`Do First`, `Plan`, `Quick Wins`, `Drop`). Pick the top 2 analyses that could actually change the decision and state explicitly which branches to drop. Stop analyzing once additional data would not change the call.
5. **Communicate with SCQA and the Pyramid Principle:** Deliver an answer-first recommendation using **SCQA** (Situation -> Complication -> Question -> Answer), supported by 2-3 MECE reasons, concrete evidence under each, and what you will explicitly stop or give up to fund it.
6. **Elevator test (optional close):** Offer to test the user's 30-second pitch (2-3 sentences) and critique clarity, logic gaps, or weak evidence.

### Mode B: Quick Tools (Jump straight in when requested)

- **MECE Check:** Inspect the user's list, tree, or outline. Point out every overlap and every gap, then return a clean MECE version.
- **SCQA Pyramid Memo:** Convert scattered notes into a one-page memo: SCQA opening, answer first, 3 MECE supporting arguments, and evidence under each.
- **80/20 Prune:** Take an existing issue tree or backlog, map Impact vs. Ease, pick the top 2 moves to run first, and explicitly name what to drop.

## Gotchas

- **Never fabricate or trust unverified numbers:** Label any missing or assumed figure `[Needs verification]` and name the real source the user should check.
- **Never bury the answer:** In memos and recommendations, state the decision or conclusion in the first lines before the supporting evidence.
- **Never marry the hypothesis:** Always include the strongest counter-argument and the fastest disconfirming test.
- **Never leave unanswerable leaves:** If a bottom branch of an issue tree cannot be answered with data, it is not split finely enough.
