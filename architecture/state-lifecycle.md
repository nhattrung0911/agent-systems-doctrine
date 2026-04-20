# State Lifecycle

## Purpose

This document defines the mandatory distinction between execution history, mutable runtime projections, and external system-of-record state.

## State Model

### 1. Execution Ledger
The execution ledger is the append-only event history for a run or thread.
It is the audit truth.

The ledger must record at minimum:
- input events
- routing decisions
- doctrine/skill selection identifiers
- capability requests
- capability responses
- approval requests and approvals
- validation failures
- retry attempts
- termination reason

Properties:
- append-only
- immutable once committed
- reconstructable into trace spans
- audit-relevant

Forbidden:
- destructive overwrite of ledger history
- silent deletion of audit-relevant events
- storing raw credentials in the ledger

### 2. Materialized Runtime State
Materialized runtime state is a mutable projection derived from the execution ledger and approved external reads.
It exists for practical execution efficiency.

Examples:
- current thread summary
- active routing variables
- last successful tool result
- remaining retry count
- approval status projection
- cached structured state

Properties:
- mutable
- replaceable
- derivable from source events plus approved external reads
- not the audit source of truth

### 3. Durable External State
Durable external state refers to state held in systems of record outside the runtime.
Examples:
- databases
- ERPs
- CRMs
- ticketing systems
- source repositories

Mutation rules:
- only through approved capabilities
- must respect action-risk taxonomy
- Class 2 and Class 3 mutations require idempotency handling
- external mutation must be trace-linked to execution ledger events

## Knowledge vs State Boundary

### Knowledge / Resources
Knowledge is read-only grounding input for a run.
Examples:
- docs
- files
- schemas
- KB chunks
- retrieved references

### State
State is mutable execution-time data.
Examples:
- counters
- thread variables
- checkpoint status
- intermediate outputs
- approval state

Rule:
Storage technology does not determine classification.
Runtime role determines classification.

## Thread Identity & Checkpoints

Every execution MUST be bound to a unique `thread_id`.

Durable state MUST be checkpointed via a checkpointer at safe orchestration boundaries.
Examples of safe orchestration boundaries include:
- node transitions
- interrupt points
- resumable task boundaries

Checkpointing must support:
- pause/resume without ledger corruption
- recovery after partial failure
- state history inspection for audit/debugging

## Context Compaction

The Execution Ledger remains strictly append-only in durable external storage.
Destructive overwrite of audit-relevant execution history is forbidden.

The Context Plane MUST project a compacted view via an isolated worker before the payload exceeds the configured operational context budget.

Compaction rules:
- compaction affects Context Plane payload, not ledger truth
- compacted summaries must be trace-linked to the source ledger span/range
- compacted state may replace raw history in active LLM context
- compaction policy is operationally configurable, not a doctrine constant

## Lifecycle Requirements

1. Every run must have a unique run identifier.
2. Every mutative action must be attributable to a ledger event.
3. Every restart/resume path must restore runtime projections without corrupting ledger history.
4. Ledger integrity must survive partial failure.
5. Runtime projections may be rebuilt from ledger + approved external reads.
6. Checkpoint recovery must preserve `thread_id` continuity.

## In-Flight Version Compatibility

- **Immutable Initialization:** A `thread_id` MUST bind to the exact immutable artifact IDs of the Doctrine and Skills active at initialization. Acceptable examples include content hash, commit SHA, or immutable release artifact identifier.
- **Ledger Recording:** These Doctrine/Skill artifact IDs MUST be permanently recorded in the Execution Ledger at the `run_started` event.
- **Resumption Isolation:** Checkpoint resumptions MUST load the exact frozen artifacts bound to the `thread_id` in the ledger, ignoring upstream repository updates or `main` branch changes.
- **Terminal Obsolescence:** If an upstream external capability changes in a way that renders a frozen Skill payload fundamentally broken, mid-flight migration is banned. The thread MUST terminate explicitly as `run_failed`, and any recovery MUST start as a new thread.
