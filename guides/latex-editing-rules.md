# LaTeX Editing Rules

## Purpose

This guide records the main risks and constraints for editing LaTeX papers safely.

## Local-First Rule

Prefer the smallest local fix that solves the problem. Local edits are easier to review, less likely to break compilation, and less likely to disturb numbering or references.

## High-Risk Areas

Treat these areas as risky by default:

- macros and command definitions
- label and reference names
- bibliography keys and bibliography style setup
- float placement and figure environments
- math environments and aligned equations
- package imports and option lists
- custom build scripts or venue templates

## Safe Editing Habits

- inspect nearby definitions before editing commands or labels
- keep file paths and include statements consistent
- preserve comments that may explain template quirks
- check for cross-file consequences before renaming anything
- compile after edits when the environment allows it

## Unsafe Patterns

- globally replacing symbols or labels without scoped validation
- changing package configuration to fix a local content issue
- reordering figures, tables, or equations without necessity
- assuming a compile issue is fixed without rerunning the build
- touching bibliography data during an unrelated prose edit

## What To Do When Validation Is Limited

If a full compile cannot be run:

- state the limitation clearly
- run the closest safe validation available
- narrow the patch further
- hand the residual risk to the reviewer explicitly
