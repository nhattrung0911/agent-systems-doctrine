# Streaming Events

## Purpose

This document defines the minimum event streaming contract required to reduce TTFB and make multi-step execution observable to downstream UI/UX consumers.

## Standard Event Taxonomy

The Orchestration Engine MUST emit the following minimum event set:
- `run_started`
- `route_selected`
- `tool_invoked`
- `tool_completed`
- `human_input_required`
- `state_compacted`
- `run_failed`
- `run_completed`

Optional extensions may be added at platform level, but the minimum taxonomy above is required.

## Event Payload Rules

Every event payload should include, where applicable:
- `run_id`
- `thread_id`
- `event_type`
- `timestamp`
- `route_id` or `capability_id`
- `status`
- `trace_reference`

Event payloads must avoid:
- raw credentials
- unsafe PII leakage
- unresolved stack traces intended only for internal logs

## Streaming Constraints

Streaming events MUST be emitted asynchronously.

UI/UX subscribers MUST NOT block or interfere with the main execution graph.

Raw token streaming is allowed only for final user-facing text after deterministic boundaries are satisfied.
Routing decisions, schema validation, and unsafe intermediate payloads must not bypass deterministic controls.
