# VALORANT Fantasy — GRID Integration

| Field | Value |
| --- | --- |
| Version | 1.0 (MVP integration baseline) |
| Status | Historical API access validated; implementation and live validation pending |
| Provider | Riot Games Open Access powered by GRID |
| Initial competition | VCT Pacific |
| Evidence reviewed | Local validation responses and provider documentation, December 17, 2026 |
| Related documents | [Product specification](./PRODUCT_SPEC.md), [Architecture](./ARCHITECTURE.md), [Database schema](./DATABASE_SCHEMA.md) |

## 1. Purpose and scope

GRID is the selected primary esports data provider for the MVP. Its Central Data and Series State GraphQL APIs provide the metadata and historical map-level statistics needed for the fantasy game. No VLR.gg scraping dependency is required for the core implementation.

The integration will discover configured VCT Pacific tournaments, synchronize fixtures and team/player records, retrieve series snapshots, normalize map-level statistics and supply validated inputs to the fantasy engine. The web application reads our database, not GRID directly.

This document distinguishes three kinds of information:

- **Observed:** returned by authenticated requests executed locally during validation.
- **Documented:** described by GRID or Riot in public documentation; not necessarily exercised with our key.
- **Proposed:** implementation choices that still require code, testing or product approval.

Successful historical requests do not establish a live-data SLA, permission to redistribute data, coverage of every tournament or exact starting-roster availability. The project remains free-to-play, without wagering or monetary rewards.

## 2. API access and credentials

| API | Endpoint | Purpose |
| --- | --- | --- |
| Central Data | `https://api-op.grid.gg/central-data/graphql` | Titles, tournaments, schedules, teams and roster records |
| Series State | `https://api-op.grid.gg/live-data-feed/series-state/graphql` | Historical and live series snapshots, subject to access and delay |

Both endpoints were successfully exercised with the project's Open Access key. Requests use HTTP POST, JSON bodies and the `x-api-key` header. The MVP does not require Series Events, Stats Feed, File Download or Loopfeed access; those capabilities have not been tested with our key.

Store `GRID_API_KEY` in a server-side environment variable. Do not expose it through `NEXT_PUBLIC_*`, client-side JavaScript, Git history, query strings, logs, screenshots or fixture files. Only the worker (and explicitly invoked local smoke tests) needs the key. Use a deployment secret store in production. Rotate a key immediately if exposed.

### Local validation helper (zsh / bash)

From a local terminal, disable shell tracing before entering a secret. The following helper serializes GraphQL documents into valid JSON, avoiding the multiline JSON-string issue from the original experiments. It requires Python 3 and curl. The helper is proposed; the query documents in Section 3 were exercised in equivalent single-line JSON requests.

```bash
set +x
printf 'GRID API key: '
read -r -s GRID_API_KEY
printf '\n'
export GRID_API_KEY

mkdir -p fixtures/grid

# Arguments: API path, output filename. Read GraphQL from stdin.
grid_query() {
  local api_path="$1" output="$2"
  if [ -z "${GRID_API_KEY:-}" ]; then
    printf 'GRID_API_KEY is not set\n' >&2
    return 1
  fi
  # Enable pipefail in a subshell so failed requests fail the command.
  (
    set -o pipefail
    python3 -c 'import json,sys; print(json.dumps({"query":sys.stdin.read()}))' \
      | curl --silent --show-error --fail-with-body \
          --connect-timeout 10 --max-time 30 \
          -X POST "https://api-op.grid.gg/${api_path}" \
          -H "x-api-key: ${GRID_API_KEY}" \
          -H 'Content-Type: application/json' \
          --data-binary @- \
      | python3 -m json.tool | tee "fixtures/grid/${output}"
  )
}
```

The helper is for local inspection, not a production transport. `tee` can overwrite files even if the request fails; verify each output before using it as a fixture. A successful HTTP request can contain GraphQL errors; inspect the response envelope for errors and required data. The header passed to curl can be visible to other privileged local processes. Use a trusted development machine and unset the key when finished (`unset GRID_API_KEY`). Keep `fixtures/grid/` ignored by Git and do not publish captured data without applicable permission.

## 3. Validated GraphQL operations

