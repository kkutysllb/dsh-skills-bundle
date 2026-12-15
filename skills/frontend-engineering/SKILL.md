---
name: frontend-engineering
description: Use this skill for cross-framework frontend integration work: state ownership, data fetching, forms, routing collaboration, and component composition.
---

# Frontend Engineering

## Workflow

1. **Map the UI's states and data.** List loading, empty, partial, error, success, offline, and permission states first. Identify which state is server-owned, URL-owned, shared client state, or local component state.
2. **Pick the smallest ownership model.** Keep server data in the framework's cache/data layer, navigation state in the URL/router, and form state near the form. Lift state only when multiple consumers must stay synchronized.
3. **Define component boundaries.** Presentational components take explicit props; containers own data and side effects. Avoid prop drilling through many layers by composing children or using a context scoped to the feature.
4. **Model async work explicitly.** Handle cancellation, stale responses, retries where safe, optimistic updates and rollback, and mutation errors surfaced to the user. Do not leave buttons in an ambiguous pending state.
5. **Handle forms as contracts.** Validate on the client for feedback and on the server as authority. Preserve user input on validation failure; disable duplicate submissions while pending; show field-level and form-level errors accessibly.
6. **Design accessible, consistent UI.** Use the project's design tokens, focus states, semantic elements, labels, keyboard paths, and reduced-motion rules. Verify narrow layouts and long localized text.
7. **Guard performance.** Avoid oversized bundles, unnecessary effects, and unstable object/function props for memoized children. Prefer server rendering/streaming when supported and appropriate.
8. **Test the integration.** Cover state transitions, form validation/submission, navigation, and regressions with component/integration tests; use browser checks for layout, interaction, and console errors when available.

## Review checklist

- Every async surface has loading, empty, error, and success states.
- State lives at the lowest correct owner and is not duplicated across layers.
- Server validation and authorization are not replaced by client logic.
- Components are accessible by keyboard and screen reader.
- Error feedback is visible next to the affected UI, not only logged.
