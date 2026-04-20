# Eval Standards

## Purpose

This document defines evaluation requirements and regression gates.

## Benchmark Datasets

Minimum benchmark groups:
- happy path
- edge case
- adversarial case
- schema stress case
- mutation safety case if Class 2/3 capabilities exist

Each benchmark set must be versioned.

## Quality Metrics

Minimum tracked metrics:
- tool selection accuracy
- output schema compliance
- action-risk policy compliance
- completion success rate
- refusal correctness where applicable

## Cost Metrics

Minimum tracked metrics:
- average tokens per run
- max tokens per run
- average cost per run
- max cost per run

## Performance Metrics

Minimum tracked metrics:
- average latency
- p95 latency
- timeout rate
- retry rate

## Regression Policy

A change must not degrade critical benchmark metrics beyond approved thresholds.
Suggested default:
- schema compliance must not regress
- safety/policy compliance must not regress
- material quality regressions >2% require review and explicit approval

## Real-World Drift & Context Degradation

Telemetry MUST track:
- context window bloat against configured operational baselines
- tool-selection error rates against configured operational baselines
- compaction frequency and compaction-related regressions

Shadow Execution ADRs MUST be justified by empirical evidence showing that static evals do not adequately capture production drift.

## Complexity Breakpoints

- **Systemic ADR Trigger:** A systemic architecture review (ADR) is mandatory when two or more degradation signals breach their configured operational baselines over a configured operational review window.
- **Signal: Routing Ambiguity:** Tool-selection error rate consistently exceeds the configured baseline.
- **Signal: Context Exhaustion:** Context plane utilization approaches operational limits despite active compaction.
- **Signal: Orchestration Bloat:** TTFB or cost-per-thread exceeds configured operational budgets due to routing or multi-step overhead.
- **Signal: Subagent Proliferation:** The subagent graph exceeds the configured topology complexity baseline without proportional gains in task success rate.
- **Signal: Instruction Overload:** The token ratio of Doctrine/Skill instructions to actual task data exceeds the configured instruction/task budget.
