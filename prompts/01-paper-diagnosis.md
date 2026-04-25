# 01-paper-diagnosis

## Use Case

Use this prompt to diagnose the current state of a paper before making changes. It is designed to surface structure issues, clarity risks, notation inconsistencies, and compile-sensitive areas without immediately editing the manuscript.

## When to Use

Use this before any non-trivial revision, especially when:

- the paper is large and you need a scoped revision plan first
- multiple sections may have style or consistency issues
- you want to identify risky LaTeX areas before editing
- you need a reviewable baseline before delegating execution

## Required Inputs

- the LaTeX source tree or the relevant `.tex` files
- the target venue or style preference if available
- the user's revision goal
- any hard constraints such as untouched sections or compile requirements

## Copy-and-Paste Prompt

```text
Use paper-writing-codex-skill to diagnose this LaTeX paper before making edits.

Follow this workflow exactly: Plan -> Execute -> Review in a Real Environment.

Plan:
- Inspect the real repository and source files first.
- Produce the smallest useful diagnosis plan.
- State which files should be inspected closely and which files should remain untouched in this phase.
- Define acceptance criteria for a diagnosis-only pass.

Execute:
- Do not rewrite the paper yet unless a tiny clarification edit is explicitly requested.
- Identify issues in method writing, formulas, experiment wording, figure captions, references, and LaTeX structure.
- Call out compile-sensitive areas, cross-reference risks, notation inconsistencies, and unsupported claims.
- Do not fabricate experiments, numbers, citations, or conclusions.
- Do not make unrelated large-scale changes.

Review:
- Hand the result to a newly opened Independent Reviewer Agent.
- The reviewer must not be the same agent that executed the diagnosis.
- The reviewer must not trust the executor's self-summary.
- The reviewer must inspect real files, real paths, real diffs if any, and real compile logs or run results when available.
- If diagnosis quality or file scope is wrong, hand the fix to a new Executor Agent for the smallest necessary correction.

Output:
- a diagnosis summary
- a minimal revision plan
- a list of files to edit later
- a list of files that should stay untouched
- a reviewer handoff checklist
```

## Variables to Replace

- replace "this LaTeX paper" with the actual paper or repository path
- replace the revision goal with the user's actual goal
- add venue or style constraints if relevant

## Expected Output

- a concise diagnosis of the paper state
- prioritized revision opportunities
- a minimal future edit scope
- compile-risk notes
- explicit review handoff instructions

## Review Requirements

- confirm the diagnosis is grounded in real files
- verify that no unsupported edits were made during diagnosis
- verify that risky sections and untouched sections are named clearly
- verify that any claimed issue actually exists in the source

## Common Failure Modes

- jumping into rewriting before planning
- giving vague writing advice with no file grounding
- missing compile-sensitive sections
- overstating problems that are not visible in the source
- letting the executor self-certify the diagnosis
