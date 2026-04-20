# MCP Standards

## Purpose

This document defines when and how Model Context Protocol integrations may be used.

## MCP Adoption Rule

MCP is justified when:
- the same integration must serve multiple agent ecosystems
- a standardized resource/tool exposure model materially reduces adapter duplication
- connector portability matters more than direct-call simplicity

Direct integration is preferred when:
- the integration is tightly coupled to one runtime
- low latency or simple control matters more than portability
- the system is small and standardization overhead is unjustified

## MCP Exposure Rules

Distinguish clearly between:
- resources
- tools
- prompts if used by the host ecosystem

Do not expose mutative operations casually as generic tools.
Every MCP-exposed mutation must still conform to the action-risk taxonomy.

## Auth Mapping

Rules:
- MCP servers must not bypass the deterministic control plane
- host-side authz must remain enforceable
- tenant scoping must survive MCP boundaries
- raw credentials must not appear in LLM-visible context

## Review Requirements

Any new MCP adoption requires:
- justification over direct integration
- risk classification of exposed operations
- permission model description
- audit/tracing path description
