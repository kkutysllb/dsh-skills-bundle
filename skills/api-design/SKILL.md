---
name: api-design
description: Use this skill when adding or changing HTTP APIs, RPC endpoints, request and response schemas, pagination, validation, status codes, or backwards-compatible API behavior.
---

# API Design

Design stable contracts with predictable errors, explicit validation, and safe evolution.

## Workflow

1. **Model the resource and action.** Use nouns/resources for state and explicit verbs for operations that are not CRUD. Match existing naming and route conventions before inventing new ones.
2. **Write the schema first.** Define request, response, and error fields with types, required/optional status, defaults, and constraints. Do not expose internal storage models directly.
3. **Validate at the boundary.** Parse untrusted input, reject unknown/invalid fields according to project convention, and return actionable field-level errors.
4. **Use consistent status and error codes.** Success, validation failure, unauthenticated, forbidden, not found, conflict, rate limited, and internal failure must be distinguishable. Stable machine codes plus human-readable messages beat prose-only errors.
5. **Specify side effects.** Document idempotency (idempotency keys or natural idempotency), concurrency/version checks, retry safety, timeouts, and cancellation. A retried create must not silently duplicate work.
6. **Bound collections.** Use pagination with a stable cursor or documented page contract, deterministic ordering, explicit limits, and filters. Large or unbounded tables are a design bug.
7. **Protect data.** Enforce authentication and authorization server-side at the resource boundary. Never return secrets or sensitive fields by default; define redaction and audit logging.
8. **Plan compatibility.** Additive changes are preferred. Document deprecation, versioning, and migration for breaking changes, and keep old clients working when required.
9. **Test the contract.** Cover success, validation failure, authorization failure, conflict/not-found, pagination boundaries, and important side effects. Include an example payload in docs where the project keeps API docs.

## Review checklist

- Field names and error codes follow existing conventions.
- Optional fields have documented defaults and semantics.
- Lists are paginated and bounded; sorting is deterministic.
- Handlers stay thin and delegate business rules to services when that is the project pattern.
- Sensitive fields never leak in responses, errors, or logs.
