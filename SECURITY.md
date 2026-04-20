# Security Policy

## Supported Scope

This repository is a doctrine and governance repository.
It does not intentionally contain runtime secrets, production credentials, or customer data.
Security issues still matter because the repo defines patterns that may influence production systems.

## Reporting a Vulnerability

Do not open a public issue for suspected security problems.
Instead:
1. contact the maintainers privately
2. provide a concise reproduction or affected file list
3. describe impact and proposed containment

## Security Expectations for Contributions

Contributions must not:
- introduce real credentials, tokens, or secrets
- weaken permission boundaries
- remove required human-in-the-loop gates for risky actions
- bypass schema validation or idempotency requirements
- add unbounded self-looping orchestration patterns

## Sensitive Areas

Treat changes to the following as security-sensitive:
- `DOCTRINE.md`
- `governance/*`
- `architecture/state-lifecycle.md`
- `capabilities/*`
- `subagents/*`
