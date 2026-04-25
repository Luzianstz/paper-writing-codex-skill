# 04-formula-normalization

## Use Case

Use this prompt to normalize formulas, surrounding math prose, and notation so the manuscript reads consistently and matches the intended implementation.

## When to Use

Use this when:

- the same concept is written with inconsistent symbols
- equations use unclear shorthand or overloaded notation
- formula text and code implementation appear misaligned
- symbols, operators, or subscripts need top-tier paper-style cleanup

## Required Inputs

- the relevant equations and surrounding explanation
- any code, pseudocode, or implementation references needed to confirm symbol meaning
- known notation conventions already used in the paper
- compile expectations if equations or macros may change

## Copy-and-Paste Prompt

```text
Use paper-writing-codex-skill to normalize formulas and notation in this LaTeX paper.

Follow this workflow exactly: Plan -> Execute -> Review in a Real Environment.

Plan:
- Inspect the real equation source, nearby definitions, and implementation references first.
- Propose the smallest useful notation-normalization plan.
- Name the equations, macros, or paragraphs that need edits and the files that should remain untouched.
- Define acceptance criteria for notation consistency, semantic fidelity, and compile safety.

Execute:
- Normalize symbols, notation, operator spelling, and surrounding formula explanations conservatively.
- Preserve variable meaning, equation numbering behavior, and mathematical intent unless explicitly instructed otherwise.
- Avoid vague or over-compressed shorthand such as unexplained CE() style abbreviations when clearer notation is more appropriate.
- Ensure the paper's formulas remain consistent with the described algorithm and any provided code or pseudocode.
- Do not invent derivations, results, citations, numbers, or new method claims.
- Do not perform unrelated large rewrites.
- After touching LaTeX equations or macros, perform a compile check whenever possible.

Review:
- Hand off to a newly opened Independent Reviewer Agent.
- The reviewer must not be the same agent that executed the edits.
- The reviewer must not trust the executor's self-summary.
- The reviewer must inspect real files, real diffs, real paths, and real compile logs or run results when available.
- The reviewer must explicitly check notation consistency, equation-to-text consistency, and equation-to-code consistency when code context exists.
- If review fails, send the smallest required fix to a new Executor Agent.

Return:
- the minimal plan
- the normalized equations or patch
- a note explaining each notation change
- compile-check notes
- reviewer handoff instructions
```

## Variables to Replace

- replace "this LaTeX paper" with the actual file scope
- attach the real equations and nearby text
- provide code or pseudocode references if consistency with implementation matters

## Expected Output

- a notation-normalization plan
- minimally edited equations and explanations
- a change log for symbol or operator updates
- compile or validation notes

## Review Requirements

- verify that symbol meaning did not change unintentionally
- verify that notation is consistent across text, equations, and code references
- verify that over-shortened shorthand was not introduced
- verify that equation numbering, labels, and references remain correct
- verify compile safety after equation or macro edits

## Common Failure Modes

- renaming symbols inconsistently across the manuscript
- introducing shorthand like `CE()` without defining it
- changing mathematical meaning while "cleaning up" notation
- normalizing formulas without checking the implementation context
- fixing one equation while breaking labels or references elsewhere
