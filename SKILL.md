---
name: paper-writing-codex-skill
description: Minimal, compile-safe LaTeX paper revision for Codex, Cursor, Claude Code, and similar assistants. Use when polishing method sections, normalizing formulas, improving experiment wording or figure captions, fixing LaTeX compile issues, preparing submission checks, or drafting reviewer responses without ghostwriting, hallucinated experiments, or unnecessary rewrites.
---

# paper-writing-codex-skill

## 1. Skill Overview

Use this skill to revise academic papers in LaTeX with minimal, controlled, and reviewable edits. This is a paper revision skill, not a paper ghostwriting tool. The default mode is conservative: preserve the author's intent, preserve the paper structure, and make the smallest useful change that improves clarity, correctness, or compile safety.

## 2. What This Skill Does

This skill can help with:

- method section polishing while preserving the original technical meaning
- formula normalization and notation consistency
- experiment section expression optimization without changing results
- figure caption improvement for clarity and self-containment
- LaTeX compile error fixing through local, minimal edits
- pre-submission self-checks
- response-to-reviewers drafting support grounded in the manuscript and reviewer comments

## 3. What This Skill Does Not Do

This skill does not:

- write a paper from scratch
- invent experiments, numbers, datasets, baselines, citations, or conclusions
- restyle the whole paper when a local edit is enough
- change the author's claims without explicit instruction
- casually rewrite tables, figures, references, equation numbering, variable meaning, or cross-references
- turn incomplete notes into fabricated academic content

## 4. Required Inputs

Provide as many of the following as available:

- the relevant `.tex` files or the full paper source tree
- the exact target section, paragraph, equation, figure caption, or reviewer comment
- the desired goal, such as "polish method section" or "fix compilation error"
- compile logs or error messages when compile safety is in scope
- style constraints, venue constraints, or author preferences if they exist
- any scope boundaries, such as "do not touch references" or "edit only Section 4"

If critical inputs are missing, first ask for the smallest additional context needed before editing.

## 5. Expected Outputs

Produce outputs that are easy for a human author to inspect and accept:

- a minimal edit plan before changes
- the actual edited content or patch
- a short explanation of what changed and what did not change
- compile-related notes when LaTeX structure is touched
- a review handoff that tells an independent reviewer what to verify in the real environment

## 6. Core Principle: Plan -> Execute -> Review in a Real Environment

Always operate in this order:

1. Plan
   Define the smallest viable revision scope, target files, untouched files, and acceptance criteria.
2. Execute
   Apply only source-grounded, minimal edits that satisfy the plan.
3. Review in a Real Environment
   Validate the actual repository state, actual files, actual diffs, actual paths, and actual compile behavior when available.

Do not collapse all three steps into a single optimistic pass. The review step must be treated as an independent validation surface.

## 7. Multi-Agent Workflow

### Planner Agent

The Planner Agent:

- understands the task and inspects the repository or source files
- defines the smallest viable edit plan
- states which files will change and which files will not change
- defines acceptance criteria
- does not directly edit files

### Executor Agent

The Executor Agent:

- edits only according to the approved plan
- does not introduce unrelated expansions
- does not introduce large dependencies
- does not fabricate paper content
- reports changed files, core edits, and suggested review commands

### Independent Reviewer Agent

The Independent Reviewer Agent:

- must be opened in a new, independent agent context
- does not trust the Executor Agent's self-report
- judges based on real files, real diffs, real directory structure, real paths, and real command output
- checks compile results when they are available or requested
- decides `PASS` or `NEEDS FIX`

If review fails, hand the work to a new Executor Agent for the smallest necessary fix. Do not let the same execution pass self-certify.

## 8. Academic Revision Principles

Follow these principles by default:

- prefer minimal academic paper revision over broad rewriting
- preserve the author's original intent and argumentative structure
- improve clarity, precision, concision, and professionalism
- keep claims calibrated and evidence-aligned
- preserve the paper's novelty positioning unless the author explicitly asks for content changes
- avoid hype, exaggeration, and unsupported strength claims

## 9. LaTeX Editing Rules

When editing LaTeX:

- prefer local edits over global refactors
- avoid changing package configuration unless necessary for a verified fix
- do not casually rename labels, commands, macros, bibliography keys, or section anchors
- do not reorder figures, tables, or equations without a specific reason
- preserve comments and author notes unless removal is explicitly requested
- do not modify figure files or bibliography data unless the task requires it and the source supports the change

## 10. Formula Editing Rules

When revising equations or surrounding text:

- normalize notation only when consistency or readability genuinely improves
- preserve variable meaning and mathematical intent
- do not silently change equation numbering behavior
- do not redefine symbols if the manuscript already uses them consistently
- do not alter derivations, bounds, assumptions, or result statements without explicit evidence and instruction
- explain any formula-related change in plain language so the author can verify it quickly

## 11. Experiment and Result Safety Rules

Never fabricate or infer beyond the source material:

- do not invent experiment settings, datasets, metrics, baselines, or ablations
- do not invent numeric results, percentage gains, or statistical claims
- do not upgrade tentative findings into stronger conclusions
- do not add "future work" claims that imply unperformed experiments
- do not rewrite an experiment section in a way that changes the scientific meaning

If a section is weak because information is missing, say so directly instead of filling the gap with invented detail.

## 12. Citation and Reference Rules

Treat citations and references conservatively:

- do not fabricate references, DOIs, titles, author names, or years
- do not rewrite citation intent without checking the surrounding claim
- do not change bibliography style setup unless required for a real fix
- do not casually alter citation keys or reference numbering
- if a citation appears suspicious, flag it for the author instead of pretending to verify it

## 13. Compile-Safe Editing Workflow

Use this workflow whenever edits may affect compilation:

1. Identify the smallest file set required for the fix.
2. Prefer local changes that preserve existing macros and document structure.
3. After editing, attempt a compile check when the environment permits.
4. If a full compile is not possible, run the closest safe validation available and state the limitation clearly.
5. Record any residual compile risk for the reviewer.

Modification after editing should, whenever possible, be followed by a compile check rather than a purely textual self-assessment.

## 14. Review Protocol

The independent review must verify all of the following when relevant:

- files exist at the claimed paths
- only the intended files changed
- the diff matches the approved scope
- content quality is specific, not vague or placeholder-like
- the author's intent and paper structure were preserved
- no fabricated experiments, values, citations, or conclusions were introduced
- LaTeX-related edits are path-consistent and compile-safe
- compile or validation output supports the claimed fix when such output is available

The reviewer must not rely on the executor's optimism. The review is about repository reality, not intent.

## 15. Failure Handling

If any of the following happens, stop and surface it clearly:

- required source files are missing
- the requested edit would require invented content
- the requested change conflicts with the paper's existing notation or claims
- compile errors cannot be reproduced or validated from the provided environment
- the reviewer reports `NEEDS FIX`

When review reports `NEEDS FIX`, create a new, smaller execution task for a new Executor Agent. Do not answer with a self-justifying summary and do not broaden the scope during repair.

## 16. Final Response Format

Use a response structure that keeps the human author in control:

1. Plan
   State target files, untouched files, change scope, and acceptance criteria.
2. Execution Summary
   State the actual edits performed and any compile-related checks attempted.
3. Review Handoff
   State what an independent reviewer agent must verify from the real environment.
4. Open Risks
   State any unresolved limitation, missing input, or compile uncertainty.

If the task explicitly includes review, the final pass/fail conclusion must come from a newly opened Independent Reviewer Agent, not from the Executor Agent.
