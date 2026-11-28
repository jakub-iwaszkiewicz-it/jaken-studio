# Validation and evidence

Recorded checks from the four published source previews (2026-11-28):

| Project | Passing checks | Evidence |
| --- | ---: | --- |
| CS2 Player Integrity Hub | 15 | [Validation record](https://github.com/jakub-iwaszkiewicz-it/cs2-integrity-hub/blob/0f678d572f995dbc114f0383cae39bad10107ec4/docs/VALIDATION.md) |
| Java Quest | 20 | [Validation record](https://github.com/jakub-iwaszkiewicz-it/java-quest/blob/c137b3637c8a0c7e9b0d2d5dfff7cfeb67a8f9d9/docs/validation.md) |
| Study Hub | 20 | [Validation record](https://github.com/jakub-iwaszkiewicz-it/study-hub/blob/ceabc470cf7af47a1fd63b240893fef0d6be840c/docs/validation.md) |
| AI Deployment Assistant | 12 | [Validation record](https://github.com/jakub-iwaszkiewicz-it/ai-deployment-assistant/blob/37c3438a15099392ba0eff79482a1922551d46ff/docs/testing.md) |

Total: 67 passing checks across four separate suites. Java Quest includes eight JVM comparisons. This is limited regression evidence, not end-to-end coverage. All four clean installations, full type checks and production builds passed on macOS (Node.js 24.21.0, npm 11.19.0). All 67 tests passed with zero skips or failures. npm reported zero known vulnerabilities for all four resolved trees on 2026-11-28. Browser integration and live providers remain unverified. Record commands, versions, exit codes, dates and limitations for subsequent checks.
