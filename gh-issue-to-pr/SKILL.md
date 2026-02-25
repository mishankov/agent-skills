---
name: gh-issue-to-pr
description: Implement GitHub issues end to end using GitHub CLI and git, from forking and cloning a repository to opening a pull request. Use when asked to pick up a specific issue from GitHub and deliver a ready-to-review PR with linked issue context, commits, and validation notes.
---

# GitHub Issue To PR

Execute a reliable issue-implementation workflow for repositories hosted on GitHub using `gh` and `git`.

## Required Inputs

- `owner/repo` (upstream repository)
- `issue_number`
- Local parent directory for clones

## Workflow

1. Verify environment and read issue context.
2. Fork and clone the target repository.
3. Create an issue-specific branch.
4. Implement changes and run relevant checks.
5. Commit and push to the fork.
6. Open a PR against upstream with issue linkage.

## Step 1: Verify and Load Context

Run:

```bash
gh auth status
gh issue view <issue_number> --repo <owner/repo> --json number,title,body,labels,assignees,url
```

Parse acceptance criteria, constraints, and edge cases from the issue before coding.

## Step 2: Fork and Clone

Prefer `gh repo fork --clone` to reduce manual setup:

```bash
cd <parent_dir>
gh repo fork <owner/repo> --clone --remote=true
cd <repo_name>
```

Ensure remotes are correct:

```bash
git remote -v
```

Expected:
- `origin` -> personal fork
- `upstream` -> original `<owner/repo>`

If `upstream` is missing:

```bash
git remote add upstream https://github.com/<owner/repo>.git
```

## Step 3: Create Branch

Always branch from latest upstream default branch:

```bash
git fetch upstream
git checkout -B main upstream/main
git checkout -b issue-<issue_number>-<short-slug>
```

If default branch is not `main`, detect it first:

```bash
gh repo view <owner/repo> --json defaultBranchRef -q .defaultBranchRef.name
```

## Step 4: Implement Issue

- Keep scope strictly aligned with issue requirements.
- Avoid unrelated refactors unless required to complete the issue.
- Add or update tests for behavior changes.
- Run project checks (lint/test/build) relevant to changed code.

Capture key verification results for PR description.

## Step 5: Commit and Push

Use clear, issue-linked commits:

```bash
git add -A
git commit -m "Fix #<issue_number>: <short summary>"
git push -u origin issue-<issue_number>-<short-slug>
```

If there are multiple logical changes, split into separate commits.

## Step 6: Create Pull Request

Open PR from fork branch to upstream default branch:

```bash
gh pr create \
  --repo <owner/repo> \
  --head <your-github-login>:issue-<issue_number>-<short-slug> \
  --base <default_branch> \
  --title "Fix #<issue_number>: <short summary>" \
  --body "<problem/solution/testing summary>"
```

PR body must include:
- Issue link and closing keyword (`Closes #<issue_number>`)
- Summary of what changed
- Testing/validation performed
- Known limitations or follow-ups (if any)

## Failure Handling

- Missing permissions to fork/push: report exact `gh`/`git` error and stop.
- Issue lacks clear acceptance criteria: summarize ambiguity and request clarification before implementation.
- Failing checks: do not create PR until failures are addressed or explicitly documented and accepted.

## Output Contract

Return:
- Fork URL
- Branch name
- Commit SHA(s)
- PR URL
- Short test/check summary
