# VALORANT Fantasy — Product Specification

| Field | Value |
| --- | --- |
| Version | 1.0 (MVP baseline) |
| Status | Core rules agreed; open decisions listed in Section 9 |
| Initial competition | VCT Pacific |
| Product model | Free-to-play, points-based community fantasy |
| Primary data provider | GRID Open Access |

## 1. Product overview

VALORANT Fantasy is an independent community application in which fans select five professional VALORANT players for a matchday and earn fantasy points from their real-world performances. Users compete on global matchday and tournament leaderboards.

The product rewards knowledge of player performance, agent compositions and role flexibility. It does not involve entry fees, betting, wagering or monetary rewards.

The MVP focuses on VCT Pacific. Support for other VCT regions is a future expansion, not a launch requirement.

## 2. MVP scope

### In scope

- User authentication and a basic user profile.
- Tournament and matchday discovery, with participating teams and eligible players.
- A five-slot fantasy lineup builder with server-side validation.
- One lineup per user per matchday, editable before locking.
- Matchday locking, scoring and finalization.
- Map-averaged KDA scoring and role-mismatch penalties.
- Global matchday and cumulative tournament leaderboards.
- Official GRID data ingestion and a mechanism for verifying player eligibility.

### Out of scope

- Private rooms, invite codes and friend-only competitions.
- Exclusive drafts, auctions, player prices and credit budgets.
- Captain or vice-captain multipliers.
- Backup players and automatic player substitutions.
- Season-wide leaderboards and best-X-matchday scoring.
- Role-specific scoring weights, round normalization and advanced event bonuses.
- Paid contests, wagering and monetary rewards.

## 3. Matchday and player eligibility

### R01 — Contest format

Each matchday in a supported tournament is a separate global fantasy contest. A matchday may include one or multiple professional matches. Matchdays belonging to child stages of the same fantasy tournament contribute to that tournament's leaderboard.

### R02 — Eligible player pool

The intended player pool consists of the professional players expected to start in matches scheduled for that matchday. With two matches involving four distinct teams and five starters per team, the expected pool contains 20 players; with one match, it contains 10.

GRID roster responses are not confirmed match-specific starting lineups and can include non-playing records. A verified matchday eligibility list is therefore required. The operational mechanism is not finalized; a manually maintained list is the proposed MVP approach.

Eligibility must preserve the player's professional team for that matchday rather than depend on their current team after a later transfer.

### R03 — Lineup size and uniqueness

A submitted lineup contains exactly five distinct eligible professional players. The same player cannot occupy multiple slots within one lineup.

### R04 — Role slots

Each lineup contains exactly one selection in each slot:

| Slot | Required |
| --- | --- |
| Duelist | Yes |
| Controller | Yes |
| Sentinel | Yes |
| Initiator | Yes |
| Flex | Yes |

Players may be assigned to any slot regardless of their historical or primary role. Role matching is evaluated after the matchday using actual agents played, not a player's reputation or preferred role.

### R05 — Flex slot

Any eligible player can occupy Flex, subject to player uniqueness and professional team limits. Flex never incurs a role-mismatch penalty.

### R06 — Professional team limits

| Matchday format | Maximum selected players from one professional team |
| --- | ---: |
| One match | 3 |
| Multiple matches | 2 |

The multi-match cap is intended to apply across all participating teams, including matchdays with more than two matches. Unusual schedules that make a legal lineup impossible require a contest-management policy (see Section 9).

### R07 — No player budget

There are no player prices, credits, salary caps or budget restrictions. All eligible players are equally accessible, subject to the lineup rules.

### R08 — Open player selection

Multiple users may select the same professional player or identical lineups. Selecting a player does not remove them from the shared player pool.

### R09 — One lineup per user

A user may submit at most one lineup per matchday. They may create, edit or delete that lineup before locking. Only complete, valid submissions participate in scoring and rankings.

### R10 — Matchday locking

All selections for a matchday lock together when the first professional match begins. Players in later matches do not remain editable. After the lock, users cannot create, edit or delete their lineup.

This is the intended product rule, not a validated locking mechanism. GRID Open Access is delayed, and historical data includes matches that started earlier than scheduled. A reliable operational deadline or manual locking mechanism must be agreed before competitive launch. A delayed match-state update alone is insufficient to enforce this rule.

