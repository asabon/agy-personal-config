# agy-personal-config

[![License: MIT](https://img.shields.io/github/license/asabon/agy-personal-config)](LICENSE)
![Last Commit](https://img.shields.io/github/last-commit/asabon/agy-personal-config)
![Antigravity Plugin](https://img.shields.io/badge/Antigravity-Plugin-blueviolet)
![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20PowerShell-blue)

Antigravity (AGY) 向けの**個人用**グローバル設定・プラグインを管理するリポジトリです。  
`~/.gemini/config/` にはセッション情報や自動生成ファイルが混在するため、ディレクトリ丸ごとではなく、プラグイン単位で切り出して本リポジトリで管理しています。

> [!NOTE]
> このリポジトリは作者の個人用設定です。必要に応じて内容を変更して利用してください。

## 構成

```text
agy-personal-config/
└── personal-rules/
    ├── plugin.json
    ├── rules/
    │   ├── pwsh-gh-encoding.md
    │   └── windows-shell-compat.md
    └── skills/
        ├── gh-status/
        │   └── SKILL.md
        └── repo-status/
            └── SKILL.md
```

### `personal-rules`
全リポジトリで適用されるグローバルルールおよびスキルをまとめたプラグインです。

- **`rules/pwsh-gh-encoding.md`**: Windows (`pwsh`) 環境で `gh` CLI（`gh pr create` / `edit`、`gh issue create` / `edit` 等）を実行する際の文字化け・エスケープ誤りを防ぐルール
  - バッククォート・改行・非 ASCII 文字（日本語など）を含む本文は、コマンドライン引数に直接渡さず UTF-8（BOM なし）の一時ファイルに書き出して `--body-file <path>` で渡し、実行後に削除する
  - 単純な 1 行の英語であっても、`pwsh` のダブルクォート内で `` \` `` とエスケープせずシングルクォート `'...'` を使う
- **`rules/windows-shell-compat.md`**: Windows 環境で Node.js の `shell: true`（`agent-devflow` や `npm scripts` 等）が `pwsh` ではなく `cmd.exe` を起動することに起因する失敗を防ぐルール
  - 設定ファイル（`.flow/agent-devflow/project.md` や `package.json` 等）には `Write-Output` などの PowerShell 専用コマンドレットを直接書かず、`echo`・`node`・`npm` 等のクロスシェル対応コマンド、または `pwsh -NoProfile -Command "..."` を使う
  - チェックコマンドの動作確認時は `pwsh` 上だけでなく `node` の `spawnSync(..., { shell: true })` でも終了コード `0` を確認する
- **`skills/gh-status/SKILL.md`**: GitHub リモートのステータス確認スキル（読み取り専用）
  - open な Issue（`gh issue list --state open --limit 20`）と open な PR（`gh pr list --state open --limit 20`）を確認して報告する（`gh` 未導入・未認証・非 GitHub リポジトリ時は理由を伝えて終了）
- **`skills/repo-status/SKILL.md`**: リポジトリのステータス確認スキル（読み取り専用）
  - 未コミット・未追跡ファイル（`git status -sb`）、ワークツリーの残骸や prune 対象（`git worktree list` / `git worktree prune --dry-run`）、リモートとの差分や `git stash list` を確認して報告する

## 使い方（設定方法）

Windows 環境でドライブレター付きパスを `plugins.json` に指定すると認識されない場合があるため、管理者権限不要で作成できるディレクトリジャンクションを使って Antigravity のグローバルプラグインディレクトリ（`~/.gemini/config/plugins/`）にリンクします。

1. 本リポジトリをローカルの任意のディレクトリにクローンします。

   ```powershell
   git clone https://github.com/asabon/agy-personal-config.git E:\work\agy-personal-config
   ```

2. `C:\Users\<ユーザー名>\.gemini\config\plugins\personal-rules` に、クローンした `personal-rules` へのディレクトリジャンクションを作成します。

   ```powershell
   New-Item -ItemType Junction -Path "$HOME\.gemini\config\plugins\personal-rules" -Target "E:\work\agy-personal-config\personal-rules"
   ```

3. `agy plugin list` で `personal-rules (enabled)` と表示されることを確認します。新しく開始した Antigravity セッションから、どのワークスペースでもルールが自動的に適用されます。
