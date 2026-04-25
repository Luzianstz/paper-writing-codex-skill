# paper-writing-codex-skill

[简体中文](./README.zh-CN.md)

`paper-writing-codex-skill` is an open-source skill for Codex, Cursor, Claude Code, and similar assistants. It helps revise LaTeX papers with minimal, reviewable, compile-safe edits. It is not a paper ghostwriting tool.

## What This Skill Promises

- Minimal academic paper revision instead of whole-paper rewriting
- Compile-safe LaTeX editing whenever structure is touched
- Better method, experiment, and caption writing without changing scientific meaning
- Formula normalization and notation consistency
- Human-controllable workflow with explicit scope
- No hallucinated experiments, numbers, citations, or conclusions
- No unnecessary rewrites when a local fix is enough
- Independent review in the real environment

## Who This Is For

This repository is for researchers, students, and engineers who:

- write papers in LaTeX and want safer AI assistance
- want method sections polished without changing technical meaning
- need experiment wording improved without invented results
- want clearer figure captions, notation, and rebuttal text
- prefer small, reviewable diffs over opaque full rewrites

## What This Repository Contains

This repository is a reusable skill and content library for academic paper revision. The canonical instruction file is [SKILL.md](./SKILL.md), which defines:

- the safety boundaries
- the operating workflow
- the multi-agent role split
- the final response structure

The repository also includes prompts, guides, workflows, checklists, and toy examples so the skill is easier to evaluate, reuse, and extend.

## Core Workflow

The skill is built around:

`Plan -> Execute -> Review in a Real Environment`

1. Plan the smallest viable revision scope.
2. Execute only source-grounded edits in the target files.
3. Review the real files, real diffs, real paths, and real validation results in an independent pass.

The reviewer must not trust the executor's self-summary. If review fails, the repair should go to a new executor with a smaller, tighter task.

## What It Can Help With

- method section polishing
- formula normalization
- experiment section wording cleanup
- figure caption improvement
- LaTeX compile issue fixing
- pre-submission checks
- response-to-reviewers drafting support

## What It Will Not Do

- write a paper from scratch
- invent experiments, datasets, baselines, metrics, or numbers
- fabricate citations or conclusions
- rewrite the whole paper when a local revision is enough
- silently change the author's claims, structure, or notation

## Quick Start

1. Read [SKILL.md](./SKILL.md).
2. Pick a task prompt from [prompts/](./prompts/README.md).
3. Optionally inspect the examples in [examples/](./examples/README.md).
4. Give the assistant the actual LaTeX source tree, target section, compile log, or reviewer comments.
5. Ask the assistant to follow this repository's workflow exactly.
6. Require an independent reviewer pass before accepting the result.

Example request:

```text
Use $paper-writing-codex-skill to polish the method section and normalize formulas.
Preserve the paper structure, avoid unsupported claims, and follow Plan -> Execute -> Review in a Real Environment.
```

## Repository Layout

```text
.
|-- .github/
|-- agents/
|-- checklists/
|-- examples/
|   |-- formula-normalization/
|   |-- latex-compile-fix/
|   `-- method-section-revision/
|-- guides/
|-- prompts/
|-- references/
|   `-- style-notes/
|-- workflows/
|-- README.md
|-- README.zh-CN.md
`-- SKILL.md
```

## How To Use The Repository

- Use [SKILL.md](./SKILL.md) as the canonical instruction file.
- Use [prompts/](./prompts/README.md) for task-specific starting prompts.
- Use [guides/](./guides/README.md) for editing principles and style rules.
- Use [workflows/](./workflows/README.md) for multi-agent execution patterns.
- Use [checklists/](./checklists/README.md) for review and acceptance checks.
- Use [examples/](./examples/README.md) to understand the intended "small diff, big clarity gain" style.

## Why The Examples Matter

The examples in this repository are intentionally short and synthetic:

- they show what minimal revision looks like in practice
- they avoid real unpublished paper content
- they demonstrate local improvements instead of broad rewrites
- they make the repository easier to inspect on GitHub

## Multi-Agent Design

The repository is designed around role separation:

- Planner Agent: defines the smallest viable edit plan
- Executor Agent: edits only within the approved scope
- Independent Reviewer Agent: checks real repository state in a fresh context

The review should be grounded in reality:

- actual files
- actual diffs
- actual paths
- actual compile or validation output when available
- actual content quality against the repository promises

## Contributing

Contributions are welcome, especially when they improve safety, clarity, or reviewability.

- Read [CONTRIBUTING.md](./CONTRIBUTING.md) before opening a pull request.
- Do not submit real unpublished paper PDFs or private manuscript material.
- Prefer small, inspectable improvements to prompts, guides, workflows, checklists, and examples.
- Keep contributions aligned with the repository's "not a ghostwriting tool" positioning.

## License

This project is released under the [MIT License](./LICENSE).
