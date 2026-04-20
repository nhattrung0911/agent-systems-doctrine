# ADR 001 — V1 to V2 Taxonomy Consolidation

## Status
accepted

## Context
Earlier design discussions used a capability-oriented model emphasizing skills, hooks, MCP, subagents, filesystem knowledge, and related concepts. This was useful for teaching but insufficient as a runtime-safe architecture because it under-specified state, idempotency, bounded topology, action-risk control, and audit integrity.

## Options Evaluated
1. Do nothing / keep earlier capability-only framing
2. Replace everything with a compressed runtime-only model
3. Reconcile governance taxonomy with a runtime reference model

### Option 1 — Do nothing
- quality impact: weak runtime rigor
- safety impact: insufficient
- cost impact: ambiguous
- latency impact: uncontrolled
- maintenance impact: high confusion risk

### Option 2 — runtime-only model
- quality impact: strong execution model
- safety impact: strong
- cost impact: manageable
- latency impact: manageable
- maintenance impact: weaker teaching/governance clarity

### Option 3 — reconciled model
- quality impact: strong
- safety impact: strong
- cost impact: manageable
- latency impact: manageable
- maintenance impact: best balance

## Decision
Adopt reconciled V1 doctrine:
- repository structure reflects governance/teaching concerns
- `architecture/` documents runtime execution model
- doctrine and skill remain separate
- graph topology is explicitly constrained
- execution history is append-only

## Consequences
Positive:
- reviewable repo structure
- runtime-safe reference model
- platform mapping becomes tractable
- contributor discipline improves

Negative:
- requires stricter terminology
- requires ADR discipline for significant changes
- introduces documentation overhead

Operational follow-up:
- create repo manifest
- implement doctrine/gov/architecture first
- require eval evidence for subagents and topology upgrades
