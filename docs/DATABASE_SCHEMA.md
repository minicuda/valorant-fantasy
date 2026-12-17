# VALORANT Fantasy — Database Schema

| Field | Value |
| --- | --- |
| Version | 1.0 (MVP design baseline) |
| Status | Proposed schema; migrations not yet implemented |
| Database | PostgreSQL on Supabase |
| Access | Drizzle ORM, server-side only |
| Related documents | [Product specification](./PRODUCT_SPEC.md), [Architecture](./ARCHITECTURE.md) |

## 1. Design goals and conventions

The database is the authoritative store for normalized esports data, contest state, eligibility, submitted lineups and fantasy scores. GRID is the upstream esports provider; the fantasy engine remains independent of database and provider details.

- Use internal UUIDs for entity identities and unique text GRID identifiers for provider-owned entities. GRID IDs are opaque strings, not integers. Never use nicknames as identity keys.
- Use `timestamptz` for instants and `date` for calendar dates. Group contests in an explicitly configured IANA competition timezone, not the browser timezone. The specific Pacific timezone is still an open product decision.
- Unless marked nullable (`?`), columns below are `NOT NULL`. `PK` means primary key, `FK` foreign key, `UQ` unique constraint, and `CK` check constraint. UUID entity IDs default to `gen_random_uuid()`; foreign keys do not. `created_at` defaults to `now()`; write paths explicitly maintain `updated_at`.
- Prefer restrictive foreign keys for historical entities. Cascade deletion only for owned, nonhistorical child records (for example, selections of an open lineup being deleted). Do not delete players or match results simply because they disappear from a provider response.
- Names and status flags from upstream data are not authorization or eligibility decisions. Validate and normalize all provider responses before persistence.
- All definitions below are a blueprint for Drizzle migrations, not a claim that these tables exist. Unsettled product policies are listed in Section 12.

## 2. Logical relationships

```mermaid
erDiagram
    TITLES ||--o{ TOURNAMENTS : contains
    TOURNAMENTS o|--o{ TOURNAMENTS : parent_of
    TITLES ||--o{ TEAMS : contains
    TITLES ||--o{ PLAYERS : contains
    TEAMS ||--o{ TEAM_ROSTERS : has
    PLAYERS ||--o{ TEAM_ROSTERS : belongs_to
    TOURNAMENTS ||--o{ MATCHES : schedules
    MATCHES ||--o{ MATCH_TEAMS : includes
    TEAMS ||--o{ MATCH_TEAMS : participates
    MATCHES ||--o{ MAPS : contains
    MAPS ||--o{ PLAYER_MAP_STATS : records
    PLAYERS ||--o{ PLAYER_MAP_STATS : performs
    AGENTS ||--o{ PLAYER_MAP_STATS : played_as
    TOURNAMENTS ||--o{ MATCHDAYS : groups
    SCORING_RULE_VERSIONS ||--o{ MATCHDAYS : governs
    MATCHDAYS ||--o{ MATCHDAY_MATCHES : includes
    MATCHES ||--o| MATCHDAY_MATCHES : assigned_to
    MATCHDAYS ||--o{ ELIGIBLE_PLAYERS : offers
    PLAYERS ||--o{ ELIGIBLE_PLAYERS : selected_from
    TEAMS ||--o{ ELIGIBLE_PLAYERS : represents
    PROFILES ||--o{ FANTASY_LINEUPS : submits
    MATCHDAYS ||--o{ FANTASY_LINEUPS : receives
    FANTASY_LINEUPS ||--|{ LINEUP_PLAYERS : contains
    ELIGIBLE_PLAYERS ||--o{ LINEUP_PLAYERS : selected_as
    MATCHDAYS ||--o{ PLAYER_SCORES : calculates
    PLAYERS ||--o{ PLAYER_SCORES : earns
    FANTASY_LINEUPS ||--o| LINEUP_SCORES : totals
    LINEUP_PLAYERS ||--o| LINEUP_PLAYER_SCORES : earns
    PLAYER_SCORES ||--o{ LINEUP_PLAYER_SCORES : supplies
    MATCHDAYS ||--o{ SCORING_RUNS : reconciles
```

The diagram is logical; composite keys and additional constraints are specified below. A finalized leaderboard is a derived query, not a separate source of truth.

## 3. Enumerations

