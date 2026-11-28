# CS2 Player Integrity Hub

| Field | Value |
| --- | --- |
| Priority | Flagship |
| Status | Published source preview; macOS build verified |
| Technology | Next.js, TypeScript, REST APIs, Docker |
| Repository | [cs2-integrity-hub](https://github.com/jakub-iwaszkiewicz-it/cs2-integrity-hub) |
| Version | 0.5.2 (source preview) |

## Scope and evidence

Source lineage, normalization and aggregation tests; live providers disabled by default. Version metadata reconciled.

[Validation record: 15 passing checks](https://github.com/jakub-iwaszkiewicz-it/cs2-integrity-hub/blob/0f678d572f995dbc114f0383cae39bad10107ec4/docs/VALIDATION.md). Evidence applies to commit `0f678d572f995dbc114f0383cae39bad10107ec4`.

## Remaining gates

Clean installation, full type checking and production build passed on macOS; npm reported zero known vulnerabilities on 2026-11-28. Next: verify browser and HTTP flows and review deployment security. Live integrations are unverified where applicable. No production readiness is claimed. Heuristic scores are not proof of misconduct; DEM parsing is not implemented.

[Return to catalog](../README.md)
