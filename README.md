# Agent Skills

This repository contains reusable Agent Skills.

## Available Skills

- `nba-game-intel` - Retrieve NBA game information from ESPN public APIs (scoreboard, summary, boxscore, play-by-play, team schedule, standings context).
- `gh-issue-to-pr` - Implement GitHub issues end to end with `gh` + `git` (fork, clone, branch, implement, commit, push, open PR).
- `gh-project-issue-loop` - Prepare once for a GitHub Project and then process linked project issues in a loop via `gh-issue-to-pr`.
- `code-review` - Run comprehensive code reviews focused on correctness, regressions, security, reliability, performance, and test coverage with prioritized findings.

## Install With `skills.sh`

Install skills from this repository with the `skills` CLI:

```bash
npx skills add mishankov/agent-skills
```

Reference: [skills.sh documentation](https://skills.sh/docs)
