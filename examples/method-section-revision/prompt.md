# Prompt

Use this prompt to demonstrate minimal method-section revision on the toy LaTeX snippet in this folder.

```text
Use paper-writing-codex-skill on examples/method-section-revision/before.tex.

Follow this workflow exactly: Plan -> Execute -> Review in a Real Environment.

Planner Agent:
- Inspect the real file first.
- Propose the smallest useful method-section revision plan.
- State what should change and what should remain untouched.

Executor Agent:
- Apply only minimal edits that improve clarity, ordering, and academic tone.
- Preserve the original method meaning, variables, and claims.
- Do not fabricate experiments, citations, numbers, or extra method details.
- Do not perform unrelated rewrites.
- If LaTeX structure is touched, attempt a compile-oriented sanity check when possible.

Independent Reviewer Agent:
- Must be opened in a new agent context.
- Must not be the same agent that executed the edit.
- Must not trust the executor's self-summary.
- Must inspect the real files, real diff, real paths, and any available validation results.
- If review fails, send the smallest required fix to a new Executor Agent.
```
