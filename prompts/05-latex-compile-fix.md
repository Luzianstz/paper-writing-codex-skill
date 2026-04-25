# 05-latex-compile-fix

## Use Case

Use this prompt to fix LaTeX compilation problems based on real logs, reproducible errors, and real project files.

## When to Use

Use this when:

- the paper no longer compiles
- a recent edit broke references, macros, bibliography, or environments
- the build system reports a concrete LaTeX error or warning cluster
- you need the smallest safe repair instead of speculative cleanup

## Required Inputs

- the real compile command or build workflow
- the actual compile log or error output
- the relevant source files
- any environment detail needed to reproduce the problem

## Copy-and-Paste Prompt

```text
Use paper-writing-codex-skill to fix this LaTeX compile problem based on the real repository and real compile logs.

Follow this workflow exactly: Plan -> Execute -> Review in a Real Environment.

Plan:
- Inspect the real source files, build command, and compile log first.
- Identify the smallest file set that can explain the failure.
- Propose a minimal repair plan with acceptance criteria tied to an actual compile outcome.
- State which files should remain untouched unless the evidence requires them.

Execute:
- Fix only issues supported by the real compile log or reproducible run result.
- Do not guess at unrelated fixes or perform speculative refactors.
- Do not fabricate missing packages, references, citations, numbers, or content.
- Do not make unrelated large changes while repairing compilation.
- Re-run the real compile or the closest available validation after the patch.

Review:
- Hand off to a newly opened Independent Reviewer Agent.
- The reviewer must not be the same agent that executed the fix.
- The reviewer must not trust the executor's self-summary.
- The reviewer must inspect real files, real diffs, real paths, and the real compile log or rerun result.
- If review fails, send the smallest required repair to a new Executor Agent.

Return:
- the minimal repair plan
- the root-cause explanation
- the exact files changed
- the rerun compile result
- reviewer handoff instructions
```

## Variables to Replace

- replace "this LaTeX compile problem" with the actual failing target
- attach the real compile command and log
- include the actual file paths involved

## Expected Output

- a root-cause-focused repair plan
- a minimal compile-fix patch
- before-and-after compile notes
- explicit residual risk if the environment blocks full validation

## Review Requirements

- verify that the failure was reproduced or evidenced by real logs
- verify that the patch matches the logged root cause
- verify that the compile rerun result supports the claimed fix
- verify that unrelated files were not changed

## Common Failure Modes

- guessing at fixes without reading the real log
- changing many files when one local fix would work
- claiming a compile fix without rerunning validation
- masking the real error with superficial edits
- treating warnings and errors as the same severity