| Type | Values |
| --- | --- |
| `agent_role` | `DUELIST`, `CONTROLLER`, `SENTINEL`, `INITIATOR` |
| `fantasy_role` | Agent roles plus `FLEX` |
| `match_status` | `SCHEDULED`, `LIVE`, `COMPLETED`, `CANCELLED`, `UNKNOWN` |
| `map_status` | `PENDING`, `LIVE`, `COMPLETED`, `INVALID` |
| `matchday_status` | `UPCOMING`, `OPEN`, `LOCKED`, `SCORING`, `FINALIZED`, `CANCELLED` |
| `eligibility_status` | `ELIGIBLE`, `INELIGIBLE` |
| `score_status` | `SCORED`, `DID_NOT_PLAY`, `PENDING` |
| `job_status` | `RUNNING`, `SUCCEEDED`, `FAILED` |
| `app_role` | `USER`, `ADMIN` |

These are internal normalized states, not GRID enum names. Unknown provider states must not be coerced into completed states. `FLEX` is a fantasy slot, never an actual agent role.

## 4. Esports entities

### 4.1 `titles`

| Column | Type | Constraints / purpose |
| --- | --- | --- |
| `id` | uuid | PK |
| `grid_id` | text | UQ |
| `name` | text | Display name |
| `created_at`, `updated_at` | timestamptz | Audit timestamps |

VALORANT has GRID title ID `6` in our validated response. A title table is retained for provider normalization; multi-game fantasy is not an MVP feature.

### 4.2 `tournaments`

| Column | Type | Constraints / purpose |
| --- | --- | --- |
| `id` | uuid | PK |
| `grid_id` | text | UQ |
| `title_id` | uuid | FK titles.id |
| `parent_id` | uuid? | FK tournaments.id; cannot reference itself |
| `name` | text | Provider display name |
| `region` | text? | Normalized region, e.g. PACIFIC |
| `competition_timezone` | text? | IANA timezone on canonical fantasy tournament |
| `start_date`, `end_date` | date? | CK end >= start when both known |
| `created_at`, `updated_at` | timestamptz | Audit timestamps |

Prevent hierarchy cycles and cross-title parents during ingestion. A match may belong to a provider child stage while a matchday belongs to the canonical fantasy tournament (e.g. a Kickoff or Stage 1 event). Do not aggregate multiple years into a single regional leaderboard. The canonical tournament assignment is explicit, verified and not inferred solely from name matching. Validate an assigned match's tournament lineage before adding it to a contest.

### 4.3 `teams` and `players`

| Table | Column | Type | Constraints / purpose |
| --- | --- | --- | --- |
| teams | `id` | uuid | PK |
| teams | `grid_id` | text | UQ |
| teams | `title_id` | uuid | FK titles.id |
| teams | `name` | text | Display name |
| teams | `logo_url` | text? | Provider reference, public use subject to permission |
| players | `id` | uuid | PK |
| players | `grid_id` | text | UQ |
| players | `title_id` | uuid | FK titles.id |
| players | `nickname` | text | Display name, not unique |
| Both | `created_at`, `updated_at` | timestamptz | Audit timestamps |

Do not store a player's current team as their only team association. Names can change, and similarly named or archived GRID identities must be reconciled explicitly. Preserve the original source identity and historical statistics; do not automatically merge records. An audited identity-mapping workflow may be added when verified provider corrections require it.

### 4.4 `team_rosters`

| Column | Type | Constraints / purpose |
| --- | --- | --- |
| `id` | uuid | PK |
| `team_id` | uuid | FK teams.id |
| `player_id` | uuid | FK players.id |
| `first_observed_at` | timestamptz | First provider observation |
| `last_observed_at` | timestamptz | Latest observation; CK >= first_observed_at |
| `ended_observed_at` | timestamptz? | Observation period ended; not official transfer date |

Proposed partial UQ `(team_id, player_id) WHERE ended_observed_at IS NULL`. An association records observed roster membership, not proof of an active starter or a confirmed historical contract. Close observation periods only after a complete, validated refresh. A missing record in a partial response must not terminate membership. Multiple team associations may exist pending reconciliation. Matchday eligibility is separate.

### 4.5 `matches`

| Column | Type | Constraints / purpose |
| --- | --- | --- |
| `id` | uuid | PK |
| `grid_id` | text | UQ; GRID series identifier |
| `tournament_id` | uuid | FK tournaments.id; source stage |
| `scheduled_start_at` | timestamptz? | Upstream schedule |
| `actual_start_at`, `actual_end_at` | timestamptz? | Actual event times, if available |
| `status` | match_status | Default UNKNOWN |
| `source_valid` | boolean? | Upstream validity, distinct from local completeness |
| `last_synced_at` | timestamptz? | Most recent accepted observation |
| `created_at`, `updated_at` | timestamptz | Audit timestamps |

