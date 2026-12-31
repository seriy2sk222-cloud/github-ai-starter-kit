---
name: code-review
description: Review a diff for correctness, security, regressions, and maintainability.
---

# Code review

## Procedure
1. Read the complete diff and relevant surrounding code.
2. Prioritize concrete defects: correctness, security, data loss, compatibility, and missing tests.
3. Verify claims against code; do not speculate as findings.
4. Report findings first, ordered by severity, with file and line references.
5. Explain impact and a specific fix.
6. If no findings, say so and list residual test or coverage gaps.

## Review rules
- Ignore cosmetic preferences unless they harm maintainability.
- Check authn/authz, input validation, injection, secrets, logging, and error handling.
- Check concurrency, retries, idempotency, and boundary conditions where relevant.
- Never approve or merge automatically.
