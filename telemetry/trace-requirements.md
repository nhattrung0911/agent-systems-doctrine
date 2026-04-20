# Trace Requirements

## Purpose

This document defines minimum observability requirements.

## Required Spans

Every run must produce spans/events for:
- ingress
- routing decision
- skill selection identifier
- capability invocation
- capability result
- validation failure
- approval request/decision
- termination reason

## PII Redaction

Rules:
- PII redaction must occur before export to external observability backends
- secrets must never be emitted to traces
- redaction strategy must be documented and testable

## Event Attributes

Minimum attributes per relevant span/event:
- run id
- thread id if applicable
- topology type
- risk class if capability-related
- latency
- success/failure
- failure code if applicable
- idempotency key reference for Class 2/3 mutations

## Ledger Alignment

Execution ledger events must map 1:1 or N:1 with trace semantics in a documented way.
Trace views must not contradict ledger truth.