Use `scheduled_start_at` and `actual_start_at` independently. An unknown actual start is not evidence that a match has not started. Do not infer an actual end from when our worker receives a finished response. Only validated state transitions update status; support audited correction rather than assuming a status is irrevocable.

### 4.6 `match_teams`

| Column | Type | Constraints / purpose |
| --- | --- | --- |
| `match_id` | uuid | FK matches.id; composite PK |
| `team_id` | uuid | FK teams.id; composite PK |

Validate that each supported professional match contains exactly two distinct teams before contest opening. Team order and results can be derived from map results; add provider-specific presentation fields only when needed.

### 4.7 `maps` and `map_teams`

| Table | Column | Type | Constraints / purpose |
| --- | --- | --- | --- |
| maps | `id` | uuid | PK |
| maps | `grid_id` | text | UQ; GRID game identifier |
| maps | `match_id` | uuid | FK matches.id |
| maps | `sequence_number` | integer | Positive; UQ (match_id, sequence_number) |
| maps | `name` | text? | Normalized map name |
| maps | `status` | map_status | Default PENDING |
| maps | `created_at`, `updated_at` | timestamptz | Audit timestamps |
| map_teams | `map_id` | uuid | FK maps.id; composite PK |
| map_teams | `team_id` | uuid | FK teams.id; composite PK |
| map_teams | `score` | integer? | Nonnegative when known |
| map_teams | `won` | boolean? | Nullable until authoritative |

Validate that map teams match the professional series teams. A completed, validated map must have a coherent result and complete statistics for scoring. Never include scheduled or unplayed maps in a player's denominator. The `map_teams` supporting table is a proposed addition to retain map results without duplicating team scores in player rows.

### 4.8 `agents`

| Column | Type | Constraints / purpose |
| --- | --- | --- |
| `id` | uuid | PK |
| `title_id` | uuid | FK titles.id |
| `provider_key` | text | Normalized GRID character key; UQ (title_id, provider_key) |
| `display_name` | text | Display name |
| `role` | agent_role | Verified mapping |
| `created_at`, `updated_at` | timestamptz | Audit timestamps |

Use a reviewed agent catalog. Unknown agent keys block affected final scoring and require mapping; do not assign a default role. Historical statistics retain the resolved role at ingestion, so a later catalog update does not silently change past scores. Correct that snapshot only through explicit reconciliation.

### 4.9 `player_map_stats`

| Column | Type | Constraints / purpose |
| --- | --- | --- |
| `map_id` | uuid | FK maps.id; composite PK |
| `player_id` | uuid | FK players.id; composite PK |
| `team_id` | uuid | Composite FK (map_id, team_id) to map_teams |
| `agent_id` | uuid? | FK agents.id; unresolved mapping allowed during ingestion |
| `source_agent_key` | text? | Observed provider character key |
| `played_role` | agent_role? | Resolved historical role snapshot |
| `kills`, `deaths` | integer? | Nonnegative when known |
| `kill_assists_given` | integer? | Nonnegative; provider field, semantics not yet confirmed |
| `is_validated` | boolean | Default false; local validation |
| `updated_at` | timestamptz | Last accepted update |

CK: if `is_validated` is true, all KDA fields, `agent_id` and `played_role` must be present. Validate role mapping and player/team/title consistency in ingestion. Do not convert missing statistics to zero. An absent row is not enough to conclude non-participation; use complete authoritative map coverage and verified matchday participation. Retain only permitted normalized data; raw GRID payloads remain local or restricted storage subject to usage terms.

## 5. Users and fantasy competitions

### 5.1 `profiles`

| Column | Type | Constraints / purpose |
| --- | --- | --- |
| `id` | uuid | PK, FK auth.users.id; supplied from Supabase Auth |
| `display_name` | text | Public nickname; length and content validated |
| `role` | app_role | Default USER; server-controlled |
| `created_at`, `updated_at` | timestamptz | Audit timestamps |

Only expose the intended public profile fields; never publish user email, auth metadata or internal administrative fields. Account deletion, anonymization and retention policies need agreement before release. Do not automatically cascade deletion of a user into finalized competition records without an explicit policy.

### 5.2 `scoring_rule_versions`

| Column | Type | Constraints / purpose |
| --- | --- | --- |
| `id` | uuid | PK |
| `version` | integer | UQ, positive |
| `kill_weight`, `assist_weight`, `death_weight` | integer | Signed weights; CK kill/assist >= 0, death <= 0 |
| `role_penalty_bps` | integer | CK 0..10000; 2500 = 25% |
| `approved_at` | timestamptz? | Null while proposed |
| `created_at` | timestamptz | Audit timestamp |

