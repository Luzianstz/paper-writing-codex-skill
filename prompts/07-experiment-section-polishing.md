# 07-experiment-section-polishing

## Use Case

Use this prompt to improve the experiment section's clarity, structure, and analytic tone while preserving the reported evidence exactly.

## When to Use

Use this when:

- the experiment section is hard to follow
- result interpretation is repetitive or weakly structured
- setup descriptions need tighter wording
- the author wants clearer top-tier style without altering evidence

## Required Inputs

- the experiment section source
- tables, figures, or result summaries referenced by the text
- any constraints on untouched claims or wording
- compile expectations if LaTeX structure may change

## Copy-and-Paste Prompt

```text
Use paper-writing-codex-skill to polish the experiment section of this LaTeX paper.

Follow this workflow exactly: Plan -> Execute -> Review in a Real Environment.

Plan:
- Inspect the real experiment section, referenced tables and figures, and nearby result statements first.
- Propose the smallest useful plan for improving clarity and structure.
- Name the files to edit and the files that must remain untouched.
- Define acceptance criteria that preserve evidence, claims, and compile safety.

Execute:
- Improve wording, organization, transition quality, and analysis readability.
- Preserve all reported results, numbers, dataset names, baseline names, and conclusions unless explicit evidence and instructions justify a change.
- Do not fabricate experiments, ablations, metrics, citations, or new claims.
- Do not make unrelated large rewrites.
- If LaTeX is touched, perform a compile check whenever possible.

Review:
- Hand off to a newly opened Independent Reviewer Agent.
- The reviewer must not be the same agent that executed the edits.
- The reviewer must not trust the executor's self-summary.
- The reviewer must inspect real files, real diffs, real paths, and real compile logs or run results when available.
- If review fails, send the smallest required correction to a new Executor Agent.

Return:
- the minimal plan
- the revised experiment text or patch
- a note confirming preserved evidence
- compile-check notes
- reviewer handoff instructions
```

## Variables to Replace

- replace "experiment section" with the actual section name or file scope
- attach the real text and any referenced table or figure context
- add venue or style constraints if available

## Expected Output

- a scoped experiment-polishing plan
- improved experiment prose
- preservation notes for results and claims
- compile or validation notes

## Review Requirements

- verify that numbers, results, and claims are unchanged
- verify that tables and figures referenced in text still align
- verify that no unsupported interpretation was added
- verify compile safety for touched files

## Common Failure Modes

- strengthening claims while "improving" wording
- changing result interpretation beyond the evidence
- desynchronizing text from tables or figures
- inventing missing setup details
- making section-wide rewrites when local edits suffice
