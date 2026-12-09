---
name: repo-status
description: >-
  Check Git repository status and cleanliness, including uncommitted or untracked
  files, leftover or prunable git worktrees, unpushed commits, and stashes. Use
  when the user asks to check repository status, workspace cleanliness, or
  leftover worktrees (e.g. "ステータス確認", "残骸チェック", "repo status").
---

# Repository Status Check

Inspect the current Git repository's state without making any modifications.

## Steps

1. **Verify Git repository**
   Run `git rev-parse --is-inside-work-tree`. If it fails, inform the user that the current directory is not a Git repository and stop.

2. **Gather status (read-only)**
   Run the following commands to collect the repository state:
   - Branch, upstream sync, and working tree changes:
     `git status -sb`
   - Active and prunable worktrees:
     `git worktree list`
     `git worktree prune --dry-run --verbose`
   - Stashed changes:
     `git stash list`

3. **Inspect secondary worktrees (if any)**
   If `git worktree list` shows worktrees other than the main one, check whether each listed path still exists and whether it has uncommitted changes (`git -C <path> status --short`).

4. **Report findings**
   Present a concise summary grouped by:
   - **Working Tree**: Clean, or list staged, unstaged, and untracked files.
   - **Worktrees**: Main worktree only, or list additional worktrees (highlighting any prunable entries, missing directories, or dirty worktrees).
   - **Sync & Stash**: Upstream ahead/behind count (if tracking a remote) and any stash entries.

5. **Suggest cleanup only (do not auto-clean)**
   Never delete files, remove worktrees, or run `git worktree prune` without `--dry-run` unless the user explicitly asks for cleanup. If leftovers are found, propose the exact cleanup commands and ask for confirmation.
