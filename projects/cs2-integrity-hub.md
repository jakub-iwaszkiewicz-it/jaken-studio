# CS2 Player Integrity Hub

| Field | Value |
| --- | --- |
| Priority | Flagship |
| Status | Published v0.6.0 source; 99/99 Main CI; public demo not deployed |
| Technology | Next.js, TypeScript, REST APIs, Docker |
| Repository | [cs2-integrity-hub](https://github.com/jakub-iwaszkiewicz-it/cs2-integrity-hub) |
| Version | 0.6.0 |

## Scope and evidence

AI-assisted analytical research prototype with a synthetic offline sandbox, source lineage, confidence-aware aggregation, fictional profile comparison and an interactive data quality lab. Live providers are disabled by default.

[Main CI: 99/99 passing executions](https://github.com/jakub-iwaszkiewicz-it/cs2-integrity-hub/actions/runs/46181182310) at commit `405804a10c57f090d474dd780a49da22c1d48348`: 71 unit/regression tests and 28 sandbox browser executions (14 Chromium and 14 WebKit). Offline Docker/HTTP smoke checks, type checks, lint, builds and static export passed.

Historical baseline: [v0.5.2 validation record: 15 passing checks](https://github.com/jakub-iwaszkiewicz-it/cs2-integrity-hub/blob/0f678d572f995dbc114f0383cae39bad10107ec4/docs/VALIDATION.md) at commit `0f678d572f995dbc114f0383cae39bad10107ec4`.

## Remaining gates

Initial macOS clean installation, full type checking and production build passed at the historical checkpoint; npm reported zero known vulnerabilities then. The v0.6.0 Main CI production dependency audit also reported zero known vulnerabilities at that run. A limited pre-deployment security review was completed; further hardening and public deployment are deferred. Live integrations remain unverified. No production readiness is claimed. This is not an anti-cheat system; heuristic scores are not proof of misconduct and DEM parsing is not implemented.

[Return to catalog](../README.md)
