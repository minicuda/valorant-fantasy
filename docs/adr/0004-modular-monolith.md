# ADR 0004: Organize the project as a modular monolith with npm workspaces

**Status:** Accepted — repository and architecture baseline  
**Recorded:** 2026-12-17 (documents prior project decisions)

## Context

One product currently serves a single web application and a background ingestion workload. Shared scoring and database logic must be reused without introducing distributed-service complexity. The repository is initialized with npm workspaces and a Next.js app.

## Decision

Use a modular monorepo with `apps/web`, `apps/worker`, `packages/fantasy-engine`, `packages/grid-client`, `packages/database` and a small `packages/shared` as needed. Use npm workspaces and a single root lockfile. Introduce packages when their responsibilities become concrete. The web and worker are separate runtime entry points sharing domain and persistence code, not independently owned microservices.

## Alternatives considered

- **Single unstructured Next.js app:** fastest to start but risks coupling scoring, provider integration and persistence to web code.
- **Modular monorepo:** explicit package boundaries and shared dependencies with low tooling overhead.
- **Microservices or separate repositories:** independent scaling and deployment, but additional networking, contracts, coordination and operations.
- **Nx/Turborepo:** potential future build orchestration; unnecessary until the simple workspace scripts become insufficient.

## Consequences and trade-offs

- Dependency direction: web → engine/database; worker → engine/grid-client/database; shared types may be consumed by packages without reverse dependencies. The engine has no framework or infrastructure dependency.
- Maintain a single root lockfile and run deterministic CI installs (`npm ci`). Add package scripts and tests as each workspace is implemented.
- Keep provider credentials and local GRID fixtures outside version control; synthetic fixtures can be committed.
- Deploy web and worker separately when necessary without requiring service-to-service HTTP calls for core business logic.
- Revisit build orchestration or service extraction only with concrete performance, ownership or isolation needs.

## Verification and outstanding work

The workspace foundation and local starter are confirmed. The remaining packages, worker deployment and CI are planned. Validate clean installs, dependency boundaries and builds as modules are introduced.

## References

[Architecture, sections 3–4 and 13–15](../ARCHITECTURE.md)
