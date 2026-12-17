# VALORANT Fantasy — Architecture

| Field | Value |
| --- | --- |
| Version | 1.0 (MVP design baseline) |
| Status | Proposed implementation design; not yet implemented |
| Product requirements | [PRODUCT_SPEC.md](./PRODUCT_SPEC.md) |
| Architecture | Modular monolith with a separate synchronization worker |
| Initial competition | VCT Pacific |
| Primary data provider | GRID Open Access |

## 1. Goals and constraints

The application enables authenticated users to select five professional players for a matchday, receive reproducible KDA-based fantasy scores and compete on global matchday and tournament leaderboards. The initial architecture should be maintainable by a small team, inexpensive to operate and extensible to additional regions without redesigning the scoring engine.

- Keep fantasy rules independent of frameworks, the database and data providers.
- Treat the backend as the authority for lineup eligibility, contest deadlines and scoring.
- Fetch esports data centrally rather than making a GRID request for each user.
- Preserve historical player/team associations and scoring-rule versions.
- Prefer straightforward relational queries and periodic synchronization over distributed infrastructure.
- Keep provider credentials and unauthorized raw data out of client bundles and Git history.

The product specification governs game behavior. Where that specification lists an open decision, this document describes a proposed engineering approach, not a new finalized product rule.

## 2. Technology stack

| Layer | Technology | Rationale |
| --- | --- | --- |
| Web application and HTTP API | Next.js App Router, React, TypeScript | One application for interactive pages, server-rendered public pages and HTTP endpoints. |
| Styling and components | Tailwind CSS, shadcn/ui | Responsive UI and reusable component primitives. |
| Client-side server state | TanStack Query, where needed | Fetching, caching and refreshing dynamic data; avoid duplicating server state. |
| Input validation | Zod | Runtime validation at API and provider boundaries. |
| Database | PostgreSQL on Supabase | Relational integrity, transactions and ranking queries. |
| Database access | Drizzle ORM | Typed schema, SQL migrations and direct transactional queries. |
| Authentication | Supabase Auth | Managed user identity and session handling. |
| Synchronization | Node.js and TypeScript worker | Provider ingestion, retries and score reconciliation outside web requests. |
| Testing | Vitest, Playwright | Domain, integration and browser-level verification. |
| Repository and dependencies | Git, npm workspaces | Shared packages and one dependency lockfile. |
| CI | GitHub Actions | Automated linting, type checks, tests and builds. |
| Deployment | Vercel (web), Supabase (database/auth) | Proposed managed hosting; worker host remains undecided. |

The framework and database access decisions are agreed. The listed libraries and hosting choices are the intended stack; most are not installed or deployed yet. Exact dependency versions will be recorded in the repository lockfile.

## 3. System context and runtime boundaries

```mermaid
flowchart TD
    U[Browser] -->|HTTPS| W[Next.js web application]
    U <-->|Sign-in and session| A[Supabase Auth]
    W -->|Validate session| A
    W -->|Authorized services and Drizzle| D[(PostgreSQL)]
    W --> E[Shared fantasy engine]
    J[Node.js synchronization worker] -->|Authenticated GraphQL| G[GRID API]
    J --> N[GRID client and normalization]
    J --> E
    J -->|Transactional updates| D
```

- The web application owns user-facing pages, HTTP endpoints, authenticated actions and administrative operations.
- The worker owns scheduled ingestion and reconciliation. It does not need a public HTTP API for MVP business logic.
- Both runtime processes reuse the fantasy engine and database package. They do not communicate through a separate microservice network.
- PostgreSQL is the durable source of truth for normalized esports data, contest state, lineups and scores. GRID is the upstream source for professional match data, subject to validation and permitted use.
- Neither the browser nor a public web endpoint proxies arbitrary requests to GRID. Public reads use our stored data.

## 4. Repository structure

