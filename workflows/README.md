# workflows

This directory stores executable multi-agent workflows for common paper-revision tasks.

## Files

- `latex-paper-revision-workflow.md`: end-to-end workflow for paper-level revision
- `section-level-editing-workflow.md`: workflow for a narrow section edit
- `formula-revision-workflow.md`: workflow for notation and equation revision
- `compile-and-verify-workflow.md`: workflow for compile-sensitive changes

Each workflow requires a Planner Agent, an Executor Agent, and a newly opened Independent Reviewer Agent. Review decisions must come from real files, real diffs, real logs, and real path checks.
