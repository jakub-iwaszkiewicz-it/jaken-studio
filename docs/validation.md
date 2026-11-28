# Validation and evidence

## Historical source-preview snapshot (2026-11-28)

Recorded checks from the initial four published source previews:

| Project | Passing checks | Evidence |
| --- | ---: | --- |
| CS2 Player Integrity Hub | 15 | [Validation record](https://github.com/jakub-iwaszkiewicz-it/cs2-integrity-hub/blob/0f678d572f995dbc114f0383cae39bad10107ec4/docs/VALIDATION.md) |
| Java Quest | 20 | [Validation record](https://github.com/jakub-iwaszkiewicz-it/java-quest/blob/c137b3637c8a0c7e9b0d2d5dfff7cfeb67a8f9d9/docs/validation.md) |
| Study Hub | 20 | [Validation record](https://github.com/jakub-iwaszkiewicz-it/study-hub/blob/ceabc470cf7af47a1fd63b240893fef0d6be840c/docs/validation.md) |
| AI Deployment Assistant | 12 | [Validation record](https://github.com/jakub-iwaszkiewicz-it/ai-deployment-assistant/blob/37c3438a15099392ba0eff79482a1922551d46ff/docs/testing.md) |

Total: 67 passing checks across four separate suites. Java Quest includes eight JVM comparisons. This is limited regression evidence, not end-to-end coverage. All four clean installations, full type checks and production builds passed on macOS (Node.js 24.21.0, npm 11.19.0). All 67 tests passed with zero skips or failures. npm reported zero known vulnerabilities for all four resolved trees on 2026-11-28. At that checkpoint, browser integration and live providers were unverified.

## Subsequent CS2 v0.6.0 validation (2026-11-28)

- Main commit: `405804a10c57f090d474dd780a49da22c1d48348`.
- [Main CI 46181182310](https://github.com/jakub-iwaszkiewicz-it/cs2-integrity-hub/actions/runs/46181182310): SUCCESS; 71/71 unit/regression tests and 28/28 browser executions (14 Chromium and 14 WebKit), 99/99 total, zero failures or skips.
- Type checking, lint, production build, offline Docker/HTTP smoke checks, static export and bundle scan passed. Production npm audit reported zero known vulnerabilities at that run; the separate E2E dependency audit was not performed.
- Browser coverage applies to the synthetic offline sandbox, not live integrations, real-device Safari or complete accessibility/security verification. Public demo not deployed.
- Browser runtime verification remains pending for the other three applications. Live provider behavior remains unverified where applicable.

The historical 67 checks are not a current aggregate and must not be added to the 99 executions as distinct tests. Record commands, versions, exit codes, dates and limitations for subsequent checks.