```text
valorant-fantasy/
├── apps/
│   ├── web/                  # Next.js application (initialized)
│   │   └── src/
│   │       ├── app/          # Pages, layouts and route handlers
│   │       ├── components/   # Reusable UI
│   │       ├── features/     # Matchdays, lineups, leaderboards, admin
│   │       └── server/       # Auth and server-only application services
│   └── worker/               # GRID synchronization and scoring jobs
├── packages/
│   ├── fantasy-engine/       # Pure scoring, validation and ranking
│   ├── grid-client/          # GraphQL transport, schemas and normalization
│   ├── database/             # Drizzle schema, migrations and repositories
│   └── shared/               # Small cross-runtime types and constants
├── fixtures/
│   ├── synthetic/            # Version-controlled test data
│   └── grid/                 # Local provider responses; Git-ignored
├── docs/
│   ├── PRODUCT_SPEC.md
│   ├── ARCHITECTURE.md
│   ├── DATABASE_SCHEMA.md
│   ├── GRID_INTEGRATION.md
│   └── adr/
├── .github/workflows/
├── supabase/                 # Optional local platform configuration
├── package.json
├── package-lock.json
├── tsconfig.base.json
├── .env.example
└── README.md
```

Only the Next.js application and root workspace foundation are confirmed initialized so far. Other paths are planned; do not create empty packages solely to match the diagram. Drizzle migrations should have one canonical location in `packages/database`; do not maintain duplicate migration histories under `supabase/`.

### Dependency rules

```mermaid
flowchart LR
    Web[apps/web] --> Engine[fantasy-engine]
    Web --> DB[database]
    Worker[apps/worker] --> Engine
    Worker --> DB
    Worker --> Grid[grid-client]
    Engine --> Shared[shared]
    Grid --> Shared
    DB --> Shared
```

The fantasy engine must not import React, Next.js, Drizzle, Supabase, GRID client code or environment variables. The grid-client package translates provider-specific fields into explicit normalized contracts. The shared package must remain small and avoid dependencies on application or infrastructure packages. Application services orchestrate use cases and transactions; repositories encapsulate persistence where useful. Avoid adding interfaces and layers with no concrete need.

## 5. Application rendering and API design

Public matchday, tournament and leaderboard pages can use Server Components for initial data retrieval. Interactive lineup selection, countdowns and dynamic leaderboard refreshes use Client Components as appropriate. Server Components should call server-side services directly instead of making an HTTP request to their own application. Browser interactions use authenticated Route Handlers where needed.

| Proposed route | Responsibility |
| --- | --- |
| `/` | Landing page and current competition |
| `/tournaments/[id]` | Tournament schedule and overview |
| `/matchdays/[id]` | Matchday fixtures, contest status and eligible players |
| `/matchdays/[id]/lineup` | Authenticated lineup builder and score breakdown |
| `/matchdays/[id]/leaderboard` | Global matchday standings |
| `/tournaments/[id]/leaderboard` | Cumulative tournament standings |
| `/profile` | Basic account/profile details |
| `/admin` | Restricted contest and player eligibility operations (UI may be deferred) |

Proposed HTTP contracts (paths and payloads to be refined before implementation):

| Method and path | Purpose | Access |
| --- | --- | --- |
| `GET /api/matchdays` | Browse matchdays | Public, subject to data permissions |
| `GET /api/matchdays/:id` | Contest details and eligible pool | Public, subject to data permissions |
| `GET /api/matchdays/:id/lineup` | Read current user's lineup | Authenticated |
| `PUT /api/matchdays/:id/lineup` | Create or replace current user's complete lineup | Authenticated |
| `DELETE /api/matchdays/:id/lineup` | Delete current user's lineup before locking | Authenticated |
| `GET /api/matchdays/:id/leaderboard` | Paginated matchday standings | Public, subject to data permissions |
| `GET /api/tournaments/:id/leaderboard` | Paginated tournament standings | Public, subject to data permissions |

Validate request payloads with Zod and return consistent error codes (e.g., `INVALID_LINEUP`, `CONTEST_LOCKED`, `INELIGIBLE_PLAYER`). Use HTTP 401 for missing/invalid authentication, 403 for forbidden actions, 404 for missing resources, and an appropriate 400/409/422 response for invalid input or state conflicts. Derive user identity from the verified session, never from a caller-supplied `userId`. Finalized response schemas and pagination contracts belong in implementation documentation.

## 6. Persistence model

The detailed schema will be maintained in [DATABASE_SCHEMA.md](./DATABASE_SCHEMA.md). The following table groups describe intended responsibilities, not existing database objects.