Initial weights `2, 1, -1` remain provisional. The engine uses map averaging and the agreed magnitude-based role penalty. Persist an immutable rule version once assigned to a contest; a new version is required for changes. A contest must have an approved rule before competitive opening. Do not silently switch an existing contest's rules.

### 5.3 `matchdays`

| Column | Type | Constraints / purpose |
| --- | --- | --- |
| `id` | uuid | PK |
| `tournament_id` | uuid | FK tournaments.id; canonical fantasy tournament |
| `contest_date` | date | UQ (tournament_id, contest_date) |
| `competition_timezone` | text | Snapshot of configured IANA timezone |
| `status` | matchday_status | Default UPCOMING |
| `scoring_rule_version_id` | uuid | FK scoring_rule_versions.id |
| `opens_at`, `locks_at` | timestamptz? | Enforceable configured deadline; CK opens_at < locks_at when both set |
| `locked_at`, `finalized_at` | timestamptz? | Actual application transitions |
| `max_players_per_team` | smallint | CK IN (2, 3) |
| `input_revision` | bigint | Default 0; increment on score-relevant changes |
| `published_run_id` | uuid? | FK to scoring_runs via (id, run_id) as described in Section 6 |
| `created_at`, `updated_at` | timestamptz | Audit timestamps |

One matchday per canonical tournament/calendar date is the proposed normal schedule model. Unusual rescheduling and repeated-team appearances need an explicit policy. Require verified eligibility, a legal lineup possibility, an approved scoring rule and configured deadlines before OPEN. The team cap is 3 for a single match, 2 for multiple matches; derive and verify from the included matches before opening, and do not silently change the cap on a locked contest.

### 5.4 `matchday_matches`

| Column | Type | Constraints / purpose |
| --- | --- | --- |
| `matchday_id` | uuid | FK matchdays.id; composite PK |
| `match_id` | uuid | FK matches.id; composite PK; UQ match_id |

The MVP assigns a professional match to at most one fantasy contest. Enforce tournament lineage and supported match format during contest preparation. Do not move a match after locking without an explicit cancellation/rescheduling policy and audit trail.

### 5.5 `eligible_players`

| Column | Type | Constraints / purpose |
| --- | --- | --- |
| `matchday_id` | uuid | FK matchdays.id; composite PK |
| `player_id` | uuid | FK players.id; composite PK |
| `team_id` | uuid | FK teams.id; matchday-specific team snapshot |
| `status` | eligibility_status | Default INELIGIBLE |
| `verified_at` | timestamptz? | Required for ELIGIBLE |
| `verified_by` | uuid? | FK profiles.id; null only for approved system process |
| `verification_source` | text? | Reference or note for verification, not public |
| `updated_at` | timestamptz | Audit timestamp |

A player has one team association per contest in the normal MVP model. Verify that the team participates in a contest match. Preserve eligibility rows referenced by lineups; a pre-lock removal changes the status instead of deleting the row. After locking, freeze player/team snapshots. Subsequent roster changes do not alter historical selections. The manual eligibility workflow and how to handle a previously submitted lineup invalidated before lock remain proposed/open.

### 5.6 `fantasy_lineups` and `lineup_players`

| Table | Column | Type | Constraints / purpose |
| --- | --- | --- | --- |
| fantasy_lineups | `id` | uuid | PK |
| fantasy_lineups | `user_id` | uuid | FK profiles.id |
| fantasy_lineups | `matchday_id` | uuid | FK matchdays.id; UQ (user_id, matchday_id); UQ (id, matchday_id) |
| fantasy_lineups | `submitted_at` | timestamptz | First complete submission |
| fantasy_lineups | `updated_at` | timestamptz | Latest valid replacement |
| lineup_players | `lineup_id` | uuid | Composite PK (lineup_id, assigned_role) |
| lineup_players | `matchday_id` | uuid | Composite FK (lineup_id, matchday_id) to fantasy_lineups |
| lineup_players | `assigned_role` | fantasy_role | Part of PK |
| lineup_players | `player_id` | uuid | UQ (lineup_id, player_id); composite FK (matchday_id, player_id) to eligible_players |

The composite foreign keys prevent selecting a player from another contest. The role PK prevents duplicate slots and the player uniqueness constraint prevents duplicate players. A transaction enforces exactly five selections, all currently eligible, and the per-team cap using the matchday-specific team snapshot. Drafts are client-side for MVP; the database stores complete submitted lineups only. No captain, reserve, budget or private-room columns are required.

A pre-lock eligibility update can make an existing submission invalid; the product policy for correction or exclusion is still open. Until resolved, do not publish a final score for an invalid submission. Do not silently replace its players.

## 6. Scoring and publication

