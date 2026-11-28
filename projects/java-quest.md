# Java Quest

| Field | Value |
| --- | --- |
| Priority | Flagship |
| Status | Published source preview; macOS build verified |
| Technology | React, TypeScript, Vite, Express, Gemini API |
| Repository | [java-quest](https://github.com/jakub-iwaszkiewicz-it/java-quest) |
| Version | 0.1.0 (source preview) |

## Scope and evidence

Includes eight comparisons with JDK 21; bounded simulator and exact output comparison. Optional AI disabled by default.

[Validation record: 20 passing checks](https://github.com/jakub-iwaszkiewicz-it/java-quest/blob/c137b3637c8a0c7e9b0d2d5dfff7cfeb67a8f9d9/docs/validation.md). Evidence applies to commit `c137b3637c8a0c7e9b0d2d5dfff7cfeb67a8f9d9`.

## Remaining gates

Clean installation, full type checking and production build passed on macOS; npm reported zero known vulnerabilities on 2026-11-28. Next: verify browser and HTTP flows and review deployment security. Live integrations are unverified where applicable. No production readiness is claimed. The simulator is not a JVM and the tests do not prove language conformance.

[Return to catalog](../README.md)
