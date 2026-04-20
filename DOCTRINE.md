# DOCTRINE

## Core Axioms

### P1. Single-Agent First
Default architecture = one strong router/agent with clear doctrine, clear capabilities, clear resource access, and clear deterministic controls.
Subagents are not allowed by default.

### P2. Deterministic > LLM for Rule-Based Control
If a control decision can be executed reliably by classical code, schema validation, rule evaluation, threshold logic, state machine logic, or policy middleware, it must not be delegated to LLM inference.

### P3. Source of Truth > Transient Chat Context
All durable system behavior must be grounded in versioned repository artifacts, policies, schemas, and governed resources.
Transient chat context is not authoritative.

### P4. Runtime Boundedness Is Mandatory
Every execution path must have bounded time, bounded steps, bounded retries, bounded cost, and bounded state growth.
Unbounded self-directed loops are forbidden.

### P5. Mutative Actions Require Explicit Risk Control
Any system-of-record mutation requires action-risk classification, deterministic interception, and idempotency guarantees.
High-risk mutation requires human approval.

### P6. Observability Is a First-Class Requirement
No production agent system is acceptable without tracing, execution ledger integrity, evaluation gates, and failure classification.

### P7. Doctrine Is Not Model Retraining
System improvement is performed through doctrine refinement, capability refinement, topology refinement, and evaluation refinement.
This repo does not describe weight retraining workflows.

## Topology Constraints

Only these topologies are allowed:
1. Strict DAG
2. Bounded Router
3. Bounded Cyclic

Unstructured LLM self-routing is forbidden.
Open-ended agent self-looping is forbidden.

## Skill Injection Rule

Top-level routing to a skill family must be deterministic.
Open-ended semantic dispatch across the entire skill corpus is forbidden by default.

Inside an already selected skill family, bounded retrieval is allowed for:
- sub-sections
- examples
- templates
- field-specific references

This means:
- **skill routing** is deterministic
- **skill expansion** may use bounded retrieval
- **global prompt-RAG skill dispatch** is not the default doctrine

## Subagent Admission Rule

A subagent may be introduced only if **both** of the following are true.

### Structural Gate
At least one condition must hold:
- distinct permission boundary required
- distinct action-risk class required
- distinct execution environment required
- distinct audit ownership required
- distinct cost ownership required
- distinct resource access boundary required

### Empirical Gate
At least one condition must hold on a fixed eval set after single-agent simplification attempts:
- tool-selection accuracy below target
- context assembly exceeds budget
- latency exceeds budget
- cost exceeds budget
- failure isolation is inadequate
- output quality materially improves with specialist separation

Invalid justification:
- “the task feels complex”
- “multi-agent is more advanced”
- “the framework supports it”

Every subagent proposal requires:
- ADR
- eval evidence
- capability whitelist
- resource whitelist
- explicit handoff schema

## Packaging / Distribution Rule

Packaging / Distribution is a governance and reuse concern, not a runtime architecture layer.
Reusable bundles must be versioned, reviewable, and traceable to doctrine.

## Terminology Lock

### Approved doctrine/governance terms
- Doctrine
- Skills
- Governance
- Capabilities
- Resources
- Subagents
- Telemetry
- Decisions
- Platforms
- Checklists

### Approved runtime terms
- Ingress / Egress
- Deterministic Control Plane
- Orchestration Engine
- Cognitive Core
- Capability Plane
- Context Plane
- State Plane
- Telemetry Plane

### Banned top-level doctrine terms
- Plugin
- Hook
- Prompt engineering
- Agent swarm
- Autonomous loop