The pure fantasy engine calculates from validated map records and the contest's immutable rule version. Persist base scores once per player and selection-specific deductions separately. Missing data is `PENDING`, not zero. A confirmed zero-map participant has status DID_NOT_PLAY and zero points without a role deduction.

### 6.1 Proposed numeric policy

Avoid JavaScript floating-point values as ranking keys. The proposed engine uses exact rational arithmetic (integer numerator and positive denominator) through KDA averaging, the percentage penalty and summation of all five selections. Use PostgreSQL `numeric` integer values for rational components; normalize/reduce fractions and use lossless string or bigint conversion at database boundaries. Display rounding to two decimals is separate.

For efficient SQL ranking, propose a canonical `numeric(30,12)` lineup total, rounded once from the exact lineup sum (half away from zero). Tournament totals sum these canonical lineup values. Base and selection score fractions remain unrounded for reproducibility. PostgreSQL `RANK()` compares canonical totals, never two-decimal display strings. This policy can collapse distinct exact values within the chosen precision and cumulative rounding can affect exact rational ties; it requires explicit approval under O07 before competitive use. If exact rational equality across tournaments is required, adopt exact aggregation/comparison instead. Add tests for mixed map counts, negative scores and tie behavior before choosing the final policy.

### 6.2 `scoring_runs`

| Column | Type | Constraints / purpose |
| --- | --- | --- |
| `id` | uuid | PK; UQ (matchday_id, id) |
| `matchday_id` | uuid | FK matchdays.id |
| `input_revision` | bigint | Captured matchday input revision |
| `scoring_rule_version_id` | uuid | FK scoring_rule_versions.id |
| `status` | job_status | RUNNING / SUCCEEDED / FAILED |
| `started_at`, `finished_at` | timestamptz / timestamptz? | Run timestamps |
| `failure_code` | text? | Sanitized diagnostic |

Use the run to correlate score outputs with an input revision. `matchdays` has composite FK `(id, published_run_id)` to `scoring_runs(matchday_id, id)`; create the FK after both tables exist. Only a successful run matching the intended revision/rule may be published. Keep run metadata for audit; the MVP score tables below hold the current published output, not every historical run's full input snapshot. Full historical reconstruction across provider corrections requires an approved retention/snapshot strategy (O09).

### 6.3 `player_scores`

| Column | Type | Constraints / purpose |
| --- | --- | --- |
| `matchday_id`, `player_id` | uuid | Composite PK; FKs matchdays.id and players.id |
| `run_id` | uuid | Composite FK (matchday_id, run_id) to scoring_runs |
| `status` | score_status | Explicit scoring state |
| `maps_played` | integer? | Nonnegative; nullable if unresolved |
| `total_kills`, `total_deaths`, `total_assists` | bigint? | Nonnegative; nullable if unresolved |
| `roles_played` | agent_role[] | Distinct observed roles; empty when none |
| `base_numerator`, `base_denominator` | numeric? | Integer values; denominator > 0 when present |
| `calculated_at` | timestamptz | Audit timestamp |

UQ `(matchday_id, player_id, run_id)` supports score lineage. For SCORED require a positive played-map count, complete validated KDA and role set, and non-null fraction. For DID_NOT_PLAY require zero maps, zero KDA, empty roles and fraction 0/1; for PENDING no final fraction. Enforce consistency with CHECK constraints plus engine validation. Only SCORED and DID_NOT_PLAY records may contribute to published totals. Do not interpret missing or invalid maps as non-participation.

### 6.4 `lineup_player_scores`

| Column | Type | Constraints / purpose |
| --- | --- | --- |
| `lineup_id`, `assigned_role` | uuid / fantasy_role | Composite PK and FK to lineup_players |
| `matchday_id`, `player_id` | uuid | Match selected player's context |
| `run_id` | uuid | Composite FK (matchday_id, player_id, run_id) to player_scores |
| `role_mismatch` | boolean | False for FLEX or confirmed non-participation |
| `deduction_numerator`, `deduction_denominator` | numeric | Nonnegative rational deduction; denominator > 0 |
| `final_numerator`, `final_denominator` | numeric | Signed rational points; denominator > 0 |
| `calculated_at` | timestamptz | Audit timestamp |

Add UQ `(lineup_id, assigned_role, matchday_id, player_id)` to `lineup_players` and a matching composite FK here to ensure the score references the exact saved selection, not merely the same slot. Check integer-valued fractions and `FLEX` implies no deduction. Engine validates exact deduction and final-score arithmetic.

### 6.5 `lineup_scores`

