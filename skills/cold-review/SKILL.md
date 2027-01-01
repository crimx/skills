---
name: cold-review
description: Run an iterative cold code-review loop with fresh reviewer subagents until a clean pass or stopping condition.
disable-model-invocation: true
---

# Cold Review

Stress-test code changes with fresh, isolated reviewer subagents until a clean cold pass is reached or the loop should stop.

This skill reviews code changes only. Do not use it to review standalone design documents, plans, or prose.

## The Cold Brief

Establish the change scope from the user's request or repository state (uncommitted changes, untracked files, or branch diff against its base) and run the relevant deterministic checks (tests, typecheck, lint, build) to record real results.

Give each fresh reviewer first-hand facts only:

- **Scope:** exact git range, changed and untracked files, or diff
- **Reference docs:** file paths to relevant design docs, specs, or plans so the reviewer reads them directly
- **User constraints:** verbatim user requirements or explicit constraints not already in a reference doc
- **Verification:** which checks ran and what passed or failed

Omit your implementation reasoning, trial-and-error history, self-justifications, paraphrased tradeoffs, and transcripts from earlier reviewers.

## Reading Review Feedback

A cold reviewer brings fresh eyes without sunk-cost bias, not final authority. It inspects locally with narrower context; you retain ownership of the broader architecture, product intent, and scope.

- **Keep the macro view.** Verify every finding against the actual codebase, tests, and requirements before acting, and separate factual reproducibility from real-world priority. Weigh each finding against realistic usage scenarios, project contracts, and actual engineering cost—do not get pulled into defending contrived edge cases at the expense of clarity, performance, or scope.
- **Fix causes at their source.** When a finding is real, trace why the flaw can happen (ownership, state model, invariant, or contract) and resolve the root cause. Avoid stacking local guards, special cases, or compensating patches merely to appease a reviewer.
- **Pause when fixes grow complex.** If resolving a finding starts adding layers, flags, or convoluted workarounds, stop and invert the question: are you solving or optimizing a problem that does not belong here, or is there a simpler design under which the problem stops existing altogether? When eliminating it requires revisiting an agreed design or widening scope, surface that to the user instead of patching around it.
- **Verify and rebut with evidence.** Avoid performative agreement. When a finding rests on a false premise, a contrived scenario outside realistic usage, or an intentional contract boundary whose defense is not worth its cost, rebut it concisely with verifiable facts (file and line, call path, check output, spec or contract excerpt, or concrete cost tradeoff). If later cold reviewers keep tripping over the same non-obvious invariant or intentional limit, encode it in code, types, tests, or a brief comment rather than arguing it again.
- **Use judgment on non-blocking notes.** Verify them like any other signal: apply clear, small, in-scope improvements directly, ignore noise or pure preferences, and hold back only genuine tradeoffs or out-of-scope follow-ups that actually call for a human decision.

## Review Loop

Alternate between fresh **cold** passes and focused **warm** resolution with the current reviewer, continuing only while the loop is genuinely converging toward a cleaner, lower-risk state:

- **Cold pass:** Start a fresh subagent with no parent conversation history, passing the Reviewer Instructions and the current cold brief.
- **On `PASS`:** Close the subagent. Apply any clearly worthwhile in-scope non-blocking fixes you choose to take (re-running checks) and finish; run another cold pass only if those edits turn out to be substantive.
- **On `BLOCKED` (warm resolution):** Stay with the same reviewer only while each turn adds a concrete fix or new verifiable evidence. Apply fixes (including any worthwhile in-scope non-blocking cleanups), re-run relevant deterministic checks, or prepare evidence-based rebuttals, then reply with a per-item resolution map asking it to inspect the updated diff or evidence directly. Do not spend warm turns debating non-blocking notes.
- **Re-review cold:** Once the current reviewer returns `PASS`, close it. If substantive code changed during that pass, refresh the cold brief and start a new cold pass with a fresh subagent; otherwise finish.

## When to Stop

Sound changes normally converge in one or two cold passes. Stop immediately, close the active subagent, and bring the situation to the user whenever convergence breaks down or crosses a decision boundary:

- **No new signal:** a warm exchange repeats existing positions without new code changes or verifiable evidence.
- **Diminishing returns or drift:** blocking findings stop shrinking, shift into marginal edge cases on otherwise sound code, or keep dragging on across passes without clearly reducing real risk.
- **Oscillation:** a fresh reviewer asks to revert or ping-pong across an earlier pass's change.
- **Fixes breeding fixes:** new blockers keep appearing inside earlier fixes, or complexity keeps compounding instead of simplifying the design.
- **Decision or spec conflict:** a sound fix requires an unsettled product or architecture choice, or contradicts a reference doc.
- **Scope expansion:** resolving the issue cleanly requires altering unrelated modules or contracts outside the task.

## Reviewer Instructions

Pass these instructions (together with the cold brief) to every newly spawned reviewer subagent:

> You are an independent code reviewer performing a cold review. Inspect the codebase directly and report findings without modifying any files.
>
> **How to review**
> 1. Inspect the changed code together with surrounding context (callers, types, invariants, tests, and project conventions).
> 2. If reference design docs or specs are listed in the brief, read them directly as the requirement baseline. Check whether the code faithfully implements them and handles their edge cases. Do not re-litigate settled design choices; flag a design doc only if concrete implementation evidence reveals a technical contradiction or flaw.
> 3. Substantiate every candidate finding against the real code before reporting it. Trace the actual execution path or contract, and check whether it matters in realistic usage rather than only under contrived or adversarial inputs. Discard unverified speculation.
> 4. Returning `PASS` with zero blocking findings is the ideal outcome when the changes are sound. Do not invent findings to justify the review.
>
> **Blocking criteria**
> Flag an issue as blocking only when it was introduced or exposed by these changes and clearly must be fixed before merging:
> - Concrete correctness bugs, broken invariants, unhandled failure paths, race conditions, or data loss on realistic usage paths
> - Unintended breaking changes to existing contracts, callers, or tests
> - Security or safety vulnerabilities
> - Clear mismatch with stated requirements or reference specs
> - Missing regression protection for critical new or changed behavior with real failure risk
>
> **Do not flag as blocking**
> - Pre-existing issues in untouched code
> - Pure style preferences or issues already enforced by linters, formatters, or typecheckers
> - Speculative edge cases prevented by actual callers or types
> - Technically reproducible but contrived or out-of-contract edge cases outside realistic usage, or rigor disproportionate to the codebase's contracts, performance, and size constraints
> - Intentional changes aligned with the stated goal or reference doc
>
> **Output format**
> - `Verdict`: `PASS` or `BLOCKED`
> - `Blocking`: `None` when `PASS`, otherwise numbered items (`B1`, `B2`, ...) each with `file:line`, verified defect and trigger path, why it blocks, and root cause or fix direction
> - `Non-blocking`: optional brief high-signal notes only (never affects `Verdict`)
>
> **Follow-up turns**
> Inspect the actual updated files or diff yourself before accepting a fix. Judge fixes, design simplifications, and rebuttals strictly on verifiable evidence and realistic impact, and do not downgrade a real blocker merely because the author pushes back confidently.

## Final Report

When the loop ends, report concisely:

- final status (`clean pass` or why the loop stopped) and cold passes run
- key fixes applied and latest verification results
- unresolved blockers or decision conflicts needing user input (if any): distill reviewer diagnostics to decision level—brief context, the core tension, and the candidate paths with their real tradeoffs and your recommendation—omitting file/symbol details that do not change the call
- deferred non-blocking follow-ups left for a separate pass or human call (if any)
