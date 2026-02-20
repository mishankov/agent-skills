# ESPN NBA Endpoints (Core Game Intel)

Source: [Public-ESPN-API README](https://raw.githubusercontent.com/pseudo-r/Public-ESPN-API/refs/heads/main/README.md)

Base pattern:

`https://site.api.espn.com/apis/site/v2/sports/{sport}/{league}/{resource}`

Use:

- `sport=basketball`
- `league=nba`

## Endpoint Table

| Endpoint | URL template | Required params | Common query params | Primary fields for reporting | Typical use |
|---|---|---|---|---|---|
| `scoreboard` | `https://site.api.espn.com/apis/site/v2/sports/{sport}/{league}/scoreboard` | `sport`, `league` | `dates`, `seasontype`, `season` | `events[].id`, `events[].date`, `events[].status`, `events[].competitions[0].competitors[]` | Daily game slate, statuses, and scores |
| `summary` | `https://site.api.espn.com/apis/site/v2/sports/{sport}/{league}/summary?event={event_id}` | `sport`, `league`, `event_id` | `event` | `header`, `boxscore`, `plays`, `leaders` (shape can vary) | One-game recap and combined game context |
| `boxscore` | `https://cdn.espn.com/core/{league}/boxscore?xhr=1&gameId={event_id}` | `league`, `event_id`, `xhr=1` | `xhr`, `gameId` | `gamepackageJSON.boxscore` (team/player stat sections) | Team/player stat breakdown for a game |
| `playbyplay` | `https://cdn.espn.com/core/{league}/playbyplay?xhr=1&gameId={event_id}` | `league`, `event_id`, `xhr=1` | `xhr`, `gameId` | `gamepackageJSON.plays` | Possession-level timeline and sequence |
| `teams` | `https://site.api.espn.com/apis/site/v2/sports/{sport}/{league}/teams` | `sport`, `league` | `limit`, `enable` | `sports[].leagues[].teams[]` | Team directory and team-id discovery |
| `team-schedule` | `https://site.api.espn.com/apis/site/v2/sports/{sport}/{league}/teams/{team_id}/schedule` | `sport`, `league`, `team_id` | `dates`, `seasontype`, `season` | `events[]`, game dates/status/opponents | Upcoming/recent games for one team |
| `standings` | `https://site.api.espn.com/apis/site/v2/sports/{sport}/{league}/standings` | `sport`, `league` | `season`, `seasontype` | standings groups/entries and records | Team context around game performance |

## Notes

- `summary` and `team-schedule` follow documented ESPN endpoint patterns shown in the README's sports endpoint conventions.
- CDN endpoints (`boxscore`, `playbyplay`) are listed in the README under "CDN Endpoints (Fast/Live)" and use `league=nba`.
- ESPN public APIs are unofficial and may change response shapes without notice.

## Quick Request Examples

```bash
# Today's NBA scoreboard
curl "https://site.api.espn.com/apis/site/v2/sports/basketball/nba/scoreboard"

# Scoreboard for a date
curl "https://site.api.espn.com/apis/site/v2/sports/basketball/nba/scoreboard?dates=20260220"

# Game summary by event id
curl "https://site.api.espn.com/apis/site/v2/sports/basketball/nba/summary?event=401585123"

# Game boxscore by event id
curl "https://cdn.espn.com/core/nba/boxscore?xhr=1&gameId=401585123"

# Game play-by-play by event id
curl "https://cdn.espn.com/core/nba/playbyplay?xhr=1&gameId=401585123"

# Lakers schedule (example team id)
curl "https://site.api.espn.com/apis/site/v2/sports/basketball/nba/teams/13/schedule"

# NBA standings
curl "https://site.api.espn.com/apis/site/v2/sports/basketball/nba/standings"
```
