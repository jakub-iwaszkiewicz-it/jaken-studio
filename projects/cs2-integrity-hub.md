# CS2 Player Integrity Hub

| Field | Value |
| --- | --- |
| Priority | Flagship |
| Status | Source reviewed; release blocked |
| Technology | Next.js, TypeScript, REST APIs, Docker |
| Separate repository | `cs2-integrity-hub` (planned, not linked) |

## Purpose

Consolidate player statistics across providers while recording provenance and avoiding duplicate evidence.

## Reviewed architecture

Provider adapters, identity resolution, normalization, source-lineage tracking and dashboard. The reviewed archive labelled v0.5.1 is the candidate baseline; its package metadata reports 0.5.0.

## Known limitations

API coverage and credentials are unverified. Integrity indicators are heuristics, not proof of cheating; unavailable metrics must remain unavailable. Demo parsing is not a supported live feature.

## Publication gates

Rotate credentials where applicable; remove personal identifiers and local configuration; reconcile version metadata; test normalization, provenance, duplicate sources and missing data; run type checks and production build; verify provider terms.

## Evidence status

Archived source was reviewed during portfolio inventory. This page is a technical overview, not a running demo, test report or claim of production readiness. Build, type-check, integration and runtime outcomes remain unverified in this catalog.

[Return to catalog](../README.md)
