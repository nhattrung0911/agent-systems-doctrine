# Graph Topology Patterns

## Purpose

This document constrains orchestration topology.
It exists to prevent spaghetti graphs, uncontrolled cyclic loops, and LLM-owned routing drift.

## Approved Topologies

### 1. Strict DAG
Use when the step sequence is known in advance.
Typical pattern:
- ingest
- validate
- infer/extract
- transform
- persist
- emit

Properties:
- acyclic
- deterministic route structure
- easiest to audit
- default choice

Use Strict DAG when:
- the business process is known
- compliance matters
- low variance is acceptable
- predictable latency is required

### 2. Bounded Router
Use when one of several known subgraphs must be chosen.
Typical pattern:
- classify intent or state
- deterministically route to one approved subgraph
- complete inside that subgraph

Properties:
- routing is bounded
- route choices are finite
- preferred over open-ended agent branching

Use Bounded Router when:
- there are multiple valid paths
- paths are known ahead of time
- selection criteria can be expressed as classification or deterministic mapping

### 3. Bounded Cyclic
Use only when iterative reasoning/refinement is necessary.
Typical pattern:
- propose next step
- act or inspect
- observe result
- decide whether exit condition met
- repeat within hard bounds

Mandatory controls:
- `MAX_STEPS`
- retry budget
- token/cost budget
- deterministic exit conditions
- deterministic failure cutoff
- no unrestricted self-routing

Use Bounded Cyclic when:
- search/discovery is required
- iterative refinement is required
- the next action depends on new observations
- strict DAG would be materially weaker

## Forbidden Topologies

The following are forbidden:
- unstructured self-looping
- unconstrained tool-call recursion
- LLM-defined topology expansion at runtime
- cycles without hard step cutoffs
- cycles without explicit exit criteria
- topology chosen solely because the framework supports it

## Topology Selection Rules

1. Start with Strict DAG.
2. Upgrade to Bounded Router only if more than one static subgraph is justified.
3. Upgrade to Bounded Cyclic only if iterative reasoning is empirically required.
4. Any topology upgrade requires documented justification.
5. Any cyclic design must specify exact bound parameters.

## Required Design Fields for Any Graph Proposal

Every graph proposal must state:
- topology type
- step bound
- retry bound
- timeout bound
- cost bound
- exit conditions
- failure conditions
- human-interrupt conditions
- capability classes involved
