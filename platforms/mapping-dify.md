# Dify Mapping

## Purpose

This file maps doctrine concepts to a visual low-code orchestration platform model.
Assumptions are minimized. Adjust only with evidence from the actual platform runtime.

## Topology Mapping

Preferred mappings:
- Strict DAG -> sequential workflow nodes
- Bounded Router -> classifier/router node + fixed branches
- Bounded Cyclic -> loop-capable pattern only if the platform supports explicit bounded iteration and state counters

Unstructured self-looping must not be emulated through ad hoc node recursion.

## Deterministic Control Plane Mapping

Implement deterministic controls through non-LLM nodes or platform-native control primitives where available:
- validation nodes
- approval/interruption nodes
- transformation nodes
- policy/function nodes

LLM nodes must not directly own Class 3 mutation without deterministic gating.

## State Lifecycle Mapping

Required questions for actual platform implementation:
- where is thread/run state stored?
- can append-only event history be reconstructed?
- how are retries represented?
- can state counters and loop bounds be enforced deterministically?

If the platform cannot represent bounded cyclic controls safely, prefer DAG/router-only design.

## Middleware Implementation

Map these controls explicitly:
- input validation
- auth boundary
- PII redaction if external telemetry is enabled
- idempotency handling for mutative downstream calls
- human approval interrupt for Class 3 actions
