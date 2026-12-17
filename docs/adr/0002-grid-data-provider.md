# ADR 0002: Use GRID as the primary esports data provider

**Status:** Accepted — primary provider; production usage conditional  
**Recorded:** 2026-12-17 (documents prior project decisions)

## Context

Fantasy scoring requires match schedules, team and player identities, completed map KDA statistics and agents played. We evaluated VLR.gg and the unofficial vlrggapi wrapper, Riot’s standard VALORANT developer API, and GRID Open Access. The standard Riot API did not document the required VCT discovery feed in our review; the unofficial wrapper would add upstream access and maintenance concerns.

## Decision

Use GRID Open Access as the primary esports provider, subject to applicable usage rights and launch-critical data quality checks. Isolate provider transport and normalization in `packages/grid-client`. Store normalized records using internal IDs and unique external identifiers. The browser must not call GRID directly; routine tests use synthetic data.

## Alternatives considered

- **VLR.gg / vlrggapi:** useful candidate for statistics but automated collection permissions and production reliability remain unverified; not part of the MVP integration.
- **Standard Riot developer API:** potentially useful for supplementary game content; not selected for professional match discovery.
- **GRID:** official esports feed with historical data coverage demonstrated through our own authenticated requests; live timing, eligibility and data rights require additional work.

## Consequences and trade-offs

- Historical validation retrieved a VCT Pacific tournament schedule (22 series) and two completed series covering six maps and 20 unique participating players. Map-level KDA fields and agent names were present.
- `killAssistsGiven` is available, but equivalence to the desired assist definition is unconfirmed. Keep the scoring configuration provisional until resolved.
- Team-associated player records are not confirmed starters; archived or ambiguous identities require explicit reconciliation and operator-verified eligibility (proposed workflow).
- Delayed Open Access status and early match starts mean GRID alone cannot enforce actual-start lineup locking. An approved timely signal or conservative policy is required before live contests.
- Keep raw provider responses and credentials out of Git; verify public display, redistribution and production usage rights. Follow current quotas and use centralized rate limiting.
- Revisit provider choice if coverage, rights, data quality, freshness or operational cost cannot meet the MVP requirements.

## Verification and outstanding work

Authenticated historical queries were executed locally by the developer. No production ingestion service, real-time delay measurement or permission determination has been completed. See the integration document for query evidence, reported rate limits and remaining validation tasks.

## References

[GRID integration](../GRID_INTEGRATION.md) · [Product specification, section 9](../PRODUCT_SPEC.md#9-open-decisions-and-mvp-launch-blockers)