Examples below use the helper above. Historical identifiers are validation inputs, not application-wide constants. Store the selected competition configuration separately and discover future tournament/series IDs. Production GraphQL requests should use validated variables rather than interpolating arbitrary input into documents.

### 3.1 Discover supported titles

```bash
grid_query central-data/graphql titles.json <<'GRAPHQL'
query Titles {
  titles { id name }
}
GRAPHQL
```

Observed: the response contained 69 title records, including VALORANT (ID `6`, provider display name `Valorant`). Title discovery establishes access to the metadata catalog, not entitlement to all gameplay data for those titles.

### 3.2 Discover tournaments by title

```bash
grid_query central-data/graphql tournaments.json <<'GRAPHQL'
query Tournaments {
  tournaments(first: 50, filter: { title: { id: { in: ["6"] } } }) {
    totalCount
    edges { node { id name } }
    pageInfo { endCursor hasNextPage }
  }
}
GRAPHQL
```

Observed: 1,973 matching tournament records; 50 on the first page, with additional pages available. The catalog includes historical, test and unrelated competitive events. Do not automatically expose every discovered event as a fantasy contest.

### 3.3 Narrow to Pacific tournaments

```bash
grid_query central-data/graphql pacific_tournaments.json <<'GRAPHQL'
query PacificTournaments {
  tournaments(
    first: 50
    filter: { title: { id: { in: ["6"] } }, name: { contains: "Pacific" } }
  ) {
    totalCount
    edges { node { id name startDate endDate } }
    pageInfo { endCursor hasNextPage }
  }
}
GRAPHQL
```

Observed: 100 matching records, 50 on the first page, with further pages available. Dates were absent from some nodes. The selected historical competition is VCT Pacific Kickoff 2025 (ID `775523`). Name matching is a discovery tool, not a durable identifier or proof of tournament hierarchy. Confirm parent/child relationships through authoritative metadata or explicit configuration; a dedicated hierarchy query has not yet been validated.

### 3.4 Retrieve series including child tournaments

```bash
grid_query central-data/graphql pacific_series.json <<'GRAPHQL'
query PacificSeries {
  allSeries(
    first: 50
    filter: { tournament: { id: { in: ["775523"] }, includeChildren: { equals: true } } }
    orderBy: StartTimeScheduled
  ) {
    totalCount
    edges {
      node {
        id
        startTimeScheduled
        teams { baseInfo { id name logoUrl } }
        tournament { id name }
      }
    }
    pageInfo { endCursor hasNextPage }
  }
}
GRAPHQL
```

Observed: all 22 series were returned, spanning 12 scheduled UTC dates and 12 distinct team IDs. The returned series belong to child stage `775525`. Use the configured parent competition for the cumulative fantasy leaderboard while preserving the source tournament/stage ID on each match.

Dates in the validation summary refer to UTC schedule dates. Production matchdays must use the approved competition timezone (O10), not UTC or a user's local timezone by default. Scheduled start is not the actual start and may change.

### 3.5 Retrieve team-associated player records

```bash
grid_query central-data/graphql complete_team_rosters.json <<'GRAPHQL'
query TeamRosters {
  paperRex: players(first: 50, filter: { teamIdFilter: { id: "917" } }) {
    totalCount
    edges { node { id nickname } }
    pageInfo { endCursor hasNextPage }
  }
  t1: players(first: 50, filter: { teamIdFilter: { id: "335" } }) {
    totalCount
    edges { node { id nickname } }
    pageInfo { endCursor hasNextPage }
  }
}
GRAPHQL
```

Observed: both teams returned 10 records and no additional pages, even after increasing the page size. The earlier unpaginated query returned the same records. Eight of ten player IDs in the January 2025 historical match appeared in these later roster responses. Some entries appear to represent staff, placeholders or archived identities. A historical player's ID differed from a later similarly named archived record; do not merge them on nickname alone.

The query is useful for discovering player records and observed team associations, not identifying the confirmed five starters for a specific match. GRID also documents this limitation. The proposed verified eligibility workflow is described in Section 6.

### 3.6 Retrieve series state and map-level statistics

