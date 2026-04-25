# Formula Style Guide

## Purpose

This guide defines how to revise equations and notation safely and consistently.

## Formula Writing Norms

- use notation that is readable in isolation and in context
- keep symbols stable across equations, text, tables, and pseudocode
- prefer explicit definitions over unexplained shorthand
- align operators, subscripts, superscripts, and expectation notation consistently

## Symbol Consistency

Before changing notation, check:

- whether the symbol already has an established meaning elsewhere
- whether text and equation references use the same name
- whether code or pseudocode reflects the same concept
- whether labels and numbering depend on the current equation structure

## Shorthand Rules

Avoid over-compressed expressions when they reduce clarity. For example:

- do not introduce `CE()` or similar shorthand unless it is clearly defined and genuinely improves readability
- do not replace a paper's consistent notation with fashionable shorthand
- do not hide multi-term meaning behind unexplained abbreviations

## Equation-to-Implementation Alignment

Formula edits should respect the implementation story:

- if code or pseudocode exists, keep equation symbols consistent with it
- if a formula is idealized while code is approximate, do not silently merge the two stories
- if a mismatch exists, flag it instead of "fixing" it by guesswork

## Safe Revision Boundaries

- do not alter mathematical meaning without explicit instruction
- do not change equation numbering behavior casually
- do not rewrite derivations unless the task explicitly requires it
- do not rename symbols across the paper without checking every usage
