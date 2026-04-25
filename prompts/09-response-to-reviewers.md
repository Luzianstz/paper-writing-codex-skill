# 09-response-to-reviewers

## Use Case

Use this prompt to draft or refine a response to reviewers that is respectful, precise, and fully grounded in the actual manuscript and completed work.

## When to Use

Use this when:

- reviewer comments need structured responses
- the draft rebuttal is too emotional, vague, or repetitive
- wording must be improved without overpromising changes
- the authors need help aligning responses with real manuscript edits

## Required Inputs

- the reviewer comments
- the relevant paper sections or revision diff
- any completed experiment results that are genuinely available
- any constraints on tone, venue, or response format

## Copy-and-Paste Prompt

```text
Use paper-writing-codex-skill to draft or revise a response to reviewers for this paper.

Follow this workflow exactly: Plan -> Execute -> Review in a Real Environment.

Plan:
- Inspect the real reviewer comments, manuscript sections, and actual revision evidence first.
- Propose the smallest useful response-writing plan.
- State which claims can be supported directly and which points require careful limitation.
- Define acceptance criteria for fidelity, tone, and evidence grounding.

Execute:
- Write a respectful, specific, evidence-grounded response.
- Tie each response to the real manuscript, real completed edits, or real completed experiments only.
- Do not fabricate experiments, numbers, citations, commitments, timelines, or future results.
- Do not promise uncompleted experiments or claim that an issue is fixed unless the repository or manuscript shows it.
- Do not make unrelated large rewrites to the paper during this response-writing task.
- If manuscript edits are made in support of the response, perform a compile check whenever possible.

Review:
- Hand off to a newly opened Independent Reviewer Agent.
- The reviewer must not be the same agent that executed the response drafting.
- The reviewer must not trust the executor's self-summary.
- The reviewer must inspect real files, real diffs, real paths, and real compile logs or run results when available.
- The reviewer must verify that each response claim is supported by actual manuscript content or actual completed work.
- If review fails, send the smallest required correction to a new Executor Agent.

Return:
- the minimal plan
- the revised reviewer response
- support notes for each key claim
- compile-check notes if any manuscript edits were made
- reviewer handoff instructions
```

## Variables to Replace

- replace "this paper" with the real paper or submission
- attach the real reviewer comments
- attach relevant revised text or completed experiment evidence
- add venue-specific rebuttal constraints if needed

## Expected Output

- a scoped rebuttal-writing plan
- improved reviewer responses
- claim-to-evidence support notes
- compile or validation notes if edits were made

## Review Requirements

- verify that every response is grounded in actual manuscript content or completed work
- verify that no new experiment or promise was invented
- verify tone is professional and not defensive
- verify any cited manuscript change exists in the real diff

## Common Failure Modes

- promising experiments that have not been run
- inventing additional evidence to satisfy a reviewer
- claiming manuscript changes that do not exist
- using overly aggressive or emotional tone
- blending rebuttal writing with unrelated paper rewrites
