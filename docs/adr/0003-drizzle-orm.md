# ADR 0003: Use Drizzle ORM with Supabase PostgreSQL and Auth

**Status:** Accepted — database access approach  
**Recorded:** 2026-12-17 (documents prior project decisions)

## Context

The product needs relational constraints, transactional lineup replacement, score aggregation and competition ranking. Supabase provides managed PostgreSQL and authentication. We considered the Supabase JavaScript SDK/PostgREST for data access versus direct PostgreSQL access through Drizzle.

## Decision

Use Drizzle ORM for server-side database schema, queries and migrations, with PostgreSQL hosted on Supabase and Supabase Auth for user identity. Keep the canonical schema and migration history in `packages/database`. Do not maintain a second migration history under `supabase/`.

## Alternatives considered

- **Supabase JS SDK / PostgREST:** managed API access and integration with user-context RLS; complex transactions may require database functions or RPCs.
- **Drizzle with direct PostgreSQL access:** typed schema and explicit SQL/transaction control; requires connection management, server-side authorization and careful grants.
- **Raw SQL only:** full control, but less consistent TypeScript schema integration and more manual mapping.

## Consequences and trade-offs

- Enforce identity, eligibility and uniqueness with relational keys and constraints. Use transactions for cross-row invariants, including complete five-player lineups and the contest-lock protocol.
- Verify Supabase sessions on the server. Direct Drizzle connections do not automatically carry the caller’s Supabase RLS identity. Enforce authorization explicitly, restrict runtime grants and protect any exposed Data API tables.
- Use least-privilege credentials for each runtime and a controlled migration process; choose pool/direct connection settings for the actual hosting environment.
- Keep database types and infrastructure outside the pure fantasy engine. Do not use display-rounded values as ranking keys; numerical precision remains subject to product approval.
- Revisit only if measured query, operational or authorization requirements warrant changing the access approach.

## Verification and outstanding work

The ORM and auth choice is agreed, but no Supabase project, schema migration or live database connection is established by this ADR. Verify migrations on a disposable database, constraints, concurrent lineup writes and access-control boundaries before release.

## References

[Database schema](../DATABASE_SCHEMA.md) · [Architecture, sections 6, 7 and 10](../ARCHITECTURE.md)
