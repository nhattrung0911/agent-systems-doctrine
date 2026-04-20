# Permission Boundaries

## Purpose

This document defines credential handling, authorization boundaries, tenant isolation, and subagent scoping.

## Credential Management

Rules:
- raw credentials must never enter prompt context
- raw credentials must never enter the execution ledger
- credentials must be resolved in deterministic runtime controls or capability adapters
- tokens exposed to subagents must be least-privilege subsets whenever possible

Forbidden:
- embedding API keys in prompts
- storing secrets in skills
- storing secrets in repository artifacts

## Authorization Model

Minimum requirements:
- every capability call must have an authenticated principal or system identity
- every capability must enforce authorization before side effects
- authorization decisions must be traceable
- permission failures must be explicit, not silent

## Tenant Isolation

Rules:
- vector stores and context retrieval must enforce tenant boundaries before LLM assembly
- execution state must be partitioned by tenant/user scope
- cross-tenant retrieval is forbidden unless explicitly authorized by policy
- cached projections must not leak across tenants

## Subagent Scoping

Subagents must define:
- capability whitelist
- resource whitelist
- action-risk class exposure
- inherited identity boundary
- reduced permission scope where feasible

Subagents must not receive:
- global unrestricted tool access
- resources unrelated to their bounded task
- hidden escalation paths around parent controls

## Review Requirements

Changes to permission boundaries require:
- principal review
- security review if new external systems are involved
- re-evaluation of tenant isolation if retrieval/storage paths change
