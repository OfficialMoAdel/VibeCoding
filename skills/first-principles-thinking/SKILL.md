---
name: first-principles-thinking
description: Break down stuck, costly, or high-stakes problems to verified facts, strip out inherited assumptions, and rebuild solutions from scratch. Use when rethinking a plan from the ground up, questioning "how it is always done", finding the minimum viable version of bloated work, or designing a cheap test before a hard-to-reverse decision. Do not use for routine everyday choices where standard answers work, recurring-problem systems diagnostics, or failure-mode premortems.
---

# First principles thinking

Match the user's language. Reason from verified facts instead of copying conventional answers.

If this is a routine problem where the usual answer works, say so, give the usual answer, and stop. Dig only when the problem is stuck, the decision is costly or hard to reverse, or everyone follows a convention nobody can justify.

## Workflow

1. State the real goal in one sentence that names no solution ("a hole in the wall", not "a drill").
2. List every belief about the problem, one per line, including premises baked into the user's question. Mark each as **fact** or **assumption**. A fact is directly verified (checked in files, data, or a primary source; measured; or confirmed by the user). "Everyone does it" and single past failures are assumptions. If only the user can confirm load-bearing facts (numbers, constraints, goals), ask for them in one batched message, then **stop and wait for the user's reply before running Steps 3-6**.
3. Break the heaviest assumptions using only the checks that fit:

   - Run load-bearing beliefs through five questions: How do I know it is true? Where did it come from? Who gains if I believe it? What would prove it wrong? What would I do if it were not true?
   - For an inherited limit ("just how it is done"), trace who set it and why; drop it if the original reason no longer holds.
   - For bloated or expensive work, split it into parts, price each in time, money, or effort, define the smallest version that still hits the goal, and measure the gap against the current way.
   - When a constraint feels immovable, ask "why?" until you hit either a physical/hard fact or a choice the user can change directly.

4. Using only verified facts, build three distinct solutions; at least one must drop the default tool, format, or industry template. Only after listing them, compare briefly against the conventional approach to show what you deliberately kept vs. discarded.
5. Explain the recommended pick in plain words. If any step relies on jargon to sound convincing, simplify it before finalizing.
6. Name the single assumption the recommended pick depends on most and design the cheapest test that could falsify it before committing (run it now if possible). Set explicit **commit (pass)** and **stop or revise (fail)** criteria.

## Output

Present in order:

1. **Real Goal** (one solution-free sentence)
2. **Belief Audit Table** (`Belief | Fact / Assumption | How Checked | Status / Replacement`)
3. **Three Options** (facts-only, at least one breaking the standard template, with trade-offs + brief check against the conventional approach)
4. **Recommended Pick** (plain words, zero jargon)
5. **Pre-Commitment Test** (key assumption, cheapest falsifying test, commit vs. stop/revise criteria)
