# 02-minimal-revision

## Use Case

Use this prompt to request a tightly scoped revision that improves wording, clarity, or consistency while preserving the original paper structure and intent.

## When to Use

Use this when:

- the draft is mostly correct and only needs careful refinement
- the author wants a conservative editing pass
- broad rewriting would create risk or review overhead
- the revision target is known but should remain minimal

## Required Inputs

- the exact section or files to revise
- the revision goal
- any explicit do-not-touch constraints
- compile expectations if LaTeX structure may be affected

## Copy-and-Paste Prompt

```text
Use paper-writing-codex-skill to perform a minimal revision of the specified LaTeX paper content.

Follow this workflow exactly: Plan -> Execute -> Review in a Real Environment.

Plan:
- Inspect the real target files first.
- Propose the smallest revision plan that solves the stated problem.
- Name the files to edit and the files that must remain untouched.
- State acceptance criteria in terms of clarity, fidelity, and compile safety.

Execute:
- Make only the smallest useful changes.
- Preserve the author's intent, paper structure, claims, references, numbering, and variable meaning unless explicitly asked otherwise.
- Do not fabricate experiments, numbers, citations, or conclusions.
- Do not do unrelated large rewrites.
- If LaTeX is touched, perform a compile check whenever the environment allows it.

Review:
- Open a new Independent Reviewer Agent after execution.
- The reviewer must not be the same agent that executed the changes.
- The reviewer must not trust the executor's self-summary.
- The reviewer must inspect real files, real diffs, real paths, and real compile logs or run results when available.
- If review fails, assign the smallest necessary repair to a new Executor Agent.

Return:
- the minimal plan
- the applied changes
- what stayed untouched
- compile-check notes
- reviewer handoff notes
```

## Variables to Replace

- replace "specified LaTeX paper content" with the real section or file scope
- replace the stated problem with the actual revision goal
- add any hard exclusions such as figures, bibliography, or equations

## Expected Output

- a small scoped edit plan
- minimal revised text or patch
- explanation of preserved boundaries
- compile or validation notes

## Review Requirements

- confirm that the diff is small and relevant
- confirm that untouched areas remained untouched
- confirm that no scientific meaning was changed without permission
- confirm that any LaTeX-touching edit was validated or flagged

## Common Failure Modes

- rewriting too much
- changing claims along with wording
- modifying references or equations incidentally
- skipping compile validation after touching LaTeX
- reporting success without independent review
