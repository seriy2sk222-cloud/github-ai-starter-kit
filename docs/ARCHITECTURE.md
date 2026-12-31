# Architecture notes

This is a repository bootstrap, not an application framework. It provides governance and automation scaffolding.

- `AGENTS.md` defines agent behavior and safety boundaries.
- `.agents/skills/` provides reusable task workflows.
- `.github/workflows/` validates code and scans supported languages.
- `docs/` contains setup and operational guidance.

Add application code under your chosen structure (`src/`, `app/`, `packages/`, etc.) and update CI accordingly.
