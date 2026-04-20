# OpenClaw Mapping

## Purpose

This file maps doctrine concepts to an OpenClaw-style runtime model.
OpenClaw is a code-first, open-source agent runtime.
Assumptions are minimized. Adjust only with evidence from the actual platform runtime.

## Topology Mapping

Preferred mappings:
- Strict DAG -> sequential node execution with explicit ordering
- Bounded Router -> router node with a fixed dispatch table and no open-ended fallback
- Bounded Cyclic -> loop pattern with explicit iteration counter and termination conditions

Rules:
- unstructured agent self-routing is forbidden
- open-ended fallback routing to an LLM is forbidden at the topology level
- all exit conditions must be declared before a cyclic pattern is entered

## Deterministic Control Plane Mapping

Deterministic controls must be implemented as discrete, non-LLM nodes or middleware:
- input validation node at ingress
- action-risk classification before any mutative capability call
- permission check node at the capability boundary
- idempotency key injection for Class 2 and Class 3 calls
- human approval interrupt node for Class 3 actions

LLM inference nodes must not own control plane decisions.

## Thread and Run Identity

Required:
- assign a unique `run_id` at the ingress boundary
- bind all state to a scoped `thread_id`
- thread state must not persist beyond the declared run boundary without explicit checkpointing

If OpenClaw provides a state persistence layer, it must be engaged at safe graph boundaries (node transitions, interrupt points).

## Execution Ledger Visibility

Required:
- routing decisions must produce structured log events
- capability invocations and results must be trace-linked to `run_id` and `thread_id`
- approval requests and resume events must be logged as discrete audit entries
- raw credentials and unsafe PII must not appear in trace payloads

If a native ledger is unavailable, implement append-only structured logging at graph node boundaries.

## Bounded Topology Enforcement

Required:
- declare `MAX_STEPS` or equivalent before entering any loop or cyclic subgraph
- enforce explicit exit conditions at each cyclic boundary
- retry limits must be capability-level configuration, not left to the LLM to decide

## Class 3 Interrupt and Approval Behavior

When a Class 3 capability is required:
- a deterministic interrupt node must pause execution before the capability call
- state must be checkpointed at the interrupt boundary
- execution resumes only upon receipt of an explicit `resume` command with human authorization data
- the authorization data must be validated deterministically before the capability call proceeds

The LLM must not self-authorize Class 3 actions.
