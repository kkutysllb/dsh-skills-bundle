---
name: error-handling
description: Use this skill when improving exceptions, API error responses, retries, timeout handling, stale-state errors, user-facing failure messages, or recoverability.
---

# Error Handling

Make failures explicit, actionable, and safe.

## Workflow

1. **Classify the failure.** Distinguish validation, authentication/authorization, conflict/stale state, not-found, rate limit, timeout, dependency unavailable, cancelled, and internal bug. Classes need different user messages and retry behavior.
2. **Handle at the right boundary.** Parse and translate errors where context is known (API boundary, CLI exit, tool boundary), preserve machine-readable codes, and avoid leaking internal details to users. Keep root-cause detail in logs.
3. **Decide retryability.** Retry only transient failures, with bounded attempts, backoff and jitter, and only when the operation is idempotent or guarded. Never retry validation/permission errors. Propagate cancellation promptly.
4. **Make state consistent.** If an operation partially fails, clean up or leave explicit recoverable state. Avoid claiming success before durable effects are confirmed.
5. **Write useful messages.** Tell the user what failed, what (if anything) they can do next, and whether retrying is safe. Keep stack traces out of end-user copy.
6. **Avoid silent failures.** Do not use empty catch blocks or return success-shaped defaults that hide bugs. Where recovery is intentional, log enough context and comment the rationale.
7. **Test failures.** Add tests for expected rejection paths, cleanup, cancellation, and the user-visible or client-facing error mapping.

## Review checklist

- Errors are typed/coded consistently and mapped at boundaries.
- Frontend mutations surface failures in the relevant panel; background work records a durable error.
- Retries have a bound and an idempotency argument.
- Logs preserve diagnosis without exposing secrets or sensitive payloads.
- No broad catch swallows programming errors.
