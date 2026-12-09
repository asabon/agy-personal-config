---
trigger: always_on
---

# PowerShell (`pwsh`) `gh` CLI Encoding & Escaping Rules

When running `gh` CLI commands (such as `gh pr create`, `gh pr edit`, `gh issue create`, `gh issue edit`, `gh pr comment`, `gh issue comment`) in a Windows PowerShell (`pwsh`) environment:

- **Body with backticks, newlines, or non-ASCII characters (e.g. Japanese)**:
  - Do **not** pass the body inline via `--body`.
  - Write the content to a temporary file using UTF-8 (without BOM) and pass it via `--body-file <path>`.
  - Delete the temporary file after the `gh` command completes.
- **Simple single-line ASCII body**:
  - Do **not** escape backticks as `` \` `` inside double quotes `"..."` in `pwsh`. Use single quotes `'...'` instead.