```bash
grid_query live-data-feed/series-state/graphql prx_vs_t1.json <<'GRAPHQL'
query MatchStats {
  seriesState(id: "2749684") {
    id
    valid
    started
    startedAt
    finished
    games {
      id
      sequenceNumber
      map { name }
      started
      finished
      teams {
        id
        name
        score
        won
        players {
          id
          name
          kills
          deaths
          killAssistsGiven
          character { name }
        }
      }
    }
  }
}
GRAPHQL
```

The same operation succeeded with series ID `2749683` for the other match on the historical test day. Replace the ID and output filename to reproduce that request. Both responses contained completed maps, team scores, individual statistics and selected agents.

`killAssistsGiven` is the observed field name; whether it exactly matches the desired VALORANT scoreboard assist definition remains unresolved (O02). Do not use an unverified `assists` field or silently substitute zero.

The validated query does not request an actual end timestamp, series revision/version, provider publication timestamp or per-map start/end timestamps. Those fields and their semantics require separate schema validation before use. `finished` alone does not prove that results can never be corrected.

### 3.7 Pagination and query safety

Central Data connections use `edges`, `pageInfo.endCursor`, `pageInfo.hasNextPage` and, where requested, `totalCount`. For additional pages, pass the preceding cursor as `after` with the same filters/order; this follows GRID's documented pagination pattern but was not exercised in our local test sequence. The documented maximum page size is 50 for relevant connections; confirm limits in the authenticated schema for each operation.

- Treat cursors as opaque, preserve filtering/order, and continue until `hasNextPage` is false.
- Stop and surface an error if a page claims more results but provides no usable or advancing cursor.
- Deduplicate by external entity ID. A changing upstream catalog may make `totalCount` differ from a multi-page traversal; do not delete data on that basis.
- Apply a complete roster refresh only after all pages succeed. Never close associations based on a partial page or failed request.
- Use bounded date windows and explicit tournament IDs for routine synchronization rather than repeatedly downloading the entire catalog.

## 4. Historical validation evidence

The original authenticated response files are local evidence, not public repository fixtures. Recheck permission before sharing them. The summaries below record the scope of our validation, not guaranteed provider coverage.

| Local capture | Observed result |
| --- | --- |
| `titles.json` | 69 titles, VALORANT ID identified |
| `tournaments.json` | 1,973 matching tournament records, first page only |
| `pacific_tournaments.json` | 100 matching tournament records, first page only |
| `pacific_series.json` | 22 series, 12 UTC schedule dates, 12 teams, no further pages |
| `team_rosters.json` | 10 records per team, without pagination metadata |
| `complete_team_rosters.json` | 10 records per team, both connections exhausted |
| `prx_vs_t1.json` | Valid completed three-map series, 30 player-map records |
| `drx_vs_ns.json` | Valid completed three-map series, 30 player-map records |

The combined test matchday was January 20, 2025: DRX vs Nongshim RedForce and Paper Rex vs T1. Across the two captures there are four distinct teams, six completed maps, 20 distinct player IDs and 60 player-map records. Every captured player-map row contains KDA fields and an agent key. This supports historical matchday scoring; it does not validate a two-map series, substitutions, future fixtures or delayed live snapshots.

### Scheduled versus actual start

The first match's actual start was about 13 minutes 44 seconds earlier than its scheduled time. The second began about 1 hour 8 minutes after its scheduled time. The actual start field is useful for historical auditing, but its availability after the fact does not make it a safe real-time lock trigger. Section 8 covers the required operational safeguard.

## 5. Provider-to-domain mappings

Normalize provider responses inside `packages/grid-client/`; do not expose provider response shapes directly to the fantasy engine or browser. Internal entity UUIDs and database relationships are defined in DATABASE_SCHEMA.md. Preserve external IDs as opaque strings.