| Domain | Planned tables |
| --- | --- |
| Esports identity and schedule | `titles`, `tournaments`, `teams`, `players`, `team_rosters`, `matches`, `match_teams`, `maps`, `agents` |
| Professional performance | `player_map_stats` |
| Fantasy competition | `matchdays`, `matchday_matches`, `eligible_players`, `fantasy_lineups`, `lineup_players` |
| Scoring | `scoring_rule_versions`, `player_scores`, `lineup_player_scores`, `lineup_scores` |
| Users and operations | `profiles`, synchronization and administrative audit records |

Use internal UUID primary keys and unique external GRID identifiers where present. Do not equate players solely by nickname. GRID may return archived or changed identity records; reconciliation must be explicit. Matchday eligibility records preserve player/team context even after subsequent roster changes. Map statistics should have a unique map/player key and reference actual agents played.

A tournament leaderboard groups child-stage matches under a canonical fantasy tournament. Matchday grouping uses a configurable competition timezone, not the viewer's local timezone. The exact timezone and exceptional scheduling policy are open decisions. Store instants in `TIMESTAMPTZ` and contest dates separately.

Use database uniqueness and foreign keys to enforce one lineup per user/matchday, one player per lineup, and one selection per role slot. Enforce the five-slot requirement, eligibility and team caps within a transaction, not just with client-side validation. Historical records referenced by completed contests should not be destructively replaced on roster refresh.

Drizzle migrations are version-controlled. Apply migrations through a controlled deployment step rather than concurrent application startup. Use pooled or direct connection settings appropriate to each runtime and the chosen hosting configuration; validate these against the actual deployment before launch.

## 7. Lineup submission and locking

```mermaid
sequenceDiagram
    participant B as Browser
    participant W as Next.js
    participant D as PostgreSQL
    B->>W: PUT complete lineup
    W->>W: Verify session and request shape
    W->>D: Begin transaction; lock contest row
    W->>D: Read authoritative time, status and eligibility
    W->>W: Validate five slots, unique players and team caps
    alt Contest open and selection valid
        W->>D: Replace lineup and selections atomically
        W->>D: Commit
        W-->>B: Saved lineup
    else Locked or invalid
        W->>D: Roll back
        W-->>B: Structured error
    end
```

The contest lifecycle is `UPCOMING → OPEN → LOCKED → SCORING → FINALIZED`, with `CANCELLED` for exceptional contests. Transition rules, score corrections and cancellation policies must be defined before implementing the affected operations.

All lineup creation, editing and deletion must use the same authoritative locking protocol as administrative lock/eligibility changes. A proposed implementation uses a transaction and a row lock on the matchday, checks the database clock after acquiring the lock, and rejects writes if the status is not open or the enforced deadline has passed. This prevents a concurrent request from bypassing a completed lock transition. Transactions must remain short; no GRID network request should execute while holding a contest lock. Load test this approach before introducing more elaborate locking schemes.

**Launch-critical limitation:** the intended rule is to lock when the first actual match begins. GRID Open Access is delayed, and historical fixtures include a match starting earlier than scheduled. The design cannot guarantee that exact boundary using delayed status or the scheduled start alone. A reliable real-time signal, conservative deadline or manual control must be agreed. Keep a scheduled/enforced deadline and recorded lock timestamp distinct. A client countdown is informational, not an authorization control. The final policy must be reflected in PRODUCT_SPEC.md.

## 8. GRID synchronization and data quality

The integration uses two validated API families: Central Data for title, tournament, series and roster discovery; Series State for map-level player statistics, agent selections and historical status. Exact GraphQL documents, field mappings, rate limits and response examples belong in GRID_INTEGRATION.md.

Proposed worker operations:

| Job | Responsibility |
| --- | --- |
| Tournament/schedule sync | Discover configured competitions, normalize fixtures and update scheduled times |
| Team/player sync | Refresh external identities and roster associations; flag discrepancies |
| Match state sync | Retrieve current/final series state and map statistics |
| Scoring reconciliation | Recalculate affected matchday and lineup scores after valid statistical changes |
| Recovery | Retry failures and recheck incomplete or corrected matches |

Use periodic polling with configurable cadence, respecting the applicable GRID rate limits. Prioritize active matches and reduce polling for future or completed matches. Back off on throttling and transient failures; use bounded retries with jitter and record failures for review. Avoid overlapping executions through a database-backed job claim/lease or equivalent single-worker scheduling guarantee. No external queue is required initially.

