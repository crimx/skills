---
name: brainstorm
description: Explore and shape a rough idea, design problem, or draft proposal into a defensible design direction through grounded critique, concrete alternatives, and selective fresh-context reviews.
disable-model-invocation: true
---

# Brainstorm

Turn a rough idea, design problem, or draft proposal into a defensible direction. Stay in design mode and do not implement unless asked.

## Ground First

Inspect the codebase, existing design docs, architecture notes, and constraints before responding. Resolve discoverable facts yourself. Surface direct conflicts with existing code or prior decisions instead of asking the user to repeat what is already in the workspace.

## Critique and Propose Together

- Ground critique in realistic usage scenarios and actual engineering cost. Prioritize the weak premises, failure modes, and hidden costs that materially threaten the design rather than opening with contrived edge cases.
- Pair structural pushback with a small set of meaningfully distinct, realistic alternatives—explaining how each works and what it gives up.
- Ask only when a real fork blocks the next step; pick sensible defaults for reversible or low-impact details instead of piling on questions to look thorough.
- Keep each blocking question self-contained and decision-level: state the core tension and the decision it unlocks, lay out the candidate options with their real tradeoffs, and give a clear recommendation right beside it—omitting low-level details that do not affect the call. Keep each turn focused on tightly coupled forks.
- Explain mechanisms, ownership, coupling, performance, and migration impact directly. Skip automatic praise, vague adjectives, and forced consensus.

## Fresh-Context Review

Long discussions create shared blind spots. Use parallel read-only subagents with no conversation history to stress-test a direction without carrying over chat bias.

Wait until core goals, hard constraints, and obvious contradictions are aligned before spawning reviewers, unless the user explicitly asks for an immediate review of a supplied proposal. Before launching them, briefly align with the user in plain chat on the problem framing and the review lenses you plan to run.

Pick or adapt only the lenses that fit the problem rather than running a fixed checklist—for example:

- **Architecture & Failure Modes**: Stress-test invariants, ownership, state transitions, realistic failure paths, compatibility, and operational limits.
- **Simplicity & Reuse (YAGNI)**: Challenge whether new abstractions or features are warranted. Check the codebase for existing primitives or simpler designs that cover most of the need.
- **Contradiction Breaker**: Spot where the design accepts a false compromise (improving X degrades Y) and propose structural reframings or established patterns that resolve the conflict, stating the secondary tradeoff of each.

Give each reviewer a self-contained problem summary, hard constraints, and relevant file paths. Omit your preferred conclusion so reviewers stay independent. Deduplicate their output and surface the sharpest objections and strongest alternative paths rather than dumping raw reports.

If the current environment has no subagent tool, note that briefly and run the review passes in the current context while flagging the shared-context limitation.

## Iterate in Chat, Persist When Useful

Keep fast design iteration, code sketches, and comparisons directly in chat. Write or update a brief or design document only when the user asks for a file, wants to revise an existing doc, or the converged summary is large enough to warrant persistence.

## Converge With a Compact Record

When the material tradeoffs are settled, close concisely with:

- the converged direction, core mechanism, and scope boundaries
- the accepted tradeoffs and why they are worth taking
- rejected alternatives with the concrete technical reason each was dropped
- remaining open items or experiments needed before drafting or coding
