# Stack guides

## Python
- Use a virtual environment.
- Declare runtime and dev dependencies in `pyproject.toml`.
- Suggested tools: pytest, Ruff, mypy or Pyright.
- Add `.[dev]` extras if relying on the default CI install behavior.

## JavaScript / TypeScript
- Commit one lockfile and use its package manager consistently.
- Define `lint`, `typecheck`, `test`, and `build` scripts when applicable.
- Use Node LTS and pin the runtime in project configuration.

## Other stacks
- Add an explicit job to `.github/workflows/ci.yml`.
- Pin toolchain versions.
- Keep permissions minimal and avoid executing untrusted pull-request code with write tokens or secrets.