| GRID response path | Normalized destination / treatment |
| --- | --- |
| `titles[].id`, `.name` | `titles.grid_id`, `name` |
| `tournaments.edges[].node.id`, `.name` | `tournaments.grid_id`, `name` |
| Tournament `startDate`, `endDate` | Nullable calendar dates; not midnight UTC instants |
| `allSeries.edges[].node.id` | `matches.grid_id` |
| Series `startTimeScheduled` | `matches.scheduled_start_at` |
| Series `tournament.id` | Resolve source-stage FK; associate separately with configured fantasy competition |
| Series `teams[].baseInfo.id`, `.name`, `.logoUrl` | Resolve team identity and metadata; link in `match_teams` |
| `players.edges[].node.id`, `.nickname` | `players.grid_id`, nickname; observed `team_rosters` association |
| `seriesState.id`, `.valid` | Resolve match and record upstream validity; not local completeness |
| `seriesState.started`, `.startedAt`, `.finished` | Derive match status; actual start when present |
| `games[].id`, `.sequenceNumber`, `.map.name` | `maps.grid_id`, `sequence_number`, `name` |
| Game `started`, `finished` | Normalize map status; exclude unplayed maps from scoring |
| Game `teams[].id`, `.score`, `.won` | Resolve `map_teams` and result |
| Game team `players[].id`, `.name` | Resolve player; historical display name may differ from current metadata |
| Player `kills`, `deaths` | `player_map_stats.kills`, `deaths` |
| Player `killAssistsGiven` | `player_map_stats.kill_assists_given`; resolve semantics before using as scoring assists |
| Player `character.name` | `source_agent_key`; resolve `agent_id` and snapshot `played_role` from reviewed catalog |

The following is a **synthetic internal contract sketch**, not an actual GRID response or finalized TypeScript API:

```typescript
type NormalizedPlayerMapStats = {
  externalMatchId: string;
  externalMapId: string;
  externalTeamId: string;
  externalPlayerId: string;
  agentKey: string | null;
  kills: number | null;
  deaths: number | null;
  killAssistsGiven: number | null;
};
```

Normalize missing/unknown values explicitly. A score-ready contract should require validated nonnegative integer counts, a resolved role and approved assist semantics. The engine accepts its own domain types, independent of this provider adapter.

### Agent mapping

Maintain a reviewed agent catalog keyed by the provider character name, with explicit aliases where necessary. For example, `raze` maps to Duelist, `omen` to Controller, `deadlock` to Sentinel and `tejo` to Initiator. Use case normalization carefully; do not strip punctuation indiscriminately (e.g. `kay/o`). Persist the resolved role on historical statistics. Flex is a fantasy slot, not an agent role.

Unknown agents, missing characters or conflicting aliases block affected score publication until reconciled. Do not infer an actual role from a player's primary role, team composition or past matches. Review the catalog when agents are introduced or changed.

## 6. Identity and pre-match eligibility

Roster membership observed through Central Data is not sufficient to determine which players will start a match. Team and player metadata can change after a historical match, including display names and identity records.

Proposed MVP workflow (O03, O05):

1. Synchronize participating teams and all available player records before a contest opens.
2. Reconcile records by external ID. Flag ambiguous, archived or duplicate-looking identities for review rather than automatically merging or deleting them.
3. An authorized operator verifies the intended active player pool against an appropriate roster source and records eligible player/team pairs in `eligible_players` for the matchday.
4. Publish the verified pool only after confirming that a valid five-slot lineup is possible under the team cap. Keep eligibility changes audited.
5. Handle changes before lock according to the approved invalidated-lineup policy; after lock, preserve submitted selections. Confirmed zero-map participants score zero; absent or incomplete provider statistics are not proof of non-participation.

A database-backed operator workflow is sufficient initially; a dedicated admin UI can be added later. The exact roster source, verification cadence, manual staffing requirements and handling of already-submitted invalidated lineups still need approval. Do not assume a historical or current roster query can provide upcoming starters automatically.

## 7. Worker and synchronization design

```mermaid
flowchart LR
    G[GRID APIs] --> C[GRID client]
    C --> V[Validate and normalize]
    V --> W[Worker orchestration]
    W --> D[(PostgreSQL)]
    D --> E[Fantasy engine]
    E --> P[Atomic score publication]
    P --> D
    D --> A[Next.js services]
    A --> U[User interfaces]
    V --> Q[Sanitized failure diagnostics]
```

The diagram describes logical data flow, not separate deployed microservices. The worker calls the client, database package and pure engine in-process. No network requests to GRID should be made inside a database write transaction.

