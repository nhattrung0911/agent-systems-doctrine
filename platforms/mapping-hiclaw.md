# HiClaw Mapping

## Purpose

This file maps doctrine concepts to a HiClaw-style runtime model.
HiClaw is a code-first, Python-based agent runtime with a Manager-Workers architectural pattern.
Assumptions are minimized. Adjust only with evidence from the actual platform runtime.

## Topology Mapping

Preferred mappings:
- Strict DAG -> sequential pipeline with explicit step ordering
- Bounded Router -> Manager node with conditional dispatch to fixed Worker set
- Bounded Cyclic -> retry/loop pattern with explicit `MAX_STEPS` counter enforced at the Manager level

The Manager must not delegate routing logic to a Worker via open-ended LLM dispatch.
Unstructured self-routing across the Worker pool is forbidden.

## Deterministic Control Plane Mapping

HiClaw's Manager layer is the natural location for deterministic controls:
- input validation before Worker dispatch
- action-risk classification before capability invocation
- approval interrupt for Class 3 actions at the Manager level
- idempotency key assignment before any mutative capability call
- error normalization and failure classification at Manager boundary

Workers must not own Class 3 mutation gating.
Workers execute capability calls; the Manager owns the control decisions.

## Thread and Run Identity

Required:
- each run must be assigned a unique `run_id` at ingress
- thread state must be scoped to `thread_id` and must not leak across requests
- if HiClaw supports a checkpointer or state persistence layer, it must be engaged at Manager transition boundaries

## Execution Ledger Visibility

Required:
- each Manager decision (dispatch, skip, retry, interrupt) must produce an audit-linkable event
- each Worker tool invocation and result must be trace-logged with `run_id` and `thread_id`
- raw credentials and unsafe PII must not appear in trace payloads

If the platform does not provide a native ledger, implement append-only structured logging at the Manager boundary.

## Bounded Topology Enforcement

Required at Manager level:
- declare `MAX_STEPS` or equivalent before entering any cyclic pattern
- enforce explicit exit conditions: success, failure, max-steps-exceeded
- retry limits must be set per capability, not left unbounded

## Class 3 Interrupt and Approval Behavior

When a Worker requests a Class 3 capability:
- the Manager must intercept before the capability call is issued
- a deterministic checkpoint must be persisted before requesting human approval
- execution must pause until an explicit `resume` command carrying human authorization data is received
- the `resume` command must be validated deterministically before capability dispatch continues

The Manager must not proceed with Class 3 execution based on LLM-generated self-authorization.
