# Contributing

## Contribution Principles

This repo is a systems doctrine repository, not a dumping ground for generic AI advice.
Every contribution must improve one of the following:
- correctness
- safety
- auditability
- clarity
- operational usefulness

## Before Opening a PR

Read in this order:
1. `README.md`
2. `DOCTRINE.md`
3. `governance/contribution-rules.md`
4. `checklists/design-review.md`

## PR Requirements

A pull request should state:
- what changed
- why it changed
- whether an ADR is required
- whether eval evidence is required
- whether any platform mapping must be updated

## Evidence Rules

You need evidence for:
- new subagent proposals
- new topology patterns
- changes to safety/governance requirements
- capability routing changes triggered by real tool overload
- any proposal that weakens deterministic controls

## What Not To Add

Do not add:
- motivational AI prose
- vendor marketing language
- framework hero worship
- undocumented prompt hacks
- platform-specific UI tutorials
- code samples that masquerade as doctrine
