# GitHub AI Starter Kit

A public, stack-agnostic starter repository for AI-assisted development with GitHub and Codex.
The default automation profile is **safe**: CI and security checks run automatically, AI prepares changes and pull requests, but a human must review and merge. Production deployment is intentionally not enabled.

## What's included

- `AGENTS.md`: repository-wide instructions for coding agents.
- `.agents/skills/`: reusable Skills for planning, review, debugging, testing, and release preparation.
- GitHub Actions: CI, security scanning, dependency review, and a manual deployment placeholder.
- Issue and pull-request templates, CODEOWNERS, Dependabot, security policy.
- Stack-neutral docs and starter configuration for Python, JavaScript/TypeScript, and mixed repositories.

## Quick start

1. Create a **public** empty repository on GitHub named `github-ai-starter-kit` (or your preferred name). Do not initialize it with a README, license, or `.gitignore` because this kit already contains them.
2. Extract this archive and push its contents to the repository's default branch:

   ```bash
   git init
   git add .
   git commit -m "chore: add GitHub AI Starter Kit"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
   git push -u origin main
   ```

3. In GitHub, open **Settings → Actions → General**:
   - Allow GitHub Actions to run.
   - Keep the default `GITHUB_TOKEN` permissions read-only.
   - Enable approval for first-time contributors if appropriate.
4. Open **Settings → Branches** (or Rules → Rulesets) and protect `main`:
   - Require a pull request before merging.
   - Require status checks: `CI / detect`, `CI / python`, `CI / node`, `Security / CodeQL`.
   - Require at least one approval; dismiss stale approvals after new commits.
   - Require conversation resolution.
   - Block force pushes and branch deletion.
5. Open **Settings → Code security and analysis**:
   - Enable Dependabot alerts and security updates.
   - Enable secret scanning and push protection where available.
6. Review `.github/dependabot.yml`, `.github/CODEOWNERS`, and `AGENTS.md` and customize owners, paths, and stack requirements.

## Connect ChatGPT / Codex

### GitHub connector in ChatGPT
1. Open https://chatgpt.com/plugins/github (or ChatGPT Settings → Connectors / Apps).
2. Connect GitHub and approve only the repositories needed for your work.
3. In a chat, ask ChatGPT to inspect the repository, explain architecture, review a diff, or propose an issue/PR plan.
4. Treat generated code as untrusted until tests and human review pass.

Official guide: https://help.openai.com/en/articles/11145903-connecting-github-to-chatgpt

### Codex Cloud
1. Open https://chatgpt.com/codex and choose the cloud environment workflow.
2. Connect GitHub and select this repository.
3. Create an environment and add only required setup commands and dependencies.
4. Keep secrets in environment secret settings, never in prompts, `AGENTS.md`, Skills, or committed files.
5. Start with read/analysis tasks. Allow PR creation only after reviewing the proposed diff and requested permissions.

Docs: https://help.openai.com/en/articles/20001545-using-codex-cloud

## Repository conventions

- Branches: `feat/<short-name>`, `fix/<short-name>`, `docs/<short-name>`, `chore/<short-name>`.
- Commits: Conventional Commits, e.g. `feat: add invoice export`.
- Pull requests: include purpose, change summary, test evidence, risks, and rollback notes.
- Never commit credentials, tokens, private keys, customer data, or production dumps.
- No automatic merge, release, or production deployment is configured.

## Add a project stack

The CI workflow detects Python and Node manifests and runs only relevant jobs. Add project-specific commands to `.github/workflows/ci.yml` when the project uses another language or a nonstandard toolchain. Pin runtimes and dependencies for reproducibility.

### Python
Supported manifest detection: `pyproject.toml`, `requirements.txt`, `setup.py`.
For reliable tests, add a `pyproject.toml` with a test dependency and configure your test command in CI.

### JavaScript / TypeScript
Supported manifest detection: `package.json`.
Commit the package manager lockfile (`package-lock.json`, `pnpm-lock.yaml`, or `yarn.lock`) and use the matching package manager in CI.

## Safety model

| Area | Default |
|---|---|
| CI and security checks | Automatic |
| AI code changes | Branch / PR only |
| PR merge | Human approval required |
| Releases | Manual |
| Production deploy | Not configured |
| Secrets | GitHub Actions secrets / environment secrets only |
| Permissions | Read-only by default |

## Maintenance

Review action versions and security advisories regularly. Dependabot opens update PRs weekly. Update the pinned action versions in workflows deliberately and review their release notes.
