---
name: typescript
description: Use this skill for TypeScript typing, strictness errors, generics, React prop types, API contracts, discriminated unions, and type-safe refactors.
---

# TypeScript

Use the type system to encode real contracts at module and wire boundaries without making code harder to read.

## Workflow

1. **Type the boundary, trust the interior.** Parse untrusted input (wire, file, storage, model/tool arguments) into validated types; inside typed same-process code rely on the compiler rather than redundant runtime checks.
2. **Choose the narrowest honest type.** Prefer unions of literals and discriminated unions over loose string/boolean flags. Use `unknown` for unparsed data; avoid `any` and unexplained non-null assertions (`!`).
3. **Handle absence explicitly.** Model `undefined` vs `null` deliberately. With `exactOptionalPropertyTypes`, omit optional properties instead of assigning `undefined`; avoid truthiness checks that collapse valid `0`, `''`, and `false`.
4. **Make generics earn their place.** Use a type parameter when it links inputs to outputs (e.g. `Promise<T>`, result wrappers); avoid generic wrappers that erase domain meaning.
5. **Keep unions closed where they are closed.** Exhaustively switch on discriminants; use `never` checks for internal closed unions and documented fallbacks for extensible maps.
6. **Model failure in types.** Use discriminated result/error shapes instead of throwing untyped values across boundaries. Preserve error codes for consumers.
7. **Keep compile faces clean.** Respect host/client and source/artifact boundaries; do not import server-only modules into client-safe files. Follow the project's project-reference configuration.
8. **Refactor from the compiler.** Change the contract first, then let compiler errors enumerate consumers and update them together. Add type-level or runtime tests for tricky narrowing when useful.

## Review checklist

- Untrusted values are parsed/validated at the boundary; internal code trusts types.
- No unexplained `any`, unsafe cast, or non-null assertion.
- Optional properties are handled under strict flags; no truthiness bugs for `0`/`''`/`false`.
- Error and absent states are representable in the return type.
- Public exported types and JSDoc stay in sync.
