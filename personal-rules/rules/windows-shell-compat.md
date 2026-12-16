---
trigger: always_on
---

# Windows Node `shell: true` (`cmd.exe`) Compatibility Rules

On Windows, Node.js `child_process` calls with `shell: true` (such as `agent-devflow`'s `flow finish` checks or `npm` scripts) execute commands via `cmd.exe` (`ComSpec`), **not** `pwsh`:

- **Avoid PowerShell-only cmdlets in config commands**:
  - When writing commands into config files (e.g., `.flow/agent-devflow/project.md`'s `test`, `lint`, `typecheck`, or `package.json` `scripts`), do **not** use PowerShell-only cmdlets (`Write-Output`, `Test-Path`, `Remove-Item`, etc.) directly.
  - Use cross-shell commands that work in `cmd.exe`, `pwsh`, and POSIX `sh` (e.g., `echo ...`, `node ...`, `npm ...`), or explicitly wrap with `pwsh -NoProfile -Command "..."`.
- **Verify check commands in the actual runner**:
  - On Windows, verify configured check commands using `node -e "require('child_process').spawnSync('<cmd>', { shell: true })"` (not only from an interactive `pwsh` prompt).