| Column | Type | Constraints / purpose |
| --- | --- | --- |
| `lineup_id` | uuid | PK |
| `matchday_id` | uuid | Composite FK (lineup_id, matchday_id) to fantasy_lineups |
| `run_id` | uuid | Composite FK (matchday_id, run_id) to scoring_runs |
| `total_numerator`, `total_denominator` | numeric | Exact sum; integer values; denominator > 0 |
| `total_score` | numeric(30,12) | Proposed canonical ranking value |
| `calculated_at` | timestamptz | Audit timestamp |

Only insert a published lineup score when all five selection results are resolved and from the same run. Validate exact sum and canonical rounding in the scoring service. Negative totals are allowed. The score tables are derived outputs and must never be written from the client.

### 6.6 Reconciliation and atomic publication

1. Capture a consistent snapshot of matchday inputs and revision, including rule version, locked lineups and validated map results. Compute via the fantasy engine outside a long-running write transaction.
2. In the publication transaction, lock the matchday row and recheck its revision, status, inputs and rule. Abort and retry if the input snapshot is stale.
3. Replace the derived output for the affected matchday atomically, deleting dependent selection and lineup scores before replacing base scores when necessary. Insert new base, selection and lineup scores with a common run ID. Mark the run successful and update `published_run_id`/finalized status in the same transaction.
4. A failed run must not partially publish results. Preserve the previous coherent publication where applicable; expose stale/correction status according to the still-open correction policy. Retry safely without adding duplicate points.

Every writer of score-relevant inputs must take the same contest lock and advance `input_revision` in its transaction; when a change affects multiple contests, acquire locks in stable ID order. A correction after finalization requires explicit authorization/audit and an approved reopen/republication policy. Do not sum scores from multiple runs or increment tournament totals on retries.

## 7. Lineup locking and transactional invariants

The product requires all selections to lock when the first professional match begins. Historical GRID observations show that matches can start before their scheduled time, and Open Access state is delayed. The schema therefore stores both the enforceable application deadline (`locks_at`) and the observed application transition (`locked_at`) separately from each professional match's actual start. The policy for setting that deadline and handling early starts is still open (O04). Do not imply that the database solves missing real-time information.

For every create, replace or delete operation:

1. Verify the Supabase session and derive the user ID on the server. Validate the request shape, including exactly one of each slot for submissions.
2. Start a transaction and acquire a row lock on the relevant `matchdays` record (`SELECT ... FOR UPDATE`). Use the same row-lock protocol for deadline changes, manual lock operations and eligibility updates.
3. After acquiring the lock, check the database wall clock (`clock_timestamp()`), current status and configured deadline. Reject mutations unless status is OPEN and `opens_at <= now < locks_at`. PostgreSQL `now()` is fixed at transaction start and should not be used as the sole deadline check after waiting on a lock.
4. Verify the five distinct selections against the current eligibility list, matchday team snapshots and cap. Create or replace the complete lineup atomically, or delete the user's lineup atomically. Do not accept partial saves. Increase the input revision on committed changes.
5. Perform the final deadline check immediately before accepting the mutation and commit promptly. The proposed acceptance boundary is this final check while holding the contest lock, not the browser request time. Define and test the precise policy for transactions spanning the deadline before launch.

A stale client countdown, cached page or queued request cannot authorize a write. The deadline must reject writes even if the scheduled job has not changed the status to LOCKED. Locking itself must be idempotent and monotonic; do not reopen a contest automatically when a provider reports a stale scheduled state.

The service transaction enforces cross-row rules that ordinary SQL CHECK constraints cannot enforce. Restrict all write access to approved server-side services; use database functions or deferred constraint triggers later if additional writers require stronger enforcement. The proposed contest-wide row lock favors correctness and simplicity over peak write throughput. Measure contention before optimizing.

## 8. Leaderboards

Do not create separate mutable leaderboard totals for MVP. Derive rankings from published lineup scores joined to their matchday and current `published_run_id`. The initial policy is finalized results only; provisional publishing remains open (O09).

Illustrative SQL for a matchday:

```sql
SELECT fl.user_id,
       ls.total_score,
       RANK() OVER (ORDER BY ls.total_score DESC) AS rank
FROM lineup_scores ls
JOIN fantasy_lineups fl ON fl.id = ls.lineup_id
JOIN matchdays md ON md.id = ls.matchday_id
WHERE md.id = $1
  AND md.status = 'FINALIZED'
  AND ls.run_id = md.published_run_id
ORDER BY rank, fl.user_id;
```

Illustrative SQL for a tournament:

