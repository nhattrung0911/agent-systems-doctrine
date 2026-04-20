# Capability Routing

## Purpose

This document defines when direct full-catalog capability exposure becomes unsafe or impractical and how to introduce bounded prefiltering without collapsing into prompt-RAG chaos.

## Semantic Prefilter Thresholds

Direct exposure of the full capability catalog in the prompt is banned when either of the following becomes true:
- the catalog exceeds the configured exposure budget
- the cumulative schema footprint exceeds the configured prompt budget

Exceeding these budgets, or observing schema ambiguity that degrades tool-selection accuracy, triggers an ADR for one of the following:
- deterministic prefilter
- lightweight semantic tool router

## Routing Rules

Top-level doctrine routing remains deterministic.
Core doctrine invariants must never be semantically routed.

Only capability exposure and bounded sub-skill expansion may use retrieval assistance.

Any Semantic Tool Router introduced under this doctrine must:
- inject only Top-K relevant schemas into the Cognitive Core
- remain observable and testable
- publish routing metrics and error rates
- preserve deterministic fallback behavior

## Anti-Chaos Constraints

The following are forbidden:
- open-ended retrieval over the entire capability corpus without budget control
- hidden capability injection with no telemetry
- capability selection logic that cannot be benchmarked
- replacing deterministic controls with semantic routing by default