### Job responsibilities and proposed initial cadence

| Job | Proposed frequency | Notes |
| --- | --- | --- |
| Configured tournament discovery | Daily or manual | Operator confirms scope; no automatic contests from arbitrary names |
| Upcoming series sync | Every 15 minutes; manual refresh available | Use bounded windows, update scheduled times, detect schedule changes |
| Team/player refresh | Daily and before contest opening | Fetch complete connections; operator verifies eligible pool separately |
| Candidate/live series polling | Every 30 seconds per selected active series | Configurable; delayed state is not authoritative for locking |
| Completed series reconciliation | Initial completion, then bounded rechecks | Validate completeness; recheck after correction window is approved |
| Scoring | On validated score-relevant input changes | Recompute affected contest idempotently; publication rules O09 |

These are proposed intervals, not GRID delivery guarantees. Polling 30 seconds apart cannot eliminate an upstream multi-minute delay. Start observing candidate series before their scheduled time to detect early starts, but do not rely on this for enforcing the deadline. Choose candidate windows and reconciliation intervals based on observed behavior, quotas and approved operational policy.

### Rate limits

GRID's published Open Access limits (checked December 17, 2026):

| API / scope | Requests per minute |
| --- | ---: |
| Central Data | 20 |
| Series State, aggregate | 180 |
| Series State, per series | 6 |

These are documented limits, not measured quotas for the project's key. A 30-second polling interval uses approximately two requests per minute per series, or four total for two concurrently polled series, excluding retries and other jobs. Reserve capacity for discovery and reconciliation. Apply a shared limiter per credential/API plus a per-series limiter; the worker must account for all concurrent jobs and retries. Do not use parallel credentials to bypass restrictions. Start below the ceilings and verify actual limits/headers with normal usage, not deliberate overload.

### Error handling and recovery

| Condition | Proposed action |
| --- | --- |
| HTTP 401/403 or GraphQL authorization error | Stop affected job, sanitize log, alert operator; verify credentials/access |
| HTTP 429 | Honor `Retry-After` if present, otherwise bounded exponential backoff with jitter; count retries against limits |
| Timeout, connection failure, HTTP 5xx | Bounded retry with jitter; retain last accepted state and mark stale |
| Other non-retryable 4xx or query/schema error | Stop automatic retries; inspect operation and schema |
| HTTP success with GraphQL `errors` or missing data | Treat affected resource as incomplete; do not publish partial results as authoritative |
| `valid: false`, null series, missing map/player fields | Flag for reconciliation; do not award zero or penalties merely because data is missing |
| Unknown agent or conflicting identity | Quarantine affected input and require reconciliation |
| Contradictory or regressing snapshot | Retain last accepted result, investigate and apply only an authorized correction |

Use request timeouts, bounded retry attempts, an overall job time budget and sanitized structured logs. Track last successful sync and observation time separately from game timestamps. No raw payload or secret should appear in ordinary logs. Store job attempts and outcomes in `sync_runs`.

### Idempotency and consistency

Use unique provider keys and transactional upserts; never insert a new match or player on every poll. Serialize refreshes of the same resource (job lease or equivalent single-worker guarantee). No upstream monotonic revision field was validated in our query, so avoid assuming response arrival order determines truth. Serialize fetch/apply per series and investigate suspicious regressions rather than blindly overwriting completed data.

Score-relevant changes must advance the affected matchday `input_revision` in the same database transaction, using the common contest lock protocol described in DATABASE_SCHEMA.md. Calculate scores from a consistent input snapshot, then publish atomically only if the revision and rule version are still current. Retries replace affected results; they must never increment leaderboard totals twice. Finalized corrections require the approved audit/republication policy (O09).

## 8. Lineup locking and data freshness

The agreed product rule is that all selections lock when the first actual match of the matchday starts. Historical evidence establishes that matches can begin before schedule, and GRID confirms Open Access data is delayed. Riot's November 2026 LoL announcement describes a five-minute delay for live series data; this is useful context, not an independently measured VALORANT delay for our key. Do not hardcode five minutes as a validated guarantee.

