---
name: security-hardening
description: Use this skill for security-sensitive coding work, including authentication, authorization, secrets, input validation, SSRF, CSRF, path traversal, command execution, dependency risk, and hardening existing code.
---

# Security Hardening

Reduce exploitable risk with focused changes and regression tests.

## Workflow

1. **Map trust boundaries and assets.** Identify entry points (HTTP/RPC, CLI, files, plugins, environment, database, templates, shell), sensitive data, and privileged operations. Draw the flow from untrusted input to sensitive sink.
2. **Separate authentication from authorization.** Verify who the caller is and whether that principal may perform this exact action on this exact resource. Enforce server-side at the resource boundary; UI checks are UX only.
3. **Validate untrusted input at the boundary.** Use allowlists, parsers, and canonicalization. Reject invalid types/encoding/duplicate parameters and enforce size limits. Distinguish validation failure from internal errors.
4. **Neutralize the sink.** Use parameterized queries, argv arrays rather than shell strings, safe path resolution rooted in an allowed directory, output encoding for HTML, and structured URL/SSRF policy. Resolve and check redirects and internal addresses for server-side fetches.
5. **Protect secrets and state.** Keep credentials out of source, logs, URLs, errors, and client bundles. Use constant-time comparison for secret tokens where applicable. Protect state-changing requests against CSRF and replay; use Secure/HttpOnly/SameSite cookies as appropriate.
6. **Bound resources.** Apply timeouts, payload size limits, rate limits, and concurrency limits at exposed surfaces. Fail closed when an auth or safety check cannot run.
7. **Include dependencies and configuration.** Check whether new dependencies or config defaults introduce risk; pin and audit where the project does.
8. **Add regression tests.** Test rejected inputs, cross-tenant/foreign-resource access, and bypass attempts. Keep the security fix small enough to review.

## Review checklist

- No hardcoded credentials; no secrets in logs or error responses.
- No string-built SQL/shell/path construction from untrusted input.
- Authorization checks cover object ownership, not only route access.
- SSRF/CSRF/path traversal/deserialization risks are addressed at the relevant boundary.
- Security-sensitive defaults fail closed and are tested.
