# 06-figure-caption-polishing

## Use Case

Use this prompt to improve figure captions so they are concise, precise, and informative without changing the scientific content of the figure.

## When to Use

Use this when:

- captions are too vague or too short to stand alone
- the figure content is clear but the caption is awkward
- terminology in the caption is inconsistent with the main text
- the author wants top-tier paper style for visual explanations

## Required Inputs

- the current caption text
- surrounding figure discussion if needed
- any naming conventions used elsewhere in the paper
- the constraint that figure content itself should not change unless requested

## Copy-and-Paste Prompt

```text
Use paper-writing-codex-skill to polish the figure captions in this LaTeX paper.

Follow this workflow exactly: Plan -> Execute -> Review in a Real Environment.

Plan:
- Inspect the real caption text and its nearby discussion first.
- Propose the smallest useful caption-editing plan.
- State which figure environments or files may change and which files should remain untouched.
- Define acceptance criteria for clarity, consistency, and compile safety.

Execute:
- Improve caption precision, readability, and self-containment.
- Preserve the actual figure content, labels, claims, and terminology unless explicit evidence supports a change.
- Do not invent experiment details, numbers, citations, or conclusions.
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
- the revised captions or patch
- notes on preserved figure meaning
- compile-check notes
- reviewer handoff instructions
```

## Variables to Replace

- replace "figure captions" with the actual figure numbers or file scope
- attach the real captions and nearby paragraph context
- add any venue-specific caption style rules

## Expected Output

- a caption-polishing plan
- improved captions
- notes about preserved scientific meaning
- compile or validation notes

## Review Requirements

- verify that the caption matches the actual figure content
- verify that no new claims or numbers were introduced
- verify terminology consistency with the main text
- verify LaTeX figure environments still compile cleanly

## Common Failure Modes

- making captions more fluent but less specific
- introducing conclusions not present in the figure
- changing label references accidentally
- rewriting surrounding text unnecessarily
- skipping compile checks after touching figure environments