A delayed `started` flag cannot prevent users from reacting to real gameplay. A scheduled deadline can also be too late. Neither polling frequency nor transactional correctness solves this information gap.

Before live contests open, approve one of the following operational policies or a combination (O04): an authorized timely start signal, an explicitly communicated conservative pre-match deadline, or an operator-controlled lock with a reliable fallback deadline. Any early-deadline policy changes the current product rule and requires approval. Even a fixed buffer is not a guarantee against unusually early matches; use a fail-closed procedure if schedule or operator status is uncertain.

Record scheduled start, actual start (when observed), enforced deadline and actual database lock separately. Every lineup mutation must use the server-authoritative transaction described in the schema. Never reopen a contest automatically just because delayed data still reports `started: false`. A browser countdown is informational only. Historical actual starts can support auditing, not retroactively prevent submissions.

### Live validation procedure (pending)

During a future authorized VCT Pacific match, record the observed scheduled start, an independent trustworthy actual-start reference, local UTC observation time for each successful poll, the first returned `started: true`, `startedAt`, first available map statistics and final completion. Compare observation times with the event timestamps, accounting for polling interval and clock skew. Repeat across several matches. Do not claim exact provider-only latency from a single polling observation. Confirm the applicable delay with GRID's documentation/community and document the results. Avoid logging raw payloads or keys.

## 9. Scoring handoff and validation gates

GRID statistics are inputs, not fantasy scores. The fantasy engine owns KDA weights, averaging, role mismatch and ranking. The agreed rules remain in PRODUCT_SPEC.md, including the 25% mismatch deduction and Flex exemption. KDA weights (+2 kill, +1 assist, -1 death) remain proposed. Do not finalize competitive scores until O01 and O02 are resolved.

Before passing a matchday to final scoring:

- Confirm its required series and all completed maps are present, locally validated and coherent; a provider `valid: true` flag alone is insufficient.
- Verify unique map/player pairs, participating teams, sequence numbers, nonnegative integer statistics and resolved agents/roles. Check map results for supported match formats without assuming all series last three maps.
- Distinguish unplayed games, missing data, partial participation and confirmed non-participation. Use actual played maps for each player's denominator; never divide by scheduled maps or silently skip missing completed map statistics.
- Use the locked eligibility/lineup snapshot and rule version. Compute player base scores once, apply selection-specific penalties and publish a consistent scoring run atomically.
- Keep provisional standings unpublished until the product approves a policy for displaying them; record stale or incomplete status rather than claiming finality.

A synthetic example: a player records map scores 12 and 36, giving an average of 24. If they never played their assigned non-Flex role, the final score is 18; Flex or a role played on either map receives 24. Negative base scores use the agreed magnitude-based deduction, not multiplication by 0.75. See the product specification for the full formula and the database schema for the proposed precision policy.

## 10. Testing and observability

Create deterministic synthetic fixtures for the provider adapter and engine; ordinary CI must run without GRID credentials or live network access. Captured responses can be used for authorized local validation only. Do not copy the raw historical files into public test fixtures.

| Test | Expected behavior |
| --- | --- |
| Titles and tournament filters | Correct entity IDs; missing optional dates handled |
| Multi-page connections and cursor failures | Complete deduplicated traversal; no destructive partial refresh |
| Schedule changes and child stages | Preserve series IDs and source stage; correct contest association after policy decision |
| Roster aliases and archived identities | Preserve opaque IDs; no automatic eligibility or nickname-based merges |
| Two-map vs three-map series | Average comparable per-map performance correctly |
| Substitutions and zero-map participants | Count actual played maps; zero only for confirmed non-participation |
| Missing assist or unknown agent | Block affected final score; do not manufacture values |
| GraphQL partial errors, invalid states, throttling | Bounded recovery; preserve last accepted data; report staleness |
| Duplicate and out-of-order snapshots | Idempotent upsert; no score inflation or unauthorized regression |
| Concurrent scoring and correction | Stale input revision rejected; one coherent publication |
| Early start and delayed status | Enforced deadline cannot be bypassed; verify approved lock policy |

