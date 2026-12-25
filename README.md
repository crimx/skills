# Skills

A collection of agent skills I use in real work.

Built around a few simple defaults: inspect context first, preserve intent, make invocation behavior deliberate, and keep skills small enough to compose.

## Install

```bash
npx skills add crimx/skills
```

## Skills

### Explicit invocation

These skills run only when called by name.

#### [`whats-missing`](skills/whats-missing/SKILL.md)

Pressure-test an idea before implementation. `whats-missing` acts like a senior collaborator: it inspects the available context, exposes weak assumptions, focuses discussion on decisions that can materially change the outcome, and pushes back on risky or needlessly complicated directions.

It asks one high-leverage question at a time and ends with a concise record of decisions, assumptions, risks, rejected options, and the recommended next step. It keeps the discussion focused on clarification and decision-making, without moving into implementation.

```text
/whats-missing We should rewrite the app in Rust.
```

#### [`brainstorm`](skills/brainstorm/SKILL.md)

Explore and shape a rough idea, design problem, or draft proposal before drafting or implementation. `brainstorm` grounds itself in the workspace first, leads with weak premises and failure modes paired with concrete alternatives, and stays in design mode without moving into implementation.

Once direction and constraints align, it can run parallel fresh-context review lenses (architecture, simplicity, and contradiction breaking) and closes with a compact record of the chosen direction, accepted tradeoffs, rejected alternatives, and next steps.

```text
/brainstorm how to structure plugin state synchronization across windows.
```

#### [`x-ray`](skills/x-ray/SKILL.md)

Align a draft with an existing editorial style while preserving its meaning. `x-ray` resolves the most relevant style source, derives a working style profile, and examines the writing at sentence, paragraph, and full-draft level.

The target can be a style guide, a reference corpus, a publication or brand, or another explicitly invoked style skill. This makes `x-ray` useful as a general editing engine that can be paired with project-specific voices.

```text
/x-ray this draft using the style in content/blog/.
```

```text
/x-ray this draft using /brand-style.
```

#### [`tidy`](skills/tidy/SKILL.md)

Refactor code after an implementation pass. `tidy` aligns behavior with business rules and architectural ownership, replaces symptom-level patches with root-cause fixes, and removes unnecessary complexity within the current scope.

```text
/tidy the implementation we just completed.
```

#### [`cold-review`](skills/cold-review/SKILL.md)

Run an iterative cold review on code changes. `cold-review` hands first-hand change context and any relevant design docs to a fresh reviewer subagent, resolves blocking findings in a focused back-and-forth with that reviewer, and repeats cold reviews until a fresh pass finds no blockers.

It stops early on clean passes, oscillation, stalled progress, scope creep, or unresolved tradeoffs that need a human decision.

```text
/cold-review the changes on this branch.
```

#### [`stick`](skills/stick/SKILL.md)

Turn supplied material into a compact structure that is easy to recall. `stick` starts with the target's core meaning or function, preserves its meaningful structure and distinctions, and adds one accurate memory cue when it improves retrieval.

For commands, it reads syntax left to right and expands abbreviations. For words and terms, it checks the real origin or formation before using a mnemonic. It stops once the target can be recalled.

```text
/stick this command: rsync -avz source/ user@host:/backup/
```

### Automatic invocation

These skills may activate automatically when a request matches their scope.

#### [`copywriting`](skills/copywriting/SKILL.md)

Keep copy direct, concrete, and grounded. `copywriting` avoids forced contrasts, meta-narration, assumed user journeys, vague positioning language, unsupported claims, and unnecessary repetition.

It applies automatically when drafting or revising copy.

#### [`gemini-copywriting`](skills/gemini-copywriting/SKILL.md)

A leaner version of `copywriting` for Gemini. Gemini needs fewer constraints and less guidance, so this skill keeps only the rules against rhetorical shortcuts.

#### [`product-launch-copywriting`](skills/product-launch-copywriting/SKILL.md)

Write concise, poetic copy for product launches and brand reveals. `product-launch-copywriting` shapes headlines, narration, hooks, story arcs, and closing lines around one audience and one central promise.

It applies automatically to product launch narratives and composes with the general `copywriting` guidelines.

#### [`visual-explainer`](skills/visual-explainer/SKILL.md)

Balance information density and visual clarity in diagrams, product illustrations, and visual UI sections. `visual-explainer` anchors each figure to one clear theme, expresses concepts through concrete forms and real artifacts rather than text-filled boxes, keeps concreteness even across peer elements, and trims redundancy without stripping visual craft.

It applies automatically when designing, refining, or reviewing explanatory visuals.

## License

[MIT](LICENSE)
