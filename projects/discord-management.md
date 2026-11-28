# Discord Management Platform

| Field | Value |
| --- | --- |
| Priority | Deferred |
| Status | Blocked: security and provenance |
| Technology | Node.js, Discord.js, Express, React, TypeScript, PM2 (historical) |
| Separate repository | Not scheduled |

## Purpose

Consolidate historical bot automation and deployment-management experiments.

## Reviewed architecture

Bot Deployment Stager is the candidate baseline. Historical moderation, ticketing, voice-channel and process-management modules are reference material, not yet merged.

## Known limitations

Administrative endpoints need verified authentication and authorization. Historical bot credentials and private records must not be redistributed. External code requires provenance and license review.

## Publication gates

Rotate exposed credentials; exclude private records and configurations; establish provenance; enforce least privilege and authorization; test in an isolated test guild before any real deployment.

## Evidence status

Archived source was reviewed during portfolio inventory. This page is a technical overview, not a running demo, test report or claim of production readiness. Build, type-check, integration and runtime outcomes remain unverified in this catalog.

[Return to catalog](../README.md)
