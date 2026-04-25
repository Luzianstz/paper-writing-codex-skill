# LaTeX Paper Revision Workflow

## Goal

Use this workflow for a paper-level revision pass that may touch multiple sections but should still remain conservative and reviewable.

## Step 1: Planner Agent

The Planner Agent must:

1. inspect the real repository, source tree, and requested scope
2. identify the smallest file set that may need changes
3. list files that must remain untouched
4. define acceptance criteria for writing quality, factual fidelity, and compile safety
5. produce a concise execution plan without editing files

## Step 2: Executor Agent

The Executor Agent must:

1. execute only the approved plan
2. keep revisions minimal and source-grounded
3. avoid unrelated rewrites, speculative cleanups, and dependency additions
4. note any compile-sensitive changes
5. run a compile check when the environment permits
6. report changed files, key edits, validation attempts, and reviewer handoff notes

## Step 3: Independent Reviewer Agent

The Independent Reviewer Agent must be opened in a fresh context and must:

1. ignore the executor's confidence level
2. inspect the real changed files
3. inspect the real diff against the approved scope
4. verify path consistency and touched-file consistency
5. inspect compile logs or rerun results when available
6. decide `PASS` or `NEEDS FIX`

## Step 4: Minimal Repair Loop

If the reviewer returns `NEEDS FIX`:

1. create a new Executor Agent
2. assign only the smallest repair required by the review findings
3. avoid widening the scope during repair
4. reopen a fresh Independent Reviewer Agent after the repair

## Exit Condition

Stop only when the independent reviewer confirms that the real repository state matches the planned scope and safety requirements.
