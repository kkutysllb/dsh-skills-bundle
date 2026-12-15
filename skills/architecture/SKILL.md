---
name: architecture
description: Use this skill for module design, boundaries, dependency direction, service extraction, core engine design, plugin systems, and cross-cutting technical decisions.
---

# Architecture

Shape components so each has one clear responsibility, stable contracts, and controlled dependencies.

## Workflow

1. **Describe the forces.** Record the user-visible requirements, quality attributes (latency, reliability, extensibility, security, cost), and existing constraints. Separate invariants from assumptions.
2. **Map current ownership.** Trace call flow and data flow through existing modules. Identify who owns state, lifecycle, errors, and persistence today.
3. **Choose boundaries.** Decide what belongs to UI, API, domain/service, storage, runtime, or integration. Put volatile details (transport, database, rendering) behind explicit seams and keep domain rules independent.
4. **Define contracts before code.** Specify inputs, outputs, failure modes, ordering, idempotency, ownership, and persistence format. Document defaults and compatibility promises at the boundary.
5. **Check dependency direction.** Dependencies should point toward stable policies, not cycles or UI state. Prefer existing extension points over new abstractions; introduce an abstraction only when it removes real coupling or supports an actual second implementation.
6. **Analyze failure and migration.** Name partial-failure behavior, retries, cleanup, data migration, and rollback. Identify what must be observable in logs/metrics.
7. **Record alternatives.** For consequential choices, note the options considered, tradeoffs, and why the selected design is the smallest one that satisfies the requirements.
8. **Plan verification.** List contract and integration tests across boundaries, not just unit tests of internals.

## Deliverable

A short design note with context, boundaries/owner map, contracts, dependency direction, failure and migration behavior, rejected alternatives, and test plan.

## Review checklist

- Each component has a single reason to change.
- Core logic is not coupled to UI state or transport details.
- New state has explicit ownership, lifetime, and cleanup.
- Persistence and runtime paths are explicit and do not pollute user projects.
- The design reuses existing mechanisms and names the tradeoff of any new abstraction.
