# ADR 0006: Run esports synchronization in a separate Node.js worker

**Status:** Accepted — runtime separation; hosting and cadence proposed  
**Recorded:** 2026-12-17 (documents prior project decisions)

## Context

GRID data must be fetched periodically and reconciled independently of user traffic. Match statistics can be delayed, incomplete or corrected, and retries must not duplicate fantasy scores. A request-driven Next.js API is not the intended home for persistent synchronization loops.

## Decision

Run a separate Node.js/TypeScript worker in `apps/worker`, using the shared GRID client, database and fantasy-engine packages. Fetch provider data centrally, validate and normalize it, persist updates idempotently, and trigger score reconciliation when scoring inputs change. The Next.js application reads stored data and handles authenticated user operations.

## Alternatives considered

- **Fetch GRID per browser/user request:** couples provider load and latency to user traffic and risks secret exposure or inconsistent snapshots.
- **Polling inside web request handlers:** simpler deployment but fragile for sustained jobs and subject to hosting runtime constraints.
- **Separate worker:** isolates job lifecycles, rate limits and recovery from web traffic; requires a second runtime and monitoring.
- **Dedicated distributed queue/service:** useful at larger scale; not necessary until job volume or reliability requirements justify it.

## Consequences and trade-offs

- Use configurable polling, shared rate limits, per-series serialization, timeouts and bounded backoff. The initial 30-second active polling interval is a proposal, not a live-data latency guarantee.
- Make upserts and score publication idempotent. Use input revisions and transactional publication so stale calculations cannot overwrite newer results or award duplicate points.
- Do not make network calls while holding database write transactions. Treat invalid or missing fields as incomplete; preserve last valid data and log sanitized failures.
- Delayed series status cannot guarantee fair lineup locking; enforce an independently approved deadline/lock mechanism. Do not automatically reopen based on delayed state.
- Monitor last successful sync, data freshness, job failures and reconciliation outcomes. Choose worker hosting (e.g., Railway or Render candidates) after checking cost and runtime requirements.
- Revisit separate queue infrastructure or polling cadence only after observing load, quotas and recovery behavior.

## Verification and outstanding work

No worker is implemented or deployed yet. Validate repeat ingestion, failure recovery, rate limiting, concurrent score publication and delayed/early start scenarios with synthetic tests and authorized smoke tests. Hosting, live-data delay and correction policy remain open.

## References

[GRID integration, sections 7–10](../GRID_INTEGRATION.md) · [Architecture, sections 8 and 12](../ARCHITECTURE.md)
