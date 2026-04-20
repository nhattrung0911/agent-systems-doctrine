# Changelog

## Adoption and Cost Doctrine Patch

Added:
- `architecture/cost-optimization.md`
- `platforms/mapping-hiclaw.md`
- `platforms/mapping-openclaw.md`
- `platforms/mapping-openai-sdk.md`

Amended:
- `README.md` — added Quick Start, Implementation Path, When to Use, When Not to Use; updated platform list
- `architecture/README.md` — added entry for `cost-optimization.md`
- `CHANGELOG.md`

Notes:
- V1 foundation and `DOCTRINE.md` remain frozen.
- V2 baseline unchanged.
- This patch adds public adoption guidance and API cost governance doctrine only.
- All wording is model-agnostic.


## V2 Minimal Delta Patch

Added:
- `architecture/streaming-events.md`
- `capabilities/capability-routing.md`
- `SECURITY.md`
- `CONTRIBUTING.md`
- `CODE_OF_CONDUCT.md`
- `.github/CODEOWNERS`
- `.github/PULL_REQUEST_TEMPLATE.md`
- `.github/ISSUE_TEMPLATE/config.yml`

Amended:
- `README.md`
- `architecture/README.md`
- `architecture/state-lifecycle.md`
- `governance/action-risk-taxonomy.md`
- `telemetry/eval-standards.md`
- `decisions/template-adr.md`

Notes:
- V1 foundation remains frozen.
- V2 adds Day-2 scaling primitives only.
- Numeric activation thresholds are operationally configured, not doctrine constants.
