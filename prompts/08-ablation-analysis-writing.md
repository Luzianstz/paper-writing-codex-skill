# 08-ablation-analysis-writing

## Use Case

Use this prompt to refine ablation-analysis writing so it is precise, comparative, and evidence-grounded without creating new results.

## When to Use

Use this when:

- ablation analysis exists but reads weakly
- comparisons between variants need clearer language
- the author wants stronger explanation without overstating evidence
- ablation tables are present and the text should align more tightly with them

## Required Inputs

- the existing ablation table or result summary
- the current ablation-analysis text
- the meaning of each variant if not obvious from the paper
- any constraints on claim strength or untouched sections

## Copy-and-Paste Prompt

```text
Use paper-writing-codex-skill to improve the ablation-analysis writing in this LaTeX paper.

Follow this workflow exactly: Plan -> Execute -> Review in a Real Environment.

Plan:
- Inspect the real ablation text, table, figure, and variant descriptions first.
- Propose the smallest useful plan for improving comparative clarity.
- State which files or paragraphs may change and which files must remain untouched.
- Define acceptance criteria that preserve evidence, meaning, and compile safety.

Execute:
- Improve the wording of ablation analysis while keeping it tightly grounded in the existing evidence.
- Preserve all reported results, variant names, and claim boundaries unless explicit evidence supports a correction.
- Do not fabricate experiments, numbers, interpretations, citations, or future work claims.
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
- the revised ablation-analysis text or patch
- a note explaining how the analysis remains evidence-grounded
- compile-check notes
- reviewer handoff instructions
```

## Variables to Replace

- replace "ablation-analysis writing" with the actual subsection or file scope
- attach the current ablation table and text
- provide any variant definitions if they are unclear

## Expected Output

- a scoped plan for ablation text revision
- improved analysis wording
- notes confirming evidence alignment
- compile or validation notes

## Review Requirements

- verify that every comparative claim is supported by existing results
- verify that no new experiment or interpretation was invented
- verify that variant names and references remain accurate
- verify compile safety after any LaTeX edits

## Common Failure Modes

- embellishing weak evidence into strong conclusions
- inventing reasons for performance changes
- drifting away from the actual ablation table
- confusing variant names or conditions
- rewriting the whole experiment section unnecessarily
