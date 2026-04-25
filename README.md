# paper-writing-codex-skill

A public-release-ready skill for Codex, Cursor, Claude Code, and similar coding assistants that helps revise academic papers with a minimal, author-controlled workflow.

It is designed for compile-safe LaTeX editing, top-tier paper writing style, formula normalization, and targeted revision support without unnecessary rewrites. The skill is intentionally conservative: it should not invent experiments, citations, numbers, or paper content, and it should not rewrite sections that do not need revision.

## What It Does

- Polish method sections while preserving technical meaning.
- Normalize formulas and notation for clarity and consistency.
- Optimize experiment wording without changing results or claims.
- Improve figure captions for precision and readability.
- Fix LaTeX compile errors safely and locally.
- Run a concise pre-submission checklist.
- Assist with response-to-reviewers drafting and revision planning.

## Design Principles

- Minimal academic paper revision instead of broad restyling.
- Human-controllable edits with clear plans and scoped changes.
- Compile-safe LaTeX changes that protect structure and intent.
- Strong writing quality aimed at top-tier conference and journal style.
- No hallucinated experiments, numbers, references, or unsupported claims.

## Workflow

The skill follows a simple `plan -> execute -> review` loop:

1. Plan the smallest useful set of revisions.
2. Execute only the approved, source-grounded edits.
3. Review for technical fidelity, writing quality, and LaTeX safety.

## Intended Use

Use this skill when you want an assistant to improve an academic paper without losing the author's voice, damaging LaTeX, or adding unsupported content.

Version 1 is intentionally concise for a clean first public release and easy publication to GitHub.
