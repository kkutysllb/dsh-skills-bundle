---
name: performance
description: Use this skill when the user asks to improve speed, latency, throughput, memory use, rendering performance, query efficiency, or startup time.
---

# Performance

Improve performance through measurement and targeted changes, not guesses.

## Workflow

1. **Define the metric and target.** Pick the user-visible measure: p50/p95 latency, throughput, time-to-interactive, memory, startup time, query count, or bundle size. State the workload and an explicit budget or baseline.
2. **Measure before changing anything.** Capture a reproducible baseline with the project's benchmark, profiler, trace, or timing harness. Record environment and sample size; separate noise from signal.
3. **Locate the bottleneck.** Follow the critical path. For CPU use sampling profiles; for I/O count round trips, payloads, blocking calls, and missing concurrency; for frontend inspect renders, bundle analysis, and network waterfall; for storage inspect query plans and indexes.
4. **Reduce work first.** Prefer algorithmic/complexity improvements and eliminating unnecessary calls, renders, allocations, or payload over micro-optimizations. Bound user-sized collections and batch I/O.
5. **Cache deliberately.** Define cache keys, invalidation, memory bounds, and correctness under mutation. Do not add caching when it only hides an avoidable call.
6. **Preserve behavior.** Keep error handling, cancellation, ordering, and permissions intact. Avoid sync I/O in hot paths.
7. **Re-measure and guard.** Compare against the same baseline and add a test, benchmark, or budget check where the project supports one. Report measured numbers and remaining bottlenecks.

## Review checklist

- Every optimization has before/after evidence.
- No unbounded loops, queries, or in-memory collections on user-sized data.
- Async work does not serialize independent operations accidentally.
- Caches have explicit ownership and invalidation.
- Frontend changes avoid unstable props, redundant effects, and oversized client bundles.
