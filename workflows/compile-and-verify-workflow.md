# Compile and Verify Workflow

## Goal

Use this workflow whenever the requested change may affect LaTeX compilation, references, macros, or packaging.

## Step 1: Planner Agent

The Planner Agent must:

1. inspect the real build command, template, and failure context
2. identify the smallest suspected file set
3. define success in terms of an actual rerun or validation result
4. state which unrelated files should remain untouched
5. produce a minimal repair and verification plan without editing files

## Step 2: Executor Agent

The Executor Agent must:

1. reproduce or inspect the real compile failure context
2. patch only the files supported by the evidence
3. avoid speculative fixes outside the logged problem
4. rerun the real compile or the closest safe validation
5. record the rerun outcome and any residual limitation

## Step 3: Independent Reviewer Agent

The Independent Reviewer Agent must be newly opened and must:

1. inspect the real changed files and real diff
2. inspect the real compile log, rerun output, or validation output
3. verify that the patch matches the actual failure mode
4. verify path consistency and touched-file consistency
5. decide `PASS` or `NEEDS FIX`

## Step 4: Minimal Repair Loop

If the reviewer reports failure:

1. open a new Executor Agent
2. repair only the remaining verified issue
3. rerun the relevant validation
4. reopen a fresh Independent Reviewer Agent

## Exit Condition

The workflow ends only when the independent reviewer confirms that the real validation evidence supports the claimed fix.
