# Contribution Rules

## Standard PRs

Allowed without ADR when changes are limited to:
- documentation clarity improvements
- skill payload refinement
- non-architectural examples
- typo fixes
- metrics threshold clarifications without policy shift

Requirements:
- maintain schema consistency
- preserve doctrine invariants
- do not introduce new top-level concepts silently

## ADR Triggers

An ADR is required for:
- doctrine changes
- new runtime topology class
- new capability class semantics
- new MCP adoption pattern
- execution ledger schema changes
- subagent introduction
- platform mapping changes caused by vendor runtime model changes
- changes to permission or action-risk policy

## Principal Review Gates

Principal review is required for edits to:
- `DOCTRINE.md`
- `architecture/*`
- `governance/*`
- `decisions/*`

## Eval Evidence Requirements

Eval evidence is required for:
- new subagent proposals
- model substitution affecting behavior
- topology change from DAG/router to cyclic
- capability behavior changes affecting Class 2 or Class 3 mutation paths

## Banned Contributions

The following are banned:
- raw secrets
- prompt-only hacks presented as architecture
- unbounded loop proposals
- framework worship without system reasoning
- shipping changes that bypass schema validation
- removing HITL from Class 3 paths without explicit ADR and policy approval
