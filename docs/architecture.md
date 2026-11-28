# Portfolio architecture

![Portfolio map](../assets/portfolio-map.svg)

JAKEN STUDIO is a catalog, not a monorepo or a shared runtime. Each application is an independent candidate with its own dependencies, build lifecycle and release criteria.

## Application patterns

| Pattern | Candidates |
| --- | --- |
| React client and Express service | Java Quest, AI Deployment Assistant, Physio AI, Discord Management Platform |
| Next.js application with server-side routes | CS2 Player Integrity Hub, Study Hub |
| Browser-local interactive application | Budget Planner, SquadAudit CS2 |

These are reviewed architectural patterns, not verified deployment topologies.

## Trust boundaries

- Browser input is untrusted. Validate on the server when data crosses a service boundary.
- API credentials belong in server-side configuration, never in client bundles or examples.
- External responses need schema validation, timeouts, clear errors and provenance labels.
- Administrative actions require authentication, authorization and least privilege.
- User-provided archives require limits and safe path handling.
- Demonstrations should use synthetic or authorized data, with real integrations disabled by default where appropriate.

## Repository boundaries

JAKEN NODE documents infrastructure, JAKEN OPTIMIZE covers endpoint work, JAKEN DIAGNOSTICS covers support cases, and STUDIO catalogs applications. JAKEN CORE is planned to document AI workflows and knowledge management. None of these relationships imply live service integration.
