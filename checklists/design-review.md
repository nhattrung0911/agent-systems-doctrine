# Design Review Checklist

## Architecture Check
- [ ] Topology type explicitly declared
- [ ] Topology is one of: Strict DAG, Bounded Router, Bounded Cyclic
- [ ] Cyclic design, if any, includes `MAX_STEPS`, retry bounds, timeout bounds, and exit conditions
- [ ] Single-agent baseline evaluated before subagent proposal
- [ ] Runtime/state model documented

## Security Check
- [ ] Capability risk classes assigned
- [ ] Permission boundaries documented
- [ ] No raw credentials in prompts or doctrine artifacts
- [ ] Tenant isolation implications evaluated

## Telemetry Check
- [ ] Required spans/events identified
- [ ] Eval metrics selected
- [ ] Failure classification path defined
- [ ] Execution ledger impact understood

## Governance Check
- [ ] ADR required? If yes, linked
- [ ] Principal review required? If yes, assigned
- [ ] Eval evidence required? If yes, linked
