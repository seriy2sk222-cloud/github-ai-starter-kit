# ChatGPT and Codex setup

## GitHub connection
1. Connect GitHub in ChatGPT's connectors/apps settings.
2. Grant access only to the repositories needed.
3. Use repository Q&A, architecture exploration, issue analysis, and diff review.
4. Keep write operations subject to pull-request review.

## Codex Cloud environment
Suggested setup commands (adapt to your actual project):
```bash
python --version
node --version
git --version
```
For a Python project:
```bash
python -m pip install --upgrade pip
if [ -f requirements.txt ]; then pip install -r requirements.txt; fi
```
For a Node project:
```bash
corepack enable
if [ -f pnpm-lock.yaml ]; then pnpm install --frozen-lockfile
elif [ -f yarn.lock ]; then yarn install --immutable
elif [ -f package-lock.json ]; then npm ci
fi
```

Select the repository in Codex Cloud, configure the environment, and keep credentials in the environment's secret manager. Do not place secrets in Skills, `AGENTS.md`, shell history, or tracked files.

## Operating pattern
- Ask the agent to inspect and explain before editing.
- For complex work, ask for a plan.
- Let it work on a branch and prepare a PR.
- Review the diff and CI output.
- Merge manually after required reviews pass.
