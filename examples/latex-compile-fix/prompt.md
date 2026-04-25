# Prompt

Use this prompt to demonstrate evidence-based LaTeX compile repair on the toy file in this folder.

```text
Use paper-writing-codex-skill on examples/latex-compile-fix/broken.tex.

Follow this workflow exactly: Plan -> Execute -> Review in a Real Environment.

Planner Agent:
- Inspect the real file and the real failure symptoms first.
- Propose the smallest compile-fix plan.
- State the expected root cause and what should remain untouched.

Executor Agent:
- Fix only issues supported by the real file content and real compile evidence.
- Do not guess at unrelated fixes.
- Do not fabricate content, citations, numbers, or structure changes.
- Do not perform unrelated rewrites.
- Re-run the compile or the closest available validation after the patch.

Independent Reviewer Agent:
- Must be opened in a new agent context.
- Must not be the same agent that executed the fix.
- Must not trust the executor's self-summary.
- Must inspect the real files, real diff, real paths, and the real compile result or validation evidence.
- If review fails, send the smallest required fix to a new Executor Agent.
```
