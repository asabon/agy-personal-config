---
test: "Write-Output 'No test suite configured'"
lint: "Write-Output 'No linter configured'"
typecheck: "Write-Output 'No typecheck configured'"
code: ["README.md", "personal-rules/**"]
wt_cmd: "pwsh -File C:\\Users\\asabo\\.gemini\\config\\skills\\agent-worktree\\scripts\\wt.ps1"
issue_create: "gh issue create"
issue_view: "gh issue view"
pr_create: "gh pr create"
pr_view: "gh pr view"
base_branch: "main"
coderabbit_review: false
---

# Project Notes

- Windows (`pwsh`) 環境。`gh` コマンドでバッククォート・改行・日本語を含む本文を渡す場合は `--body-file`（UTF-8 BOM なしの一時ファイル）を使用する。
- ドキュメントおよび個人用プラグイン設定リポジトリのため、自動テスト・リンター・型チェックは未構成。
