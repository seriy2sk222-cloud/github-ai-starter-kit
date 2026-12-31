---
name: testing
description: Design and run focused tests for changed behavior.
---

# Testing

## Procedure
1. Identify behavior and acceptance criteria.
2. Map changed code to existing tests and uncovered branches.
3. Add tests for normal, boundary, invalid, and failure cases as appropriate.
4. Prefer deterministic unit tests; use integration tests for real boundaries.
5. Run focused tests, then the relevant suite.
6. Report exact commands and observed outcomes.

## Guardrails
- Do not claim unrun tests passed.
- Do not weaken assertions to fit implementation.
- Avoid tests that depend on real external services unless explicitly intended.