### R11 — Substitutions and non-participation

Announced pre-lock lineup changes should update the eligible player pool. After locking, fantasy selections are not automatically replaced, and there are no reserve players.

- A selected professional player who actually plays zero maps earns zero points.
- A player who participates in only some maps is scored using only the maps they play.
- Missing or invalid provider data is not evidence that a player played zero maps; unresolved statistics must be reconciled before finalization.

The treatment of an already-submitted lineup when a pre-lock player becomes ineligible is an open decision.

## 4. Scoring rules

### R12 — Universal KDA scoring

Kills, deaths and assists are the only inputs to base fantasy points. Every professional player uses the same scoring formula, irrespective of role, agent, team result or assigned fantasy slot.

The proposed weights below were used during historical API validation but have not been explicitly finalized:

| Statistic | Proposed points |
| --- | ---: |
| Kill | +2 |
| Assist | +1 |
| Death | -1 |

Proposed map score:

```text
mapScore = 2 * kills + assists - deaths
```

GRID exposes `killAssistsGiven`. Its exact semantics must be confirmed before treating it as the product's canonical assist statistic. Historical scoring examples in this document use that field provisionally.

### R13 — Average per map

A player's base score is the arithmetic mean of their map scores across all maps they actually play during the matchday.

```text
baseScore = sum(mapScores) / mapsPlayed
```

A confirmed non-participating player receives zero rather than dividing by zero. Do not divide by the scheduled maximum maps or the number of maps played by the team if the selected player did not participate in all of them.

Example: a player scoring 40 and 50 in two maps has a base score of 45; a player scoring 35, 40 and 45 in three maps has a base score of 40. The first player ranks higher despite earning fewer cumulative map points.

There is no round-duration normalization. Longer maps may still influence points; this is an accepted MVP trade-off.

### R14 — Role-mismatch penalty

Determine the set of roles played by the selected player across the matchday from the actual agent on each played map.

For a non-Flex slot, apply a single 25% deduction to the magnitude of the average base score if the assigned role was not played on any map. If the assigned role was played on at least one map, do not apply a penalty, even if other maps used different roles.

```text
roleMismatch = assignedRole != FLEX
               AND assignedRole not in rolesPlayed

finalPlayerScore = baseScore - (roleMismatch ? abs(baseScore) * 0.25 : 0)
```

The magnitude-based deduction ensures a penalty cannot improve a negative score. A zero base score remains zero.

| Base score | Role mismatch | Final score |
| ---: | --- | ---: |
| 60 | No | 60 |
| 60 | Yes | 45 |
| -20 | No | -20 |
| -20 | Yes | -25 |
| 0 | Yes | 0 |

Apply the penalty once after map averaging, not once per mismatched map. Unknown agent data must not be silently interpreted as a role mismatch.

### R15 — Total lineup score

The lineup score is the sum of the five final player scores, including any applicable role penalties.

```text
lineupScore = sum(finalPlayerScores)
```

No captain, vice-captain, role-specific bonuses or other multipliers apply.

Retain calculation precision until presentation. Displaying two decimal places is the proposed presentation convention; rankings must not be based on prematurely rounded player scores. The exact numeric representation and tie precision must be defined during implementation.

## 5. Competition and leaderboards

### R16 — Matchday leaderboard

Every valid submitted lineup participates in the global leaderboard for its matchday. Users are ranked by total fantasy lineup score in descending order. Each matchday is a separate contest.

### R17 — Tournament leaderboard

A user's tournament score is the sum of their matchday lineup scores for that tournament. Missed matchdays contribute zero points. Users joining mid-tournament may participate immediately in subsequent matchday contests. There is no averaging by participation count or season-wide leaderboard in the MVP.

The existing scoring rules permit negative scores, so a missed matchday can be better than a negative-scoring submitted lineup. This is a consequence of the agreed rules, not a separate penalty or score floor.

### R18 — Shared ranks

Equal scores receive equal ranks. Use standard competition ranking, with the next rank skipping the positions occupied by the tie (for example: 1, 1, 3, 4, 4, 6). No submission-time, kills-based or other tiebreaker determines the rank.

Apply the same ranking policy to matchday and tournament leaderboards.

