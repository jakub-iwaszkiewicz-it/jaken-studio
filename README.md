<p align="center"><img src="assets/banner.svg" alt="JAKEN STUDIO | Technology. Systems. Intelligence." width="900"></p>

# JAKEN STUDIO

I define the problems these tools should solve, try out prototypes and review results. AI generated much of the implementation. The frameworks listed here describe the projects, while I am learning programming fundamentals in Java.

A curated catalog of AI-assisted web application prototypes, interactive digital tools, API integrations and deployment experiments by Jakub Iwaszkiewicz.

**Portfolio focus:** entry-level IT support, infrastructure, troubleshooting and practical software development. JAKEN is a personal portfolio identity, not a company or a hosted platform.

## Project catalog

This repository is a documentation hub. It does not contain the application source code, a running service or live demonstrations. Four applications have published source previews in separate repositories. All four builds and full type checks passed on macOS at the initial source-preview checkpoint. CS2 v0.6.0 subsequently passed synthetic sandbox browser E2E and offline HTTP checks; browser runtime verification remains pending for the other three applications. Other projects remain deferred.

| Project | Focus | Status |
| --- | --- | --- |
| [CS2 Player Integrity Hub](projects/cs2-integrity-hub.md) | Next.js, TypeScript, REST APIs, Docker | [Published v0.6.0 source](https://github.com/jakub-iwaszkiewicz-it/cs2-integrity-hub); [99/99 Main CI](https://github.com/jakub-iwaszkiewicz-it/cs2-integrity-hub/actions/runs/46181182310); public demo not deployed |
| [Java Quest](projects/java-quest.md) | React, TypeScript, Vite, Express, Gemini API | [Published source preview](https://github.com/jakub-iwaszkiewicz-it/java-quest); macOS build verified |
| [Study Hub](projects/study-hub.md) | Next.js, TypeScript, KaTeX, JSZip | [Published source preview](https://github.com/jakub-iwaszkiewicz-it/study-hub); macOS build verified |
| [AI Deployment Assistant](projects/ai-deployment-assistant.md) | React, TypeScript, Vite, Express, optional Gemini API | [Published source preview](https://github.com/jakub-iwaszkiewicz-it/ai-deployment-assistant); macOS build verified |
| [Discord Management Platform](projects/discord-management.md) | Node.js, Discord.js, Express, React, TypeScript, PM2 (historical) | Blocked: security and provenance |
| [Budget Planner](projects/budget-planner.md) | React, Vite, TypeScript, Recharts, browser storage, PWA | Source reviewed; anonymization pending |
| [SquadAudit CS2](projects/squadaudit-cs2.md) | React, TypeScript, Zustand, Recharts | Source reviewed; independent release deferred |
| [Physio AI](projects/physio-ai.md) | React, TypeScript, Express, Zod, Gemini API | Research prototype; public release deferred |

## Selected direction

Four flagship source previews are published: AI Deployment Assistant, CS2 Player Integrity Hub, Java Quest and Study Hub. The initial source-preview snapshot recorded 67 passing checks. CS2 v0.6.0 subsequently passed 99/99 Main CI executions (71 unit/regression and 28 Chromium/WebKit executions across 14 E2E cases per browser); see the [validation records](docs/validation.md). This is not proof of production readiness. Other projects remain deferred.

<img src="assets/portfolio-map.svg" alt="Portfolio catalog showing four flagship applications and four deferred or research projects" width="900">

## Explore the documentation

- [Catalog and project status](docs/catalog.md)
- [Architecture and boundaries](docs/architecture.md)
- [Publication roadmap](docs/roadmap.md)
- [Evidence and validation](docs/validation.md)
- [Security and privacy](SECURITY.md)
- [Provenance and AI assistance](docs/provenance.md)
- [Project metadata](catalog/projects.json)

## Related portfolio repositories

| Repository | Role |
| --- | --- |
| [JAKEN NODE](https://github.com/jakub-iwaszkiewicz-it/jaken-node) | Self-hosted infrastructure |
| [JAKEN OPTIMIZE](https://github.com/jakub-iwaszkiewicz-it/jaken-optimize) | Windows endpoint auditing and optimization |
| [JAKEN DIAGNOSTICS](https://github.com/jakub-iwaszkiewicz-it/jaken-diagnostics) | Technical support and troubleshooting case studies |
| [JAKEN CORE](https://github.com/jakub-iwaszkiewicz-it/jaken-core) | AI workflows and knowledge architecture |

## Evidence and authorship

Projects were developed with substantial AI assistance. This catalog distinguishes reviewed source, intended capabilities and verified behavior. It does not assert independent authorship of every line, completed production deployment, external API availability or complete runtime verification. External components retain their own attribution and licensing requirements.

Last catalog review: 2026-11-28. See [CHANGELOG](CHANGELOG.md).
