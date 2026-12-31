# Safe automation profile

This repository intentionally automates validation, not irreversible delivery.

## Automatic
- CI on pushes to `main` and pull requests.
- CodeQL scanning on pushes, pull requests, and weekly schedule.
- Dependency review on pull requests.
- Dependabot update pull requests.

## Human-controlled
- Approvals and merges.
- Releases and package publishing.
- Production deployment.
- Changes to permissions, secrets, and infrastructure.

## Recommended GitHub settings
- Default workflow token permissions: read repository contents.
- Require PRs and at least one approval on `main`.
- Require CI and CodeQL checks.
- Require conversation resolution.
- Restrict who can bypass rules.
- Use a protected `production` environment with required reviewers if deployment is later configured.
- Store secrets as environment secrets; scope them to the minimum required environment.

## Before enabling deployment
Add a project-specific workflow step, pin third-party actions to reviewed full commit SHAs, configure environment protection, use short-lived OIDC credentials where supported, and test rollback procedures. This kit does not ship a real deploy command.
