# Knowledge Injection Rules

## Purpose

This document governs how resources enter the context plane.

## Static Docs

Approved sources:
- versioned repository docs
- governed policy docs
- approved KB chunks
- schema references
- structured read models

Source of truth should be explicit whenever possible.

## Bounded RAG

Rules:
- unbounded retrieval injection is forbidden
- top-K must be bounded
- reranking or deterministic filtering must be applied when retrieval breadth is non-trivial
- retrieval scope must respect tenant boundaries
- stale or deprecated docs must be excluded or marked explicitly

## Context Limits

Every knowledge injection design must specify:
- source scope
- selection rule
- top-K bound
- reranking rule if applicable
- freshness/priority rule
- fallback if retrieval returns low-confidence or insufficient evidence

## Prohibited Patterns

- dumping large unfiltered corpora into context
- cross-tenant retrieval assembly
- hidden source mixing without provenance
- using mutable runtime state as if it were immutable grounding knowledge
