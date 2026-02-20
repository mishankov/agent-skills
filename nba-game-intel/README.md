# nba-game-intel

NBA game information skill for ESPN public APIs.

## What It Covers

- Daily NBA scoreboards
- Game summaries by event ID
- Boxscore by event ID
- Play-by-play by event ID
- Team list and team schedule
- Standings context

## Install With `skills.sh`

Use the `skills` CLI (from [skills.sh](https://skills.sh/docs)):

```bash
npx skills add mishankov/agent-skills --skill nba-game-intel
```

Then invoke the skill in your agent prompt:

```text
Use $nba-game-intel to get today's NBA games and summarize one by event ID.
```

## Skill Files

- `SKILL.md` - main instructions and workflow
- `references/espn-nba-endpoints.md` - endpoint reference table and examples
- `agents/openai.yaml` - UI metadata and default prompt
