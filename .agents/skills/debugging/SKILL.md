---
name: debugging
description: Investigate failures systematically without masking the underlying cause.
---

# Debugging

## Procedure
1. Capture the exact error, command, environment, and expected behavior.
2. Reproduce with the narrowest reliable test.
3. Form a small set of hypotheses and test them one at a time.
4. Trace the failure to its cause; distinguish symptoms from root cause.
5. Make the smallest fix and add a regression test.
6. Run focused and relevant broader checks.
7. Report evidence, fix, test results, and remaining uncertainty.

## Guardrails
- Do not delete failing tests or suppress errors to obtain a green run.
- Do not modify production data or infrastructure.
- Do not expose secrets from logs or environment variables.
