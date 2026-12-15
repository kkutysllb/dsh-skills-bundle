---
name: react-nextjs
description: Use this skill for React and Next.js specifics: client/server component boundaries, hooks placement, hydration, App Router, and data-fetching behavior.
---

# React and Next.js

## Workflow

1. **Decide the rendering boundary first.** Keep data fetching, secrets, and server-only modules on the server. Mark client components only where state, effects, browser APIs, or event handlers require them; keep the client bundle small.
2. **Assign state an owner.** Use local state for local UI, URL/search params for navigational state, server data/cache for remote state, and a shared store only for genuinely shared client state. Derive values instead of duplicating them in effects.
3. **Follow hooks rules.** Hooks run unconditionally at the top level of components/custom hooks. Effects synchronize with external systems; they are not for computing derived state or transforming props.
4. **Design loading, error, empty, and success states together.** Use Suspense/error boundaries or route-level loading/error files where the framework supports them. Do not render stale or misleading UI during failures.
5. **Keep hydration deterministic.** Avoid `Date.now()`, `Math.random()`, browser-only branches, and mismatched locale formatting during initial render. Pass server-rendered values as props or initialize in an effect when unavoidable.
6. **Fetch intentionally.** Deduplicate/cache server requests, parallelize independent awaits, stream or defer where useful, and handle cancellation/stale responses for client fetches.
7. **Preserve accessibility and semantics.** Use real interactive elements, labels, focus management, and keyboard behavior; test reduced-motion paths for animations.
8. **Verify in the browser.** Run typechecks/tests and, for user-visible changes, check the rendered interaction, console errors, and loading/error boundaries.

## Review checklist

- Server/client boundary is minimal and does not leak secrets.
- No effect-driven data copying or unnecessary re-renders.
- Loading, empty, error, and success states are implemented.
- Hydration is stable and browser-only APIs are guarded.
- Accessibility and responsive behavior are checked.
