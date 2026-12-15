---
name: technical-design
description: Use this skill when producing a technical design, module plan, data flow, interface contract, risk analysis, or implementation strategy before coding.
---

# Technical Design

Decide how to build the change before editing implementation files.

## Template

1. **Problem and goals** — link to requirements and acceptance criteria; restate the smallest outcome.
2. **Scope and non-goals** — list what changes and what stays untouched.
3. **Current state** — describe relevant components, data flow, and existing patterns with file references.
4. **Proposed design** — components, responsibilities, interfaces, data models, and control flow. A simple diagram or numbered sequence is enough.
5. **Failure modes** — invalid input, partial failure, concurrency, retries, timeout, cancellation, cleanup, and operator visibility.
6. **Security and privacy** — trust boundaries, permissions, sensitive data, and what is logged.
7. **Compatibility and migration** — persistence/protocol changes, defaults, rollout, feature flags, and rollback.
8. **Verification** — unit, integration, and manual checks; which existing tests protect the behavior.
9. **Open questions and alternatives** — unresolved decisions and why rejected options were not chosen.

## Rules

- Prefer the simplest design that satisfies the acceptance criteria; avoid speculative abstraction.
- Follow existing project patterns before introducing a new one.
- Make data flow and ownership explicit; each piece of mutable state needs one owner and a lifecycle.
- List concrete affected files or modules where possible.
- Keep the design proportional to the change: a small bug fix needs a short note, not a full RFC.

## Review checklist

- Requirements map to specific components and tests.
- Dependencies flow in the intended direction and avoid cycles.
- Failure paths and rollback are described, not assumed.
- Open questions are resolved or explicitly assigned before implementation.