```sql
WITH totals AS (
    SELECT fl.user_id, SUM(ls.total_score) AS total_score
    FROM lineup_scores ls
    JOIN fantasy_lineups fl ON fl.id = ls.lineup_id
    JOIN matchdays md ON md.id = ls.matchday_id
    WHERE md.tournament_id = $1
      AND md.status = 'FINALIZED'
      AND ls.run_id = md.published_run_id
    GROUP BY fl.user_id
)
SELECT user_id, total_score,
       RANK() OVER (ORDER BY total_score DESC) AS rank
FROM totals
ORDER BY rank, user_id;
```

A missed contest adds nothing to the sum (zero), rather than dividing by participation. Users without any finalized lineup in the tournament are omitted from this proposed ranking population. Negative scores remain negative. Equal canonical totals receive the same rank; the UUID orders ties for deterministic pagination without changing rank. Apply pagination after computing ranks. These queries depend on the proposed canonical precision in Section 6.1; revisit them if exact rational tournament ranking is selected.

## 9. Synchronization and administrative records

### 9.1 `sync_runs`

| Column | Type | Constraints / purpose |
| --- | --- | --- |
| `id` | uuid | PK |
| `job_type` | text | Schedule, roster, series-state, etc. |
| `resource_key` | text? | External resource identifier when applicable |
| `status` | job_status | Execution outcome |
| `started_at`, `finished_at` | timestamptz / timestamptz? | Run timestamps |
| `attempt` | integer | Positive, default 1 |
| `error_code`, `error_summary` | text? | Sanitized diagnostics; no credentials or raw payloads |

Use unique provider keys for idempotent upserts; do not create a new player, match or map on each poll. Serialize concurrent refreshes of the same resource (for example with a database advisory lock or a resource-specific job lease). An older response must not overwrite a newer authoritative result. Where upstream revision ordering is unavailable, serialize fetching and applying observations and reconcile suspicious regressions explicitly. Update matchday revision within the same transaction as changes to score-relevant normalized inputs.

### 9.2 `admin_audit_log`

| Column | Type | Constraints / purpose |
| --- | --- | --- |
| `id` | uuid | PK |
| `actor_id` | uuid? | FK profiles.id; null for approved system actor |
| `action` | text | e.g. VERIFY_ELIGIBILITY, LOCK_CONTEST, RECONCILE_SCORE |
| `entity_type`, `entity_id` | text / uuid | Affected entity reference; polymorphic audit context |
| `reason` | text | Required for manual overrides |
| `details` | jsonb | Minimal permitted change metadata; no secrets |
| `created_at` | timestamptz | Audit timestamp |

Append-only from normal runtime roles; administrative access is restricted. Retention and any score-input snapshots must comply with provider permissions and the eventual privacy policy. An audit event is not a substitute for an authorization check.

## 10. Indexes and access control

### 10.1 Initial secondary indexes

Primary and unique constraints create their own indexes. Avoid duplicates of those indexes. The following are proposed for expected query paths and foreign-key lookups; verify actual execution plans during implementation.

| Table | Index columns | Purpose |
| --- | --- | --- |
| tournaments | `(parent_id)`; `(title_id, region)` | Hierarchy and tournament discovery |
| teams, players | `(title_id)` | Title-scoped queries |
| team_rosters | `(player_id)` | Historical associations |
| matches | `(tournament_id, scheduled_start_at)`; `(status, scheduled_start_at)` | Schedule and worker polling |
| match_teams | `(team_id, match_id)` | Team match lookup |
| map_teams | `(team_id)` | Team results |
| player_map_stats | `(player_id, map_id)`; `(agent_id)` | Player histories and catalog reconciliation |
| matchdays | `(status, locks_at)`; `(scoring_rule_version_id)` | Deadline processing and rule lookup |
| eligible_players | `(matchday_id, status, team_id)`; `(player_id)` | Selection pool and historical player lookup |
| fantasy_lineups | `(matchday_id, id)` | Contest scoring |
| player_scores | `(player_id, matchday_id)` | Player score history |
| lineup_scores | `(matchday_id, run_id, total_score DESC)` | Published leaderboard lookup |
| scoring_runs | `(matchday_id, started_at DESC)` | Scoring audit history |
| sync_runs | `(job_type, started_at DESC)` | Operations diagnostics |
| admin_audit_log | `(entity_type, entity_id, created_at DESC)` | Administrative history |

Review all referencing foreign-key columns during migration development. Avoid prematurely adding materialized views or cache infrastructure. Use `EXPLAIN (ANALYZE, BUFFERS)` on representative test data when performance becomes measurable.

### 10.2 Security model

