# Tool Design Principles

## Purpose

This document defines how agent-facing capabilities/tools must be designed.

## Core Rules

1. Tools must expose explicit input schemas.
2. Tools must expose deterministic output structures.
3. Tools must return deterministic error codes/messages, not raw stack traces.
4. Tool descriptions must make side effects explicit.
5. Mutation tools must accept an idempotency key issued by the orchestration layer.

## Idempotency

Required for:
- all Class 2 tools
- all Class 3 tools

Minimum idempotency design:
- key input supported
- duplicate execution recognized
- replay-safe behavior documented
- audit linkage preserved

## Error Handling

Every tool must document:
- success path
- recoverable failure codes
- non-recoverable failure codes
- timeout behavior
- retry recommendations

The LLM must never infer hidden error semantics from free-text logs.

## Parameter Constraints

Use:
- enums
- bounded numeric ranges
- explicit required fields
- explicit nullable fields
- explicit side-effect flags where relevant

Avoid:
- ambiguous free-text parameters for critical operations
- overloaded parameters with hidden meaning

## Observability Requirements

Every tool call must be traceable with:
- tool name
- caller identity or execution context id
- risk class
- latency
- success/failure
- idempotency key if present
