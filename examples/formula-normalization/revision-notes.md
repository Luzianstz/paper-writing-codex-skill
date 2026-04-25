# Revision Notes

## Scope

- normalize one toy training-objective paragraph and one displayed equation

## Why These Changes Were Made

- replace informal `CE()` shorthand with explicit notation
- make the main loss symbol consistent
- align the encoded-feature symbol with the surrounding prose and implementation note

## What Was Not Changed

- the high-level loss design
- the alignment-regularization idea
- the presence of the implementation variable `feat_i`

## Review Method

- compare `before.tex` and `after.tex`
- verify that the loss meaning is unchanged
- verify that notation is more consistent and easier to read
- verify that no extra derivation or claim was added

## Potential Risks

- in a real paper, the reviewer should check all global uses of `h_i` to confirm cross-section consistency