- Supabase Auth supplies authenticated user IDs; Drizzle uses a direct PostgreSQL connection and does not automatically inherit per-user Supabase RLS context.
- Keep application tables in a restricted schema (proposed `fantasy`) that is not exposed by the Supabase Data API. Explicitly revoke unnecessary access from anonymous/authenticated/public roles, including default privileges for future objects. Apply RLS and appropriate grants to any tables that are intentionally exposed in the future.
- Use separate database roles for migrations, the web runtime and the ingestion worker where feasible. Grant only the reads/writes each runtime needs. Restrict admin mutations to authorized server-side services; prevent users from editing their own application role.
- Verify ownership on every lineup mutation and return only approved public fields on leaderboards. Keep database and GRID credentials server-side. Never expose a privileged Supabase service credential to the browser.
- Establish account-deletion behavior, backup/restore procedure and retention policy before production. Test restore of both application data and auth/profile relationships.

## 11. Drizzle implementation and verification plan

Use one version-controlled migration history in `packages/database/` (not duplicated under `supabase/`). Proposed package layout:

```text
packages/database/
├── src/
│   ├── schema/
│   │   ├── enums.ts
│   │   ├── esports.ts
│   │   ├── users.ts
│   │   ├── competition.ts
│   │   ├── scoring.ts
│   │   ├── operations.ts
│   │   └── index.ts
│   ├── client.ts
│   └── index.ts
├── migrations/
├── drizzle.config.ts
├── package.json
└── tsconfig.json
```

Create enums and base entities first, then match/map records, profiles, scoring rule versions, matchdays, eligibility and lineups, score tables and operational records. Add the circular publication foreign key after both referenced tables exist. Review generated SQL before applying migrations. Custom SQL may be needed for grants, complex constraints and views. Use a controlled migration runner with suitable direct/pooled connections; do not run migrations automatically from every web or worker instance. Supabase manages `auth.users`; do not recreate or modify the authentication table in application migrations.

Minimum database integration tests (synthetic fixtures, disposable database, no GRID key):

| Test | Expected behavior |
| --- | --- |
| Initial migration and repeat deployment | Fresh schema applies; already applied migrations are not rerun |
| Provider ID duplicates | Same identity cannot be inserted twice |
| Player/team history | Later roster updates do not change locked eligibility snapshots |
| Cross-contest selection | Composite foreign keys reject unrelated matchday/player references |
| Duplicate player / slot / lineup | Unique constraints reject duplicates |
| Partial submission and cap violation | Transaction rejects and preserves previous valid lineup |
| Concurrent replacements | One complete lineup remains, never interleaved selections |
| Lock/write race | Deadline and row-lock protocol reject late mutations |
| Pre-lock eligibility update | No silent substitution; invalid submission follows approved policy |
| Missing/invalid stats vs zero maps | Unresolved data does not publish zero scores |
| Mixed map counts, role mismatch, negative scores | Scores match pure engine and approved precision |
| Repeated ingestion and score correction | No duplicates, double-counting or stale run publication |
| Failed scoring transaction | Previous coherent publication remains intact |
| Ties and missed matchdays | Shared ranks and cumulative totals follow product rules |
| User and runtime permissions | Unauthorized mutations and direct public access are rejected |

These tests are planned, not executed. Build the pure engine and synthetic fixture contracts first, then validate this schema with actual Drizzle migrations and PostgreSQL integration tests.

## 12. Open decisions and implementation boundaries

| Product reference | Unresolved dependency | Database implication |
| --- | --- | --- |
| O01, O02 | KDA weights and assist semantics | Versioned rule records; retain `kill_assists_given` without assuming all assists are equivalent |
| O03, O05 | Eligibility source and invalidated pre-lock submissions | Verified matchday snapshots; define whether affected submissions require editing or exclusion |
| O04 | Reliable lock mechanism and exact live delay | Deadline and actual-start fields are separate; agree safe enforcement before live contests |
| O06 | Exceptional schedules and cancellation | One contest per tournament/date and one assignment per match are normal-case proposals |
| O07 | Exact score equality and precision | Rational engine plus proposed 12-decimal ranking representation requires approval |
| O08 | Data access and redistribution rights | Restrict public fields and provider retention; keep captured responses out of Git |
| O09 | Provisional results and post-finalization corrections | Atomic current-run publication; full historical score revision retention remains undecided |
| O10 | Canonical timezone and opening policy | Configured tournament timezone and matchday deadline fields |
| Additional | Account deletion, privacy and operational retention | Decide identity anonymization and audit retention before competitive deployment |

This design adds map-team results, scoring-run metadata and explicit composite foreign keys to the earlier conceptual schema. The numeric representation, private schema name and operational retention model are proposed technical decisions, not finalized product requirements. No actual database objects, migrations or RLS policies have been created by this document.
