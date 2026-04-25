# Section-Level Editing Workflow

## Goal

Use this workflow for a local edit to one section, subsection, caption group, or other narrow target.

## Step 1: Planner Agent

The Planner Agent must:

1. inspect the real target section and nearby dependencies
2. define the exact file and paragraph scope
3. call out nearby equations, captions, or references that may be affected
4. state which files should remain untouched
5. define narrow acceptance criteria for the local edit

## Step 2: Executor Agent

The Executor Agent must:

1. revise only the named section scope
2. preserve author intent, result claims, and structural boundaries
3. avoid changing neighboring content unless the plan explicitly allows it
4. perform a compile check if LaTeX structure or references are touched
5. report the exact local changes made

## Step 3: Independent Reviewer Agent

The Independent Reviewer Agent must be newly opened and must:

1. verify that only the intended section scope changed
2. inspect the real diff for spillover edits
3. verify path consistency and any affected references
4. inspect compile logs or rerun results when available
5. decide `PASS` or `NEEDS FIX`

## Step 4: Minimal Repair Loop

If the reviewer finds spillover, unsupported edits, or compile risk:

1. open a new Executor Agent
2. fix only the flagged local issue
3. reopen a fresh Independent Reviewer Agent

## Exit Condition

The workflow is complete only when the independent reviewer confirms that the local edit stayed local, remained faithful, and did not create validation issues.
