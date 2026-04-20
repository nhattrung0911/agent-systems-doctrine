# OpenAI-Style SDK Mapping

## Purpose

This file maps doctrine concepts to a code-first SDK model where the developer calls a language model API directly.
This applies to any SDK that provides a direct model completion or tool-use API (streaming or non-streaming).
Assumptions are minimized. Adjust only with evidence from the actual SDK runtime.

## Critical Constraint

The language model API is a stateless completion endpoint.
It provides no deterministic control plane, no execution ledger, no topology enforcement, and no approval interrupt.
The developer must implement all doctrine controls outside the model call in application code.

## Topology Mapping

The SDK provides no built-in topology enforcement.
The developer must implement topology in application code:
- Strict DAG -> explicit ordered function call sequence with no branching to LLM dispatch
- Bounded Router -> explicit conditional dispatch table in application code; LLM may classify but must not route
- Bounded Cyclic -> explicit loop with `MAX_STEPS` counter, retry bounds, and exit conditions enforced in application code

Delegating topology control decisions to the LLM response is forbidden.

## Deterministic Control Plane Mapping

The control plane must be implemented entirely in application code, outside the model call:
- input validation before the model call
- action-risk classification before any tool is dispatched
- permission checks at the tool dispatch boundary
- idempotency key assignment before any Class 2 or Class 3 tool call
- human approval interrupt before Class 3 tool execution

The model call itself must not own control plane decisions.
Tool call responses from the model are inputs to the control plane, not approvals.

## Thread and Run Identity

Required in application code:
- assign a unique `run_id` at ingress
- scope all state to a `thread_id`
- pass `run_id` and `thread_id` with every trace or log event
- persist thread state to a durable store between turns; do not rely on in-process memory for multi-turn identity

## Execution Ledger Visibility

The SDK provides no built-in ledger.
The developer must implement append-only structured logging in application code:
- log each model call with `run_id`, `thread_id`, input token count, and model tier used
- log each tool invocation request and result
- log each approval request and resume event as discrete audit entries
- raw credentials and unsafe PII must not appear in logged payloads

## Bounded Topology Enforcement

All loop and retry bounds must be enforced in application code:
- declare `MAX_STEPS` before entering any loop
- enforce exit conditions: success, failure, max-steps-exceeded
- retry limits are set per tool or capability, not left to the model to decide

## Class 3 Interrupt and Approval Behavior

When the model requests a Class 3 tool call:
- application code must intercept the tool call before execution
- state must be checkpointed at the interrupt boundary
- execution must halt and wait for an explicit human `resume` signal
- the `resume` signal must carry human authorization data and must be validated in application code before the tool executes

The model may request a Class 3 tool call, but it cannot authorize it.
Authorization is always a deterministic, human-mediated decision in application code.

## Capability Exposure Budget

The SDK typically accepts a tools array per request.
Rules:
- expose only the tools required for the current routing context
- if the capability catalog is large, apply a deterministic prefilter in application code before constructing the tools array
- do not pass the full capability catalog on every model call
