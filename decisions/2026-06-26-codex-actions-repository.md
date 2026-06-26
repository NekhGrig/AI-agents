# Codex Actions Repository

Date: 2026-06-26

## Decision

Keep cross-project Codex operational history in a separate repository, outside individual product repositories.

## Rationale

Codex actions are not always tied to one project. Project repositories should contain project code, docs, and project-specific changes. Cross-project operational notes, MCP setup, SSH access decisions, and agent workflow history need their own audit trail.

## Consequences

- Project repositories stay cleaner.
- Codex work can be reviewed chronologically across projects.
- Secrets and machine-local config must still stay out of Git.
- Project-specific commits should be referenced from this repository instead of copied.

