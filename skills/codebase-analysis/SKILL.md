---
name: codebase-analysis
description: Use this skill before modifying unfamiliar code, when analyzing project architecture, finding feature ownership, tracing data flow, or assessing how an existing implementation works.
---

# Codebase Analysis

Understand the existing system before changing it. Read conventions and real call paths rather than guessing from names.

## Workflow

1. **Orient at the entry points.** Read repository guidance, workspace manifests, top-level docs, and the main entry files. Identify the build/test commands and how modules are composed.
2. **Locate the feature's owners.** Find route registration, service/plugin definitions, storage schemas, UI components, and tests related to the task. Use search to find similar existing features and follow their pattern.
3. **Trace one complete path.** Follow data from user input or external trigger through validation, orchestration, persistence/effects, and response/UI. Note boundaries, error translation, and lifecycle cleanup.
4. **Inspect the test landscape.** Identify focused tests for the area, how fixtures and fakes are built, and what regression protection already exists.
5. **Find the local style.** Match naming, module layout, dependency injection, error handling, and documentation conventions of neighboring code.
6. **Write down findings.** Record entry points, owners, key types, existing helpers, tests, and unresolved questions before editing. This summary becomes the basis for the implementation plan.

## Review checklist

- The proposed change fits an existing local pattern or explains why it must differ.
- New code reuses established helpers and extension points instead of bypassing them.
- Changes are placed in the module that owns the behavior, not in an unrelated layer.
- Tests sit beside similar tests and use existing fixtures.
- Unknowns are called out instead of filled with assumptions.
