---
name: task-decomposition
description: Use this skill when breaking broad coding requests into tasks, task ids, staged work, implementation phases, or independent subtasks.
---

# Task Decomposition

Split complex work into independently verifiable units that preserve ownership boundaries and ordering.

## Workflow

1. **Anchor on the outcome.** Restate the user-visible objective and its acceptance criteria. Every task must trace to them.
2. **Choose the slicing rule.**
   - Prefer vertical slices that deliver one usable behavior through UI/API/service/tests when the feature is user-visible.
   - Split by ownership boundary (engine, API, frontend, persistence, docs) when contracts between layers must land first.
   - Keep unrelated refactors and UI polish separate from core behavior changes.
3. **Assign stable task IDs.** Use short IDs (`T1`, `T2`, or domain keys) and one-sentence outcomes. Avoid generic titles like "backend work".
4. **Record dependencies and parallel safety.** For each task list what must finish first, which files or services it owns, and whether it can run alongside another task without conflicting edits.
5. **Define done per task.** State the expected artifact and verification command or observable behavior. A task without a check is a progress trap.
6. **Order risk first.** Put contract decisions, unknowns, or risky migrations early so later tasks do not build on guesses.
7. **Right-size tasks.** Each task should be small enough to review in one pass and meaningful enough to verify independently. Merge busywork; split tasks that mix unrelated decisions.

## Task card

- ID and title
- Outcome
- Owned files or modules
- Dependencies
- Verification evidence
- Notes or open questions

## Review checklist

- Every task has a clear output and check.
- Dependencies are acyclic and explicit.
- File ownership prevents two parallel workers editing the same area.
- The plan contains no orphan tasks and no hidden "figure it out later" steps.