## 6. User journeys and acceptance criteria

| Journey | Acceptance criteria |
| --- | --- |
| Browse matchday | User can see tournament, participating teams, scheduled matches, contest availability and eligible players. |
| Build lineup | User can choose one player per role slot; duplicate players and team-cap violations are rejected on submission. Off-role selections are allowed. |
| Submit lineup | An authenticated user can save one complete, valid lineup for an open matchday. A second submission updates that lineup rather than creating another. |
| Edit or delete | Changes are permitted before the lock and rejected after it, including requests sent directly to the server. |
| View score | User can see the five selections, assigned roles, base points, role deductions and total score once results are available. |
| View rankings | User can view matchday and tournament standings with shared ranks. |
| Handle substitution | A locked lineup is preserved; confirmed non-participation yields zero, while missing statistics remain unresolved. |

Server-side validation is authoritative. A client-side validation check or countdown is not sufficient to enforce eligibility, uniqueness or locking.

## 7. Historical worked example

In Paper Rex vs T1 on January 20, 2025 (GRID series `2749684`), f0rsakeN played Deadlock (Sentinel), Tejo (Initiator) and Skye (Initiator).

Using the provisional KDA weights, his three map scores were 12, 43 and 13. His base score was `68 / 3 = 22.666...`.

| Assigned slot | Role mismatch | Displayed final points |
| --- | --- | ---: |
| Duelist | Yes | 17.00 |
| Controller | Yes | 17.00 |
| Sentinel | No | 22.67 |
| Initiator | No | 22.67 |
| Flex | No | 22.67 |

This example demonstrates averaging, multiple-role eligibility and the single post-average penalty. The original API response is a local validation fixture; do not commit raw GRID data without confirming redistribution rights. Use synthetic equivalents in repository tests where appropriate.

## 8. Data dependencies and operational requirements

Historical authenticated GRID requests have verified tournament discovery, match schedules, team and player identifiers, map-level kills and deaths, assist-field availability, agent selections and completed-match status with actual start timestamps.

The application must distinguish scheduled start times from actual start times, distinguish confirmed non-participation from missing statistics, and avoid publishing finalized rankings until the required results are valid. Corrections from the provider should be capable of triggering deterministic recalculation without double-counting scores.

Data access credentials must remain server-side. Only publish provider data and assets within the applicable usage permissions. The application is independent and must not imply Riot Games endorsement.

## 9. Open decisions and MVP launch blockers

| ID | Decision or dependency | Status / proposed approach |
| --- | --- | --- |
| O01 | Exact KDA weights | Proposed +2 kill, +1 assist, -1 death; explicit confirmation required. |
| O02 | Assist semantics | Confirm GRID `killAssistsGiven` definition and suitability. |
| O03 | Starting roster eligibility | Proposed verified matchday lists maintained by an admin; determine source and operational workflow. |
| O04 | Lineup lock enforcement | Confirm live-data delay and define a safe deadline/manual-lock mechanism; do not rely solely on delayed status. |
| O05 | Pre-lock eligibility changes | Decide how existing lineups with newly ineligible players must be corrected before locking. |
| O06 | Contest scheduling exceptions | Define cancellation, rescheduling, repeated team appearances and schedules with no possible valid lineup. |
| O07 | Numerical precision | Define canonical calculation precision and equality for ranking; two-decimal display proposed. |
| O08 | Provider permissions | Confirm permitted production/public display and redistribution under the applicable GRID terms. |
| O09 | Score publication lifecycle | Define whether provisional scores/ranks are shown, correction handling and finalization policy. |
| O10 | Matchday time zone and opening | Define a canonical competition time zone and selection-opening policy. |

O01–O04 are particularly important for the core scoring and contest flow. The remaining decisions should be resolved before implementing the affected functionality or launching the MVP. Do not treat proposed approaches as already approved requirements.

## 10. Definition of MVP readiness

The MVP is ready for a controlled beta when a user can discover an eligible VCT Pacific matchday, submit a legal lineup, be prevented from changing it after the enforced lock, receive reproducible scores based on valid match data and view correctly ranked matchday and tournament standings. The scoring and validation rules must be covered by automated tests, and the launch-critical data and operational dependencies must be resolved.
