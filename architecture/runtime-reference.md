# Runtime Reference

## Runtime Objective

The runtime must enforce bounded, observable, policy-controlled execution.
LLM reasoning is a component of the runtime, not the runtime itself.

## Runtime Planes

### 1. Ingress / Egress
Responsible for:
- receiving user requests, scheduled triggers, or system events
- formatting final user-visible outputs
- initiating execution context identifiers

### 2. Deterministic Control Plane
Responsible for deterministic interception of runtime I/O.
Typical responsibilities:
- authentication and authorization enforcement
- rate limiting
- PII scrubbing
- schema validation
- action-risk checks
- idempotency enforcement
- budget checks
- human-approval interrupts

All capability execution must pass through this plane.

### 3. Orchestration Engine
Responsible for controlling execution flow.
Typical responsibilities:
- selecting approved topology
- managing turn/step counters
- assembling runtime context
- deciding whether execution continues, routes, or terminates
- handling retries, resumptions, and fallback paths
- generating idempotency keys

The orchestration engine owns the loop.
The LLM does not own the loop.

### 4. Cognitive Core
Responsible for model inference and reasoning.
Typical inputs:
- doctrine fragments
- skill fragments
- bounded resource context
- state projections
- tool/capability schemas

Typical outputs:
- structured responses
- capability requests
- routing decisions within topology constraints
- intermediate reasoning artifacts where explicitly captured

### 5. Capability Plane
Responsible for executable action interfaces.
Typical capabilities:
- function calls
- HTTP APIs
- database interfaces
- shell/code execution sandboxes
- MCP servers when justified

Capabilities must be schema-defined and risk-classified.

### 6. Context Plane
Responsible for grounded, read-oriented knowledge inputs.
Typical sources:
- files
- docs
- schemas
- RAG indexes
- API read models
- reference artifacts

This plane is treated as immutable for the duration of a run unless explicitly refreshed.

### 7. State Plane
Responsible for mutable execution-time data.
Typical elements:
- thread state
- routing variables
- approval state
- retry counters
- checkpoint state
- intermediate structured outputs

See `state-lifecycle.md` for the mandatory state model.

### 8. Telemetry Plane
Responsible for observability and evidence.
Typical outputs:
- traces
- execution ledger events
- cost metrics
- latency metrics
- schema compliance results
- eval results
- failure classification

## Runtime Boundaries

Mandatory runtime boundaries:
- max steps
- retry budget
- token budget
- cost budget
- timeout budget
- topology constraints
- action-risk constraints

## Runtime Design Rules

1. The LLM may reason inside approved topology constraints.
2. The orchestration engine must be able to terminate execution without LLM consent.
3. Deterministic controls must execute before and after any risky capability call.
4. Audit truth must be reconstructable from the execution ledger.
5. All Class 2 and Class 3 mutations must be idempotent at capability boundaries.
