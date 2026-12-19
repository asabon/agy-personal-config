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
   Start with a single-line status summary header followed by a vertical checklist so cleanliness is obvious at a glance:

   - **Overall status header** (include the current branch and upstream sync state when tracking a remote):
     - `🟢 All Clean`: Every item below is clean.
     - `🟡 Attention`: Non-blocking items need notice (upstream ahead/behind, stashes, or clean additional worktrees).
     - `🔴 Dirty`: Action is needed (staged/unstaged/untracked files, or prunable/missing/dirty worktrees).
   - **Checklist items** (one bullet per item, in this order):
     - `Working Tree` — clean, or staged, unstaged, and untracked files.
     - `Worktrees` — main worktree only, or additional worktrees (highlighting prunable entries, missing directories, or dirty worktrees).
     - `Sync` — in sync with upstream (or no upstream tracking branch), or ahead/behind counts.
     - `Stash` — no stash entries, or stash list entries.
   - **Item icons**: `✅` (clean), `⚠️` (Attention), `❌` (Dirty).
   - **Keep clean output minimal**: When everything is clean, omit descriptions after the item names. When an item has findings, append a concise note on the same line (or list details as nested sub-bullets when there are multiple entries).

   Example when all clean:
   ```markdown
   ### 🟢 All Clean (`main` ⇄ `origin/main`)
   - ✅ Working Tree
   - ✅ Worktrees
   - ✅ Sync
   - ✅ Stash
   ```

   Example with findings:
   ```markdown
   ### 🟡 Attention (`main` ↑1)
   - ✅ Working Tree
   - ✅ Worktrees
   - ⚠️ Sync: 1 commit ahead of `origin/main`
   - ✅ Stash
   ```

5. **Suggest cleanup only (do not auto-clean)**
   Never delete files, remove worktrees, or run `git worktree prune` without `--dry-run` unless the user explicitly asks for cleanup. If leftovers are found, propose the exact cleanup commands and ask for confirmation.
