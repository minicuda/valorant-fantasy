# ADR 0001: Use Next.js App Router for the web application

**Status:** Accepted — framework choice; implementation incremental  
**Recorded:** 2026-12-17 (documents prior project decisions)

## Context

The MVP needs an authenticated, interactive lineup builder and public matchday, tournament and leaderboard pages. We considered a React SPA using Vite with an Express backend, as well as a single Next.js application. The choice is based on product requirements rather than the developer's prior framework experience.

## Decision

Use Next.js App Router with TypeScript for the web application and its HTTP API. Use Server Components where appropriate for public pages and server-side reads, Client Components for interactive state, and Route Handlers or server-side application services for authenticated mutations. Do not introduce a separate Express service for the MVP. Keep the synchronization worker outside the web request lifecycle (ADR 0006).

## Alternatives considered

- **React + Vite and Express:** straightforward SPA and independently deployable API; requires separate routing, API deployment and additional work for server-rendered public pages and metadata.
- **Next.js App Router:** integrated rendering, routing and HTTP handlers; requires care with server/client boundaries, caching and deployment-specific runtime limits.
- **Dedicated backend from day one:** useful for multiple independent consumers but unnecessary for the current web-only MVP.

## Consequences and trade-offs

- Public pages can use server rendering and metadata when useful; this does not guarantee SEO outcomes.
- Interactive lineup components remain client-side where needed, while the server is authoritative for validation and writes.
- Server-only modules must not be imported into client bundles. User-specific responses must not leak through shared caching; leaderboard freshness must be explicit.
- Keep business logic in shared packages rather than coupling it to framework route handlers.
- Revisit if a separately deployable public API, mobile clients or measured operational constraints justify extraction.

## Verification and outstanding work

The Next.js starter application has run locally. Feature routes, authorization, caching behavior and production deployment remain to be implemented and verified. Validate these via service and browser tests; do not infer production readiness from the starter page.

## References

[Architecture, sections 2–5](../ARCHITECTURE.md) · [Product specification](../PRODUCT_SPEC.md)
