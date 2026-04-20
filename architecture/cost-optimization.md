# Cost Optimization

## Purpose

This document defines cost governance requirements for AI agent systems.
Cost is a first-class architectural constraint, not a post-deployment tuning concern.
All cost controls must be deterministic and configured, not emergent.

## Model Tiering

The system must define at least two model tiers:
- **Routing / Classification / Extraction tier**: small, fast, low-cost model.
  Use for: routing decisions, intent classification, schema extraction, format validation.
- **Reasoning tier**: larger model with stronger reasoning capability.
  Use only when eval evidence shows the lower tier is insufficient for the required task.

Rules:
- default all tasks to the lower tier
- promotion to reasoning tier requires a documented eval threshold
- tier assignment is capability-level configuration, not prompt-level guesswork
- no task may use a higher tier than its eval-justified minimum

## Context Budget

Every run must respect a configured context budget.

Required configuration:
- `max_context_tokens`: hard ceiling for the active context window per run
- `compaction_threshold`: percentage of budget at which context compaction is triggered

Violations:
- exceeding context budget without compaction is an architectural violation
- allowing unbounded context growth across turns is forbidden
- context budget is operationally configured, not a doctrine constant

See `architecture/state-lifecycle.md` for context compaction rules.

## Output Budget

Outputs must be schema-first and minimal.

Rules:
- define expected output schema before designing the prompt
- instruct the model to return only schema-compliant output
- prose explanation in output is only permitted when the use case explicitly requires it
- output length must be bounded by the schema definition, not left open-ended
- streaming raw token output to the user is only permitted after deterministic boundaries are satisfied

## Caching-Friendly Prompt Structure

Prompt order must maximize prefix caching.

Required prompt ordering:
1. doctrine context / system-level instructions
2. tool schemas
3. stable examples
4. retrieved knowledge / dynamic context
5. user input

Rules:
- volatile values must not be injected above stable blocks
- user-specific or session-specific data belongs at the end of the prompt
- changing prompt structure mid-run invalidates cached prefixes and increases cost

## Deterministic Substitution

If a task can be solved by deterministic code, it must not be delegated to an LLM.

Mandatory substitution cases:
- regex-solvable pattern matching: use regex, not an LLM call
- schema validation: use a schema validator, not an LLM call
- SQL or query construction from a known template: use parameterized queries, not an LLM call
- lookup table resolution: use deterministic lookup, not an LLM call
- arithmetic or threshold evaluation: use code, not an LLM call

Using an LLM call to perform a task that classical code can solve deterministically is an architectural violation per Doctrine P2.

## Request Consolidation and Parallelism

Independent LLM calls or tool calls should be batched or parallelized when safe.

Rules:
- if two or more tool calls have no data dependency between them, they must run in parallel
- sequential execution of independent calls is a cost and latency violation
- consolidate multiple extraction or classification tasks into a single structured prompt where the output schema permits
- do not issue separate LLM calls per field when a single structured-output call can extract all fields simultaneously

Parallelism constraint:
- parallel execution is allowed only when the calls are demonstrably independent
- order-dependent operations must remain sequential with explicit sequencing logic

## Capability Exposure Budget

The number of capabilities (tools) exposed to the model in a single call must stay within a configured budget.

Rules:
- define a `max_tools_per_call` configuration per agent or skill
- if the capability catalog exceeds the budget, a deterministic prefilter or bounded router must reduce the exposed set before the model call
- exposing the full capability catalog to every LLM call is a cost and context violation
- capability routing (`capabilities/capability-routing.md`) must be used when the catalog is large

Exposing unused capabilities wastes context budget and increases the probability of incorrect tool selection.