Capture operational metrics: request counts by API and series, HTTP/GraphQL error counts, retries, quota throttling, duration, last accepted sync, stale resources, unresolved identities/agent keys, completeness failures and scoring-run outcomes. Do not expose provider secrets, full headers or raw responses in metrics. Define alert thresholds after measuring baseline behavior; no uptime/latency objective is established yet.

## 11. Data permissions and repository hygiene

The Open Access programme permits eligible community and early-stage projects and excludes betting/gambling. The project declaration is free-to-play and points-only. Programme marketing and a working key do not independently establish rights to publicly redistribute raw responses, team logos, agent assets or all derived statistics.

Before beta/public launch, verify the current accepted terms for this account and use case, including display, attribution, retention, caching, redistribution and any commercial restrictions. Confirm whether the intended fantasy product falls within permitted use. Do not infer that a separate data API's software license grants rights to upstream data. Keep the same secret and data hygiene regardless of repository visibility.

- Keep `fixtures/grid/` ignored, with all captured JSON responses stored there or outside the repository.
- Publish original source code, query documents and synthetic examples rather than raw API data; review data-derived documentation/asset usage before changing repository visibility.
- Store only the normalized data needed for the product, subject to agreed retention and display permissions. Define raw-payload retention and access before enabling any production capture.
- Keep user account data separate from provider data. Do not send fantasy-user identity or lineup information to GRID.

## 12. Validation status and remaining decisions

| Capability | Status | Next action |
| --- | --- | --- |
| Central Data authentication and title discovery | Observed success | Implement typed client and tests |
| Pacific tournament and schedule discovery | Observed success | Validate pagination and future season coverage |
| Team/player record lookup | Observed success, limited roster semantics | Agree verified eligibility process (O03/O05) |
| Historical map KDA and agents | Observed success for two three-map series | Confirm assist semantics (O02); test additional match shapes |
| Historical actual start and completion | Observed success | Validate live status and actual delay (O04) |
| Rate limits | Documented | Enforce conservative quotas, verify account-specific behavior |
| Agent catalog | Proposed | Review supported keys, roles and update workflow |
| Score configuration and precision | Pending approval | O01/O07; synthetic tests before implementation |
| Contest lock, timezone and scheduling exceptions | Pending approval | O04/O06/O10 before opening live contests |
| Final score corrections and publication | Proposed | O09; implement atomic revision checks |
| Public data display and redistribution | Unverified | O08; confirm accepted terms and permissions |

These open decisions do not prevent implementing the pure fantasy engine with synthetic inputs. They do prevent treating live competitive scoring, eligibility and locking as production-ready. No GRID client, worker, migration or automated integration test has been implemented by creating this document.

## 13. References

Public references reviewed December 17, 2026. Authenticated local captures listed in Section 4 are the basis for observed response shapes; the API documentation is the basis for documented limits and provider behavior. Older generic Open Access documentation may not reflect every entitlement of the Riot-specific programme.

- [Riot Games Open Access powered by GRID](https://grid.gg/riot-open-access/) — programme scope, eligibility, delay and restrictions.
- [GRID developer documentation](https://docs.grid.gg/) — schema and developer resources; inspect authenticated schema when implementing additional fields.
- [Open Access Quick Start](https://grid.helpjuice.com/client-help/open-access-quickstart) — endpoints and basic query patterns.
- [Central Data API guide](https://grid.helpjuice.com/how-do-i-use-the-central-data-api?kb_language=en_US) — metadata lookup.
- [Series State API guide](https://grid.helpjuice.com/3619413) — match state queries.
- [GraphQL pagination](https://grid.helpjuice.com/how-pagination-works-in-graphql) — cursor traversal.
- [Team player lookup](https://grid.helpjuice.com/how-can-i-get-players-of-a-team) — roster filter.
- [Starting lineups limitation](https://grid.helpjuice.com/en_US/client-help/do-you-have-lineups-available-for-a-series) — roster versus match lineup.
- [Product rate limits](https://grid.helpjuice.com/en_US/client-help/rate-limits-for-products) — Open Access quotas.
- [Riot LoL Esports Open Access announcement](https://lolesports.com/en-GB/news/build-with-official-league-of-legends-esports-data) — five-minute delay context for LoL; not VALORANT-specific measured evidence.