Normalize and validate responses before committing them. Treat GraphQL `errors`, missing fields, invalid states and partial data explicitly even if the HTTP status is successful. Use transactional upserts keyed by stable identifiers; retries must not duplicate matches, map records or fantasy scores. Keep last successful sync timestamps and report stale data honestly. Avoid allowing an older snapshot to overwrite a newer accepted state; the provider ordering/version strategy remains to be verified.

Team roster records are not a confirmed starting five. The proposed MVP uses an admin-verified eligibility list with recorded team and verification time; a full admin UI is optional initially. Confirm this workflow before opening live contests. Missing statistics are not proof of non-participation. Unknown agent mappings, unresolved identities or invalid results block affected score finalization rather than silently assigning a penalty or zero.

## 9. Fantasy scoring and rankings

The engine operates on normalized inputs and versioned rules. Its core functions should be deterministic and side-effect-free. Inputs include eligible players, selected slots, professional team associations, completed map statistics and actual agent roles. Outputs include structured validation errors and explainable scoring breakdowns.

1. Calculate a player's base score from KDA across maps actually played, divided by their played map count.
2. Derive the set of roles played from actual agents; apply one 25% deduction to the magnitude of the average for unmatched non-Flex slots.
3. Sum the five final selection scores to produce the lineup total.
4. Rank valid lineups by score using shared competition ranking. Tournament totals sum matchday scores; missed days contribute zero.

KDA weights (+2 kill, +1 assist, -1 death) remain proposed; GRID `killAssistsGiven` semantics are unresolved. Make weights a versioned rule configuration and finalize them before releasing competitive scoring. Do not use floating-point display values as ranking keys. Select a canonical precision and equality policy before persistence; preserve calculation precision until the display boundary.

Compute base scores once per player/matchday and reuse them for selection-specific penalties. Replace affected score records idempotently on corrections rather than incrementing totals repeatedly. Persist the rule version and enough score inputs/breakdowns for reproducibility. Publish finalized scores only after required series are complete and their data validated. Whether to display provisional scores and how to reopen finalized contests are open product decisions.

Use PostgreSQL views or queries for matchday and tournament leaderboards, with `RANK()` over the canonical total score. A secondary stable identifier may order rows within a tied rank for pagination, but must not alter the rank. For tournament rankings, sum eligible lineup scores across the canonical tournament's contests. Dedicated leaderboard tables, Redis and materialized views are unnecessary until measured query/load requirements justify them.

## 10. Authentication, authorization and secrets

Supabase Auth provides user identities and sessions. Next.js server-side code verifies the session before user-specific operations; the authenticated identity maps to a local profile. Administrative access must use server-controlled roles or permissions, not editable profile metadata. No caller may submit a lineup on behalf of another account.

Because Drizzle connects directly to PostgreSQL, a user session does not automatically propagate its Supabase Row Level Security context. Enforce authorization explicitly in server-side services and restrict database roles/grants. Configure RLS and schema exposure for any tables reachable via Supabase's Data API; internal tables should not be directly accessible to anonymous or ordinary authenticated clients. Do not rely on RLS to protect queries made through a privileged database role. Use separate least-privilege runtime and migration credentials where feasible.

Proposed environment variables (names may be finalized during setup):

