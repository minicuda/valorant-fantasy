# ADR 0005: Keep fantasy rules in a framework-independent engine

**Status:** Accepted — domain boundary; individual open rules remain provisional  
**Recorded:** 2026-12-17 (documents prior project decisions)

## Context

The fantasy engine is the product’s core: lineup validation, map-averaged scoring, role penalties and rankings. The same logic must be usable by the worker, server-side services and automated tests without external API calls or a database.

## Decision

Implement the engine as a pure TypeScript package (`packages/fantasy-engine`). Accept normalized, validated inputs and explicit rule configuration; return deterministic results and validation errors. Keep persistence, identity authorization, network calls, time acquisition and score publication in orchestration layers. Use Vitest and synthetic fixtures to develop the engine test-first.

## Alternatives considered

- **Rules embedded in route handlers or UI:** quick initial implementation but duplicates logic and allows divergent validation.
- **Rules embedded entirely in SQL:** useful for aggregation and integrity constraints, but less portable for isolated domain tests.
- **Independent engine:** explicit inputs, reproducible calculations and reusable logic; requires clear contracts and coordination with database constraints.

## Consequences and trade-offs

- Enforce five unique selections, the four mandatory roles and Flex, eligibility and per-team caps (three on single-match days; two on multi-match days).
- Average KDA-derived points across maps actually played; no round normalization. Apply a 25% deduction to the magnitude of the average for a non-Flex role never played. Zero confirmed maps means zero points; incomplete data is not a confirmed zero.
- Support shared competition ranking and cumulative tournament scoring. Do not include a budget or captain multiplier.
- Pass weights and scoring version explicitly. The proposed +2/+1/−1 weights, assist semantics and canonical ranking precision remain unresolved. Exact rational arithmetic and canonical persistence precision are proposed in the database design, not finalized by this ADR.
- Test both two- and three-map series, role switches, off-role penalties on negative scores, duplicates, team caps, zero-map cases and ties. Server transactions must still enforce contest deadlines and authorization.
- Revisit the package boundary only if a concrete cross-runtime requirement cannot be satisfied by the existing contracts.

## Verification and outstanding work

Historical data established feasibility but does not constitute an implemented or tested engine. The first implementation milestone is deterministic unit tests with synthetic inputs; provider-specific integration tests are separate. Resolve open scoring rules before publishing competitive results.

## References

[Product specification, sections 3–5 and 9](../PRODUCT_SPEC.md) · [Database schema, section 6](../DATABASE_SCHEMA.md)
