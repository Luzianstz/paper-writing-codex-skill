# prompts

This directory stores copy-ready prompts for the most common paper-revision tasks supported by the skill.

## Files

- `01-paper-diagnosis.md`: inspect a paper before editing
- `02-minimal-revision.md`: request the smallest useful scoped revision
- `03-method-section-polishing.md`: polish method sections without changing claims
- `04-formula-normalization.md`: normalize notation and equation style safely
- `05-latex-compile-fix.md`: repair verified LaTeX compile problems from real logs
- `06-figure-caption-polishing.md`: improve caption clarity and self-containment
- `07-experiment-section-polishing.md`: tighten experiment writing without changing results
- `08-ablation-analysis-writing.md`: improve ablation analysis wording from existing evidence
- `09-response-to-reviewers.md`: draft reviewer responses without fabricating work
- `10-final-submission-check.md`: run a conservative pre-submission sweep

Every prompt in this folder enforces `Plan -> Execute -> Review in a Real Environment`, requires a new independent reviewer agent, and forbids hallucinated experiments or unrelated rewrites.
