# LangGraph Mapping

## Purpose

This file maps doctrine concepts to a graph-runtime model.

## Topology Mapping

LangGraph-like runtimes map naturally to doctrine-approved topologies:
- Strict DAG -> acyclic graph
- Bounded Router -> conditional edges with finite targets
- Bounded Cyclic -> cyclic edges with explicit step counters and termination guards

The doctrine still applies:
- no unrestricted self-routing
- explicit exit conditions required
- bounded execution mandatory

## Deterministic Control Plane Mapping

Prefer deterministic wrappers or nodes for:
- validation
- policy checks
- permission checks
- idempotency handling
- approval interrupts
- error normalization

Do not bury these behaviors inside free-form prompts when they can be expressed as graph logic.

## State Lifecycle Mapping

Recommended mapping:
- execution ledger -> message/tool/result event history
- materialized runtime state -> graph state projection
- durable external state -> external stores behind tools/capabilities

Any mutative external action must remain capability-mediated and trace-linked.

## Middleware Implementation

Where the runtime does not provide a formal middleware abstraction, implement deterministic control nodes or wrappers at graph boundaries.
