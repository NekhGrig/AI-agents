# Codex Git Workflow

## Default Rules

- Commit project code in the project repository.
- Commit cross-project operational notes in `codex-actions`.
- Do not commit secrets or machine-local config.
- Do not mix unrelated work in one commit.
- Reference project commits from worklog entries.

## Before Commit

```bash
git status --short
git diff --stat
git diff --cached --stat
```

## Recommended Flow

1. Make the project change.
2. Verify it.
3. Commit project files in the project repo.
4. Add or update a worklog entry in `codex-actions`.
5. Commit the worklog separately.

## Local-Only Config

Keep these out of Git unless explicitly sanitized:

- `~/.codex/config.toml`
- `~/.ssh/config`
- `~/.ssh/*`
- local `.env` files

