# 03-method-section-polishing

## Use Case

Use this prompt to polish the method section while preserving technical meaning, novelty framing, and the original algorithmic content.

## When to Use

Use this when:

- the method section is correct but awkwardly written
- transitions, assumptions, or module descriptions need clarification
- the section sounds informal, repetitive, or under-explained
- the author wants better top-tier paper style without changing the method itself

## Required Inputs

- the method section source
- nearby notation or definitions if the method references equations
- constraints on what must remain unchanged
- venue or tone preferences if known

## Copy-and-Paste Prompt

```text
Use paper-writing-codex-skill to polish the method section of this LaTeX paper.

Follow this workflow exactly: Plan -> Execute -> Review in a Real Environment.

Plan:
- Inspect the real method-section files and any nearby notation definitions first.
- Propose the smallest useful plan for improving clarity, flow, and precision.
- State which paragraphs, equations, captions, or macros may need edits and which files should remain untouched.
- Define acceptance criteria that preserve technical meaning and compile safety.

Execute:
- Improve organization, sentence flow, terminology consistency, and academic tone.
- Preserve the author's original intent, novelty framing, assumptions, and variable meaning.
- Do not invent method details, experiments, citations, numbers, or conclusions.
- Do not perform unrelated large rewrites.
- If LaTeX is touched, perform a compile check whenever possible.

Review:
- Hand off to a newly opened Independent Reviewer Agent.
- The reviewer must not be the same agent that executed the edits.
- The reviewer must not trust the executor's self-summary.
- The reviewer must check real files, real diffs, real paths, and real compile logs or run results when available.
- If review fails, send the smallest required fix to a new Executor Agent.

Return:
- the minimal plan
- the revised method text or patch
- a note on what was deliberately preserved
- compile-check notes
- reviewer handoff instructions
```

## Variables to Replace

- replace "method section" with the actual section name if needed
- attach the real source files or pasted section text
- add constraints on equations, figures, or claims that must not change

## Expected Output

- a scoped plan for method polishing
- improved method prose
- explicit preservation notes for meaning and structure
- compile or validation notes

## Review Requirements

- verify that the technical method is unchanged
- verify that claims were not strengthened spuriously
- verify that notation references still align with the surrounding text
- verify that modified LaTeX compiles or that residual risk is stated

## Common Failure Modes

- rewriting the method as if it were a new contribution
- removing technical caveats for fluency
- changing symbol meaning in text but not in equations
- adding novelty claims not supported by the draft
- failing to isolate the edit scope
