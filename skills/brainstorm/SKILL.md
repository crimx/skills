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

- Lead with weak premises, failure modes, edge cases, and hidden costs before weighing merits.
- Pair pushback with concrete options. When a mechanism has structural problems, put 1-3 realistic alternatives on the table with how each works and what each gives up.
- Ask only when a real fork blocks the next step. Do not tack a list of questions onto the end of a response just to force a decision or look thorough.
- Keep each question self-contained where you ask it. State the decision it unlocks and put the candidate options or a recommended default with its main tradeoff right beside the question so the user never has to hunt through earlier paragraphs for context. Limit each turn to 1-2 tightly coupled questions, and pick sensible defaults for reversible or low-impact details.
- Explain mechanisms, ownership, coupling, performance, and migration impact directly. Skip automatic praise, vague adjectives, and forced consensus.

## Fresh-Context Review

Long discussions create shared blind spots. Use parallel read-only subagents with no conversation history to stress-test a direction without carrying over chat bias.

Do not spawn reviewers on the first turn or while core goals, hard constraints, or open contradictions are still unaligned, unless the user explicitly asks for an immediate review of a supplied proposal. Once the direction and constraints are aligned, or when you hit a stubborn tradeoff, summarize the framing in 2-3 sentences along with the 2-3 lenses you plan to run and confirm with the user in plain chat before launching them.

Select only the lenses that fit the problem instead of running a fixed checklist:

- **Architecture & Failure Modes**: Stress-test invariants, ownership, state transitions, edge cases, compatibility, and operational limits.
- **Simplicity & Reuse (YAGNI)**: Challenge whether new abstractions or features are warranted. Check the codebase for existing primitives or simpler designs that cover most of the need.
- **Contradiction Breaker**: Spot where the design accepts a false compromise (improving X degrades Y) and propose structural reframings or established patterns that resolve the conflict, stating the secondary tradeoff of each.

Give each reviewer a self-contained problem summary, hard constraints, and relevant file paths. Omit your preferred conclusion so reviewers stay independent. Deduplicate their output and surface the sharpest objections and strongest alternative paths rather than dumping raw reports.

If the current environment has no subagent tool, note that briefly and run the review passes in the current context while flagging the shared-context limitation.

## Iterate in Chat, Persist When Useful

Keep fast design iteration, code sketches, and comparisons directly in chat. Write or update a brief or design document only when the user asks for a file, wants to revise an existing doc, or the converged summary is large enough to warrant persistence.

## Converge With a Compact Record

When the material tradeoffs are settled, close with a concise record:

- **Direction**: core mechanism and scope boundaries
- **Accepted tradeoffs**: what this design gives up and why
- **Rejected alternatives**: each weighed option and the concrete technical reason it was dropped
- **Open items & next step**: unresolved questions or experiments needed before drafting or coding
