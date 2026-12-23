# Auto-Push Setup (Local Windows)

Managed centrally via `D:\Vibe\auto-push\repos.json` (key: `portfolio`).
- **Mode:** `post-commit`
- **Runner:** `D:\Vibe\auto-push\auto-push.ps1 -Repo portfolio`
- **Logs:** `D:\Vibe\auto-push\logs\portfolio.log`

## Guidelines for AI Assistants
- Do **not** ask the user to manually click push shortcuts or run `.bat` push scripts.
- After a commit (or 60s after edits in `watch` mode), assume auto-push has been triggered.
- Only ask the user to inspect `portfolio.log` if a check or push appears to have failed.
