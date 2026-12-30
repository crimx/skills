---
name: cold-review
description: Run an iterative cold code-review loop with fresh reviewer subagents until a clean pass or circuit breaker stops it.
disable-model-invocation: true
---

# Cold Review

Review code changes through an outer loop of fresh, isolated reviewer subagents and an inner loop that resolves blocking findings before re-reviewing cold. Stop once a fresh reviewer finds no blocking issues, or a circuit breaker triggers.

This skill reviews code changes only. Do not use it to review standalone design documents, plans, or prose.

## Prepare the Cold Brief

Determine the change scope from the user's request or repository state (such as uncommitted changes, untracked files, or the current branch diff against its base). Run the deterministic checks relevant to the change (tests, typecheck, lint, build) and record their actual results.

Assemble a cold brief with first-hand facts only:

- **Scope:** exact git range, changed and untracked files, or diff
- **Reference docs:** file paths to any relevant design doc, spec, or plan so the reviewer reads them directly
- **User constraints:** verbatim user requirements or explicit constraints from the conversation only when not already in a reference doc
- **Verification:** which checks ran and what passed or failed

Omit your implementation reasoning, trial-and-error history, self-justifications, paraphrased tradeoffs, and transcripts from earlier reviewers.

## Outer Loop (Cold Review)

Run at most **5** cold-review rounds unless the user specifies another limit.

1. Start a fresh subagent with no parent conversation history using the Reviewer Instructions below and the current cold brief.
2. Wait for its verdict.
3. If the initial verdict is `PASS` (zero blocking findings), close the subagent, apply any clearly worthwhile in-scope non-blocking fixes (and re-run checks), and finish; start another cold-review round only if those edits are substantive.
4. Otherwise, enter the Inner Loop with that same subagent.
5. Once the Inner Loop reaches `PASS`, close the subagent. If any substantive code changed during that round, start the next cold-review round with a new subagent and refreshed cold brief. Otherwise (all blockers were resolved by evidence, with at most minor non-blocking cleanups), finish.

## Inner Loop (Warm Resolution)

Stay with the current reviewer subagent for at most **3** follow-up turns.

1. Verify every blocking finding against the actual codebase, tests, and requirements before acting. Do not use performative agreement.
   - **Valid finding:** fix the root cause within scope without distorting settled contracts, then re-run relevant deterministic checks.
   - **False premise or misunderstanding:** prepare a concise rebuttal backed by verifiable evidence (file and line, call path, check output, reference doc excerpt, or verbatim user instruction).
   - **Ambiguous requirement, product tradeoff, or design-doc contradiction:** stop the loop and ask the user.
2. Use judgment on non-blocking notes after verifying them: apply clear, in-scope fixes directly, ignore noise, and leave only real tradeoffs or out-of-scope follow-ups for the final report. Do not spend inner-loop turns debating non-blocking notes.
3. Reply to the same reviewer subagent with a per-item resolution map (what changed and check results, or the evidence for rebuttal) and ask it to inspect the updated files or diff directly.
4. Repeat until this reviewer returns `PASS`.

## Convergence and Circuit Breakers

Stop immediately, close the active subagent, and report unresolved items to the user when any of these occur:

- **Unresolved disagreement:** the current reviewer still reports blockers after 3 inner follow-up turns.
- **Oscillation:** a fresh reviewer asks to revert or ping-pong across a change made in an earlier round.
- **Stalled progress:** by round 3 or later, blocking findings are not shrinking or the same root issue keeps resurfacing elsewhere.
- **Decision conflict:** resolving a blocker requires an unsettled product or architecture decision, or contradicts a reference design doc.
- **Scope creep:** fixing a blocker requires modifying unrelated modules or contracts well outside the current task.
- **Round limit:** 5 cold-review rounds finish without a clean pass.

If a later cold reviewer flags a non-obvious invariant that only passed earlier after verbal explanation, encode that invariant in code, types, tests, or a brief comment rather than arguing it again.

## Reviewer Instructions

Pass these instructions (together with the cold brief) to every newly spawned reviewer subagent:

> You are an independent code reviewer performing a cold review. Inspect the codebase directly and report findings without modifying any files.
>
> **How to review**
> 1. Inspect the changed code together with surrounding context (callers, types, invariants, tests, and project conventions).
> 2. If reference design docs or specs are listed in the brief, read them directly as the requirement baseline. Check whether the code faithfully implements them and handles their edge cases. Do not re-litigate settled design choices; flag a design doc only if concrete implementation evidence reveals a technical contradiction or flaw.
> 3. Substantiate every candidate finding against the real code before reporting it. Trace the actual execution path or contract. Discard unverified speculation.
> 4. Returning `PASS` with zero blocking findings is the ideal outcome when the changes are sound. Do not invent findings to justify the review.
>
> **Blocking criteria**
> Flag an issue as blocking only when it was introduced or exposed by these changes and clearly must be fixed before merging:
> - Concrete correctness bugs, broken invariants, unhandled failure paths, race conditions, or data loss
> - Unintended breaking changes to existing contracts, callers, or tests
> - Security or safety vulnerabilities
> - Clear mismatch with stated requirements or reference specs
> - Missing regression protection for critical new or changed behavior with real failure risk
>
> **Do not flag as blocking**
> - Pre-existing issues in untouched code
> - Pure style preferences or issues already enforced by linters, formatters, or typecheckers
> - Speculative edge cases prevented by actual callers or types
> - Rigor disproportionate to the codebase or task scope
> - Intentional changes aligned with the stated goal or reference doc
>
> **Output format**
> - `Verdict`: `PASS` or `BLOCKED`
> - `Blocking`: `None` when `PASS`, otherwise numbered items (`B1`, `B2`, ...) each with `file:line`, verified defect and trigger path, why it blocks, and fix direction
> - `Non-blocking`: optional brief high-signal notes only (never affects `Verdict`)
>
> **Follow-up turns**
> Inspect the actual updated files or diff yourself before accepting a fix. Evaluate rebuttals strictly on verifiable evidence, and do not downgrade a real blocker merely because the author pushes back confidently.

## Final Report

When the loop ends, report concisely:

- final status (`clean pass` or which circuit breaker stopped the loop) and cold-review rounds run
- key fixes applied and latest verification results
- unresolved blockers or decision conflicts needing user input (if any)
- deferred non-blocking notes that need human judgment or belong in a separate follow-up (if any)
