# Method Section Style Guide

## Purpose

This guide explains how to strengthen a method section without changing the contribution itself.

## Recommended Organization

A strong method section usually follows a stable pattern:

1. state the problem or objective of the method subsection
2. define the main representation, module, or notation
3. explain the procedure in the order it is used
4. clarify why the design choice matters
5. connect formulas and implementation details back to the method narrative

## Writing Expectations

- define components before discussing their effects
- introduce notation close to where it first appears
- keep module names and symbol names aligned
- explain design choices with concrete reasoning, not marketing language
- use transitions that signal inputs, transformations, and outputs clearly

## Strong Method Style

Strong method writing tends to:

- separate description from justification cleanly
- avoid unexplained jumps between equations and prose
- keep assumptions explicit
- make the data flow or optimization flow easy to trace

## Weak Patterns to Remove

- vague claims such as "obviously effective" or "significantly better" without evidence
- abrupt references to symbols that were never introduced
- sentences that mix implementation detail, theoretical claim, and motivation at once
- unnecessary repetition of the same module description

## Revision Boundaries

- do not invent missing method details
- do not strengthen novelty claims without author instruction
- do not change the meaning of variables or modules casually
- do not restructure the entire section when local clarification is enough
