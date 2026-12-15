---
name: debug
description: Use this skill when the user reports a bug, error, crash, or unexpected behavior in code. Trigger on requests like "debug this", "fix this bug", "why is this erroring", "something is wrong", "it's not working", "investigate this issue", or when a stack trace, error message, or test failure is shared. Also trigger when the user asks to diagnose flaky tests, performance problems, or memory leaks.
---

# Debug Skill

## Overview

Find the root cause before proposing fixes. Random changes waste time, hide the real defect, and create new bugs. Move from symptom to root cause through evidence-gathering, comparison with working code, and minimal hypothesis tests.

**Iron law:** no fix without a root-cause investigation first. A symptom fix is not a fix.

Use this for any technical issue: failed tests, production bugs, unexpected behavior, build failures, integration errors, flaky tests, performance regressions, or memory growth.

## Phase 1: Root-cause investigation

1. **Read the error completely.** Read the full message, stack trace, error code, and surrounding logs before touching code. Note file paths, line numbers, and state at failure.
2. **Reproduce consistently.** Find the smallest reliable reproduction: a failing test, script, or exact steps. Record environment, versions, config, and timing. If you cannot reproduce, collect more evidence instead of guessing.
3. **Check recent changes.** Run `git log --oneline -20` and inspect relevant diffs. Look for new dependencies, config changes, environment differences, and recent refactors.
4. **Gather evidence across components.** For multi-layer systems (UI → API → service → database, or CI → build → signing), instrument each boundary with what enters, what exits, and what state changed. Run once to learn which layer fails, then investigate that layer. Do not add more than the minimum temporary instrumentation.
5. **Trace data flow backward.** Follow the bad value or state from the failure point to where it originated, then fix at the source. For deep call chains use `references/root-cause-tracing.md`. For test-order pollution use `references/find-polluter.sh`.

## Phase 2: Pattern analysis

1. **Find a working example** in the same codebase for a similar flow.
2. **Read the reference completely** when following an existing implementation or specification. Do not skim and adapt from memory.
3. **List every meaningful difference** between working and broken paths, including config, initialization order, input, and dependencies.
4. **Check assumptions** about environment, scheduling, defaults, and inherited state.

## Phase 3: Hypothesis and minimal test

1. State one specific hypothesis: "X is the root cause because Y evidence."
2. Identify what observation would confirm or refute it.
3. Change one variable or add a minimal diagnostic. Prefer a failing test when the harness supports it.
4. If the hypothesis fails, return to Phase 1 with the new evidence. Do not stack speculative fixes.
5. After three failed fixes, stop and question the architecture or your model of the problem. Repeated fixes that reveal new problems in different places usually indicate a wrong assumption, not a missing patch. Explain the evidence and involve the user before a fourth attempt.

## Phase 4: Implement and verify

1. **Create a failing regression test** where feasible (core `test-driven-development` covers the test-first workflow). The test must fail before the fix and pass after it.
2. **Implement the smallest root-cause fix.** No opportunistic refactors, unrelated cleanups, or multiple fixes at once.
3. **Verify:** run the focused test, the relevant broader suite, and the real reproduction path. Confirm the symptom is gone without hiding failures.
4. **Check for siblings.** Search for the same pattern in analogous code and fix only what shares the confirmed cause.
5. **Review the final diff.** Remove debug logging, temporary files, and probes. Keep the fix and its test.
6. **Use `verification-before-completion`** before reporting success. State the actual commands and outcomes.

For failures that remain timing-dependent after investigation, replace arbitrary sleeps with condition-based waits (`references/condition-based-waiting.md`) and add validation at the right layers (`references/defense-in-depth.md`). Do not mislabel an uninvestigated issue as "environmental".

## Supporting references

- `references/root-cause-tracing.md` — backward tracing from a deep symptom to its original trigger, including bisection.
- `references/defense-in-depth.md` — layered validation after the root cause is known.
- `references/condition-based-waiting.md` — deterministic waiting for async conditions instead of fixed sleeps.
- `references/condition-based-waiting-example.ts` — event-based wait helpers.
- `references/find-polluter.sh` — bisect a test suite to find a state polluter.

## Bug-class quick checks

- **Null/undefined**: trace origin; validate at boundaries; prefer explicit empty values over sentinel nulls.
- **Off-by-one**: check inclusive/exclusive bounds, indexing basis, and empty input.
- **Concurrency**: inspect shared mutable state, lock ordering, async interleavings, and re-entrancy.
- **Types/coercion**: verify runtime parsing at boundaries; TypeScript types do not validate untrusted input.
- **State leaks**: test isolation, module globals, timers, subscriptions, and disposal.

## Anti-patterns

- Shotgun debugging: changing several things at once without a hypothesis.
- Symptom masking: catching or silencing an error without understanding why it happens.
- "Quick fix now, investigate later": the investigation never becomes cheaper.
- Skipping the regression test because "it's obvious".
- Adding a fourth fix after three failed attempts without revisiting the architecture.
