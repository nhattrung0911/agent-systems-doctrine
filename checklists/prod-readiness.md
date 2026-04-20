# Production Readiness Checklist

## Architecture Check
- [ ] Approved topology used
- [ ] No unstructured self-looping present
- [ ] Bounded cyclic loops include strict `MAX_STEPS`
- [ ] Runtime termination conditions documented

## State and Safety Check
- [ ] Execution ledger is append-only
- [ ] Materialized runtime state is distinguishable from ledger truth
- [ ] All Class 2 and Class 3 mutations use idempotency keys
- [ ] Class 3 capabilities have deterministic pre-flight checks
- [ ] Class 3 capabilities have HITL or an approved exception policy

## Security Check
- [ ] Capability permissions reviewed
- [ ] Tenant isolation validated
- [ ] No raw credentials in prompt context or traces
- [ ] PII redaction path validated

## Telemetry Check
- [ ] Required trace events configured
- [ ] Eval baselines passed
- [ ] Cost and latency budgets configured
- [ ] Failure classification implemented

## Operational Check
- [ ] Retry limits configured
- [ ] Timeout limits configured
- [ ] Fallback behavior documented
- [ ] Resume/recovery behavior tested if long-running workflow exists
