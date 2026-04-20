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

V3 Shadow Execution ADRs MUST be justified by empirical evidence showing that static evals do not adequately capture production drift.

