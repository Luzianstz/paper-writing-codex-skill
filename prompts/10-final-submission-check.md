# 10-final-submission-check

## Use Case

Use this prompt to run a conservative final submission check across the paper before upload, camera-ready submission, or internal sign-off.

## When to Use

Use this when:

- the paper is close to submission
- you want a final pass over clarity, consistency, and LaTeX safety
- small issues may remain across sections, equations, captions, or references
- the team wants a structured review without triggering a global rewrite

## Required Inputs

- the full paper source tree or final submission files
- the target venue if formatting or style constraints matter
- any known final concerns
- compile or packaging instructions if available

## Copy-and-Paste Prompt

```text
Use paper-writing-codex-skill to run a final submission check on this LaTeX paper.

Follow this workflow exactly: Plan -> Execute -> Review in a Real Environment.

Plan:
- Inspect the real repository, paper source files, and submission-relevant artifacts first.
- Propose the smallest useful final-check plan.
- State which files may receive tiny fixes and which areas must remain untouched unless a real issue is found.
- Define acceptance criteria for submission readiness, consistency, and compile safety.

Execute:
- Run a global but conservative check across writing quality, formula consistency, captions, references, and LaTeX structure.
- Prefer tiny fixes and explicit issue reports over broad rewriting.
- Do not fabricate experiments, numbers, citations, or conclusions.
- Do not make unrelated large edits during this final pass.
- After any LaTeX changes, perform a compile check whenever possible.

Review:
- Hand off to a newly opened Independent Reviewer Agent.
- The reviewer must not be the same agent that executed the final check.
- The reviewer must not trust the executor's self-summary.
- The reviewer must inspect real files, real diffs, real paths, and real compile logs or run results when available.
- If review fails, send the smallest required correction to a new Executor Agent.

Return:
- the minimal final-check plan
- any tiny fixes applied
- a concise issue list for anything intentionally left unresolved
- compile-check notes
- reviewer handoff instructions
```

## Variables to Replace

- replace "this LaTeX paper" with the actual submission repository or file scope
- provide venue constraints if relevant
- add any known final concerns or packaging requirements

## Expected Output

- a submission-check plan
- tiny final fixes or a concise issue list
- explicit notes on untouched areas
- compile or validation notes

## Review Requirements

- verify that the check covered the intended submission surface
- verify that any fixes are small and relevant
- verify that no unrelated global rewrite occurred
- verify that compile or packaging validation supports the claimed readiness

## Common Failure Modes

- treating a final check as an excuse for broad rewriting
- finding issues but failing to tie them to real files
- claiming readiness without validating compile-sensitive changes
- changing formulas, captions, or references unnecessarily
- mixing unresolved risks with confident success language
