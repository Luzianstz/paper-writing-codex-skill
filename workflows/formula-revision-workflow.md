# Formula Revision Workflow

## Goal

Use this workflow for equation normalization, symbol cleanup, or other math-writing revisions that require semantic caution.

## Step 1: Planner Agent

The Planner Agent must:

1. inspect the real equations, nearby text, and notation definitions
2. inspect implementation references when they are relevant
3. define the smallest notation-change scope
4. list every file that may need synchronized symbol updates
5. define acceptance criteria for notation consistency, semantic fidelity, and compile safety

## Step 2: Executor Agent

The Executor Agent must:

1. edit only the approved equations, notation references, and closely related text
2. preserve variable meaning and equation numbering behavior
3. avoid unexplained shorthand and notation drift
4. check equation labels, cross-references, and macros after editing
5. run a compile check when the environment allows it
6. report each notation change and why it was made

## Step 3: Independent Reviewer Agent

The Independent Reviewer Agent must be newly opened and must:

1. inspect the real equations and real diff
2. verify that symbol meaning did not change unintentionally
3. verify consistency across text, equations, and any provided code or pseudocode
4. verify path consistency, label consistency, and compile output when available
5. decide `PASS` or `NEEDS FIX`

## Step 4: Minimal Repair Loop

If the reviewer finds semantic drift, inconsistent renaming, or compile breakage:

1. open a new Executor Agent
2. repair only the specific notation issue
3. reopen a fresh Independent Reviewer Agent

## Exit Condition

The workflow ends only when the independent reviewer confirms that the formulas are clearer, consistent, and still faithful to the manuscript and implementation context.
