# Prompt

Use this prompt to demonstrate conservative formula normalization on the toy LaTeX snippet in this folder.

```text
Use paper-writing-codex-skill on examples/formula-normalization/before.tex.

Follow this workflow exactly: Plan -> Execute -> Review in a Real Environment.

Planner Agent:
- Inspect the real equations, nearby prose, and any implementation references first.
- Propose the smallest notation-normalization plan.
- State which symbols should be standardized and what must remain unchanged.

Executor Agent:
- Normalize notation conservatively.
- Preserve mathematical meaning, equation structure, and variable semantics.
- Avoid over-compressed shorthand such as unexplained CE().
- Keep formulas consistent with the described implementation context.
- Do not fabricate derivations, experiments, citations, numbers, or unrelated rewrites.
- If LaTeX is touched, attempt a compile-oriented sanity check when possible.

Independent Reviewer Agent:
- Must be opened in a new agent context.
- Must not be the same agent that executed the edit.
- Must not trust the executor's self-summary.
- Must inspect the real files, real diff, real paths, and any available validation results.
- Must verify equation-to-text and equation-to-code consistency.
- If review fails, send the smallest required fix to a new Executor Agent.
```