| Variable | Runtime | Handling |
| --- | --- | --- |
| `NEXT_PUBLIC_SUPABASE_URL` | Web | Public configuration |
| `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | Web | Public client key, not privileged |
| `DATABASE_URL` | Web and worker | Secret; server-only, runtime-specific credentials |
| `GRID_API_KEY` | Worker | Secret; never exposed to browser |

Any additional privileged Supabase credential must remain server-only and should be introduced only if a concrete operation requires it. Environment examples use placeholders. Do not log authorization headers, tokens or database connection strings. Use HTTPS, validate all untrusted input, restrict cross-origin writes and protect cookie-authenticated mutations against CSRF. Apply application-level abuse limits to expensive reads and authenticated writes.

Do not commit raw GRID responses or publish provider assets/data without confirming the applicable permissions. Repository visibility is currently private; that does not replace secure secret management. Use synthetic data in public-compatible tests and documentation.

## 11. Testing strategy

| Layer | What to verify |
| --- | --- |
| Domain unit tests (Vitest) | Slot uniqueness, eligibility, team caps, average scoring, role matching, negative scores, zero maps, ties and cumulative standings |
| Provider contract tests | Valid and malformed GraphQL responses, identity conflicts, unknown agents, missing/partial stats and repeated ingestion |
| Database integration tests | Migrations, constraints, atomic lineup replacement, concurrent lock/write races, score recomputation and ranking queries |
| HTTP/service tests | Authentication, ownership, admin authorization, state transitions and structured errors |
| Browser tests (Playwright) | Browse matchday, build/edit lineup, locked submission rejection, score breakdown and leaderboard views |

Use synthetic fixtures by default, including two-map and three-map series with comparable average performance, a one-match day with a three-player team cap, a multi-match day with a two-player cap, substitutions and ties. Keep captured GRID validation files local unless redistribution is approved. CI must not require a live GRID key or make live provider calls for routine tests. Optional authenticated smoke tests are separate from the default pipeline.

## 12. Deployment and operations

The proposed deployment has a Next.js web service on Vercel, PostgreSQL/Auth on Supabase and a separate persistent or scheduled Node.js worker. Railway and Render are worker-hosting candidates, not selected providers. Verify hosting limits, connection pooling, cost and job scheduling capabilities before deploying. Local development should support synthetic fixtures and deterministic tests without network access to GRID.

Keep development/test environments separate from production. Use GitHub Actions to install from the lockfile (`npm ci`) and run lint, type checking, tests and production build as packages are added. Use feature branches and reviewed pull requests; do not assume branch protection is available or configured on the current private repository plan. Secrets belong in the environment or deployment secret store, not the repository.

At minimum, capture structured logs for request failures, job execution, match identifiers, data freshness, invalid provider responses and score finalization failures. Track job success/failure and synchronization lag. Provide a recovery runbook covering provider outages, stale schedules, invalid rosters, failed scoring and corrections. Configure backups and test restoration before competitive launch. No real-time SLA or capacity target has been validated yet.

## 13. Implementation order

| Step | Deliverable |
| --- | --- |
| 1 | Complete foundational docs and CI baseline |
| 2 | Create framework-independent fantasy engine with unit tests |
| 3 | Define normalized esports contracts and GRID client with synthetic contract tests |
| 4 | Implement Drizzle schema, migrations and persistence integration tests |
| 5 | Implement ingestion worker, eligibility workflow and scoring reconciliation |
| 6 | Implement authenticated lineup services, enforce locking and expose leaderboards |
| 7 | Build Next.js user journeys and administration tools as required |
| 8 | Validate complete historical matchdays, concurrency, security and deployment readiness |

This is an incremental plan, not a claim that implementation is complete. The pure engine can be developed before database/hosting setup. Open decisions must be resolved before the affected production functionality is finalized.

## 14. Open decisions and risks

| Risk / decision | Proposed mitigation or next action |
| --- | --- |
| Exact KDA weights and assist semantics | Confirm weights and provider field meaning; version the scoring rules. |
| Starting roster eligibility and pre-lock changes | Agree verified roster source, update process and invalidated lineup policy. |
| Delayed match state and early starts | Confirm delay; agree enforceable lock policy before accepting live lineups. |
| Identity changes and agent mappings | Explicit reconciliation and unknown-agent handling; no nickname-only joins. |
| Matchday timezone and exceptional schedules | Choose canonical timezone; specify rescheduling/cancellation handling. |
| Numerical precision and tie equality | Define canonical numeric representation and test ties across different map counts. |
| Score corrections and provisional publication | Specify finalization/reconciliation policy and audit trail. |
| GRID data rights and operational limits | Confirm allowed public display, raw-data redistribution, current quotas and usage terms. |
| Deployment, cost and availability | Select worker host and validate runtime/connection limits, backups and operational budget. |

See Section 9 of PRODUCT_SPEC.md for the corresponding product decisions. Do not infer acceptance of an unresolved product requirement from its proposed technical mitigation here.

## 15. Deferred complexity

No dedicated Express API, independent microservices, Redis, Kubernetes, exclusive drafting service, private rooms or WebSocket infrastructure are required for the MVP. Revisit these only when product needs or measured load make them necessary. The shared domain and persistence boundaries leave room for a future dedicated API or additional consumers without rewriting the scoring rules.
