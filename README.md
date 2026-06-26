# Codex Actions

Repository for Codex operational history that is not tied to one product repo.

Use it for:

- cross-project worklog entries;
- infrastructure decisions;
- runbooks for Codex, MCP, SSH, Git, and local automation;
- links to project-specific commits.

Do not store:

- passwords, tokens, private keys, cookies, JWTs;
- full connection strings with secrets;
- large logs, database dumps, archives, or generated caches;
- project code that belongs in its own repository.

## Structure

- `worklog/` - dated activity notes.
- `decisions/` - short ADR-style decisions.
- `runbooks/` - reusable operational instructions.
- `templates/` - note templates.

## Commit Policy

Make small commits after meaningful actions. Prefer references to project commits instead of copying project diffs here.

Suggested commit messages:

- `Log DataFlow MCP setup`
- `Document Codex Git workflow`
- `Record SSH access decision`

