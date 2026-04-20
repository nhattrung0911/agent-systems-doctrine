# AI Agent System Architecture Doctrine

Current baseline: **V1 foundation + V2 minimal delta + adoption and cost doctrine patch**.

## System Purpose

This repository is the source of truth for designing, reviewing, and governing AI agent systems.
It is not a runtime implementation.
It is a doctrine repo for engineers, reviewers, and AI coding agents.

The repo exists to prevent three failure modes:
1. prompt-only architecture
2. uncontrolled multi-agent sprawl
3. ungoverned tool execution with weak observability and safety boundaries

## View Model

This repo unifies two physical concerns and one documented runtime concern:

- **View A/C (physically unified in this repo):** conceptual teaching model + governance/review model
- **View B (documented under `architecture/`):** runtime execution reference model

Repo structure is **not** identical to runtime engine topology.
Repo structure encodes doctrine, governance, review discipline, and reusable design patterns.
Runtime architecture is specified explicitly inside `architecture/`.

## Doctrine Taxonomy (Governance View)

Top-level governance taxonomy:
- Doctrine
- Skills
- Governance
- Capabilities
- Resources
- Subagents
- Telemetry
- Decisions
- Platforms
- Checklists

Top-level banned terms in governance discussions:
- Plugin
- Hook
- Prompt engineering
- Agent swarm

Allowed replacements:
- Packaging / Distribution
- Deterministic Controls
- Runtime interceptors / middleware controls
- Orchestration topology

## Runtime Taxonomy (Execution View)

Approved runtime taxonomy:
- Ingress / Egress
- Deterministic Control Plane
- Orchestration Engine
- Cognitive Core
- Capability Plane
- Context Plane
- State Plane
- Telemetry Plane

## Repository Navigation

Read in this order:
1. `DOCTRINE.md`
2. `architecture/runtime-reference.md`
3. `architecture/graph-topology-patterns.md`
4. `architecture/state-lifecycle.md`
5. `architecture/streaming-events.md`
6. `governance/action-risk-taxonomy.md`
7. `governance/permission-boundaries.md`
8. `checklists/prod-readiness.md`

Then use:
- `skills/template-skill.md` for new skill design
- `subagents/template-subagent.md` for new subagent proposals
- `capabilities/capability-routing.md` for large capability catalogs
- `decisions/template-adr.md` for architecture changes
- `platforms/*` for platform-specific mapping

## Repo Use Cases

This repo is intended for:
- architecture design reviews
- AI agent system standardization
- platform mapping for Dify, LangGraph, HiClaw, OpenClaw, and code-first SDKs
- coder onboarding
- AI-assisted implementation planning
- ADR-backed evolution of doctrine

## Quick Start

1. Read `DOCTRINE.md` — understand the seven core axioms and topology constraints.
2. Read `architecture/runtime-reference.md` — understand the runtime execution model.
3. Select the platform mapping in `platforms/` that matches your target runtime.
4. Run `checklists/design-review.md` before any implementation begins.
5. File an ADR using `decisions/template-adr.md` for any topology or subagent proposal.

This repo contains no runtime code. Quick start means doctrine orientation, not deployment.

## Implementation Path

1. Declare topology type: Strict DAG, Bounded Router, or Bounded Cyclic.
2. Design the Deterministic Control Plane before the Cognitive Core.
3. Define capability risk classes using `governance/action-risk-taxonomy.md`.
4. Assign resource and permission boundaries using `governance/permission-boundaries.md`.
5. Design skills using `skills/template-skill.md`.
6. If a subagent is required, justify it with `subagents/template-subagent.md` and an ADR.
7. Validate against `checklists/prod-readiness.md` before release.

## When to Use

Use this repo when:
- designing a new AI agent system from scratch
- reviewing an existing agent system for safety, governance, or observability gaps
- standardizing agent architecture across teams or platforms
- mapping agent concepts to Dify, LangGraph, HiClaw, OpenClaw, or a code-first SDK
- evaluating whether a subagent topology is justified
- preparing a production readiness review

## When Not to Use

Do not use this repo as:
- a runtime library or SDK
- a prompt template library
- a tutorial for LLM basics
- a vendor evaluation guide
- a replacement for platform-specific implementation documentation

## Public Repo Conventions

If this repo is public:
- use `CONTRIBUTING.md` before opening a PR
- report vulnerabilities via `SECURITY.md`
- respect `CODE_OF_CONDUCT.md`
- follow `.github/CODEOWNERS` and `.github/PULL_REQUEST_TEMPLATE.md`

## Non-Goals

This repo does not contain:
- product UI tutorials
- vendor marketing notes
- ad hoc prompt snippets without architectural context
- runtime secrets
- raw credentials
- framework-specific code implementations beyond doctrine mapping
