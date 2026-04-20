# Action Risk Taxonomy

## Purpose

This taxonomy classifies capability calls by operational risk and determines required controls.

## Class 1 — Safe-Read
Definition:
- read-only
- non-destructive
- reversible by absence of side effect

Examples:
- fetch document
- retrieve account summary
- query schema
- search vector store

Required controls:
- standard authorization
- request/response trace logging
- schema validation for inputs and outputs

Not required by default:
- human approval
- mutative idempotency key

## Class 2 — Safe-Write
Definition:
- mutative but low-risk
- intended side effect exists
- reversible or operationally low impact

Examples:
- create internal draft
- append non-critical note
- update non-authoritative cache
- stage output in draft area

Required controls:
- authorization check
- idempotency key
- input schema validation
- telemetry and audit linkage
- error classification

## Class 3 — Risky-Write / Destructive / Financial / Compliance-Sensitive
Definition:
- destructive or high-impact mutation
- financial effect, compliance effect, or irreversible operational consequence
- side effects that must not be repeated accidentally

Examples:
- send customer-facing message without prior approval policy
- place order
- delete or overwrite authoritative records
- financial transaction
- privilege escalation action
- production deployment if not fully pre-authorized

Required controls:
- deterministic pre-flight validation
- authorization enforcement
- idempotency key
- human-in-the-loop approval unless an explicit exception policy exists
- structural graph interrupt
- persisted checkpoint before human authorization
- discrete `resume` command containing explicit human authorization data
- post-action audit event
- failure escalation path

## Classification Rules

1. Default unknown mutation class = Class 3 until proven otherwise.
2. Capability owners must publish a class for every mutative operation.
3. A capability with mixed operations must classify each operation separately.
4. Capability class must be reviewed when external system behavior changes.

## Human-in-the-Loop Rule

HITL is mandatory for Class 3 unless there is an approved exception with:
- explicit policy
- bounded execution context
- audit requirements
- rollback or recovery strategy
