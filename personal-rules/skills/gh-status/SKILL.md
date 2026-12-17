---
name: gh-status
description: >-
  Check open GitHub Issues and Pull Requests for the current repository using the
  `gh` CLI in read-only mode. Use when the user asks to list open issues or PRs
  or check GitHub status (e.g. "GitHub ステータス", "open issue", "issue 一覧",
  "PR 一覧", "gh status").
---

# GitHub Status Check

Inspect open GitHub Issues and Pull Requests for the current repository without making any modifications.

## Steps

1. **Verify Git repository**
   Run `git rev-parse --is-inside-work-tree`. If it fails, inform the user that the current directory is not a Git repository and stop.

2. **Verify `gh` CLI and GitHub remote**
   Check that `gh` is installed, authenticated, and linked to a GitHub repository:
   - `gh --version`
   - `gh auth status`
   - `gh repo view --json nameWithOwner`
   If `gh` is unavailable, unauthenticated, offline, or the repository has no GitHub remote, inform the user of the exact reason and stop cleanly without modifying anything.

3. **Fetch open Issues and PRs (read-only)**
   Run the following commands (capped at 20 items each to keep output concise):
   - Open Issues: `gh issue list --state open --limit 20`
   - Open Pull Requests: `gh pr list --state open --limit 20`

4. **Report findings**
   Present a concise summary grouped by:
   - **Open Issues**: List issue number, title, and labels (or state that there are none). Note if 20 items were returned and more may exist.
   - **Open PRs**: List PR number, title, branch, and draft/review state if shown (or state that there are none). Note if 20 items were returned and more may exist.

5. **Read-only guarantee**
   Never create, edit, close, comment on, or merge Issues or Pull Requests unless the user explicitly asks for those actions.
