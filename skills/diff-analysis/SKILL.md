---
name: diff-analysis
description: Use this skill when analyzing project diffs, task changes, changed hunks, additions/deletions, file-level risk, before/after code comparisons, or review findings that must be grounded in concrete changed lines.
---

# Diff Analysis

Understand what changed before deciding whether it is correct.

## Workflow

1. **Start with the file list.** Classify each changed path by role: production code, tests, fixtures/snapshots, docs, generated artifacts, config/dependencies. Note renames and deletions.
2. **Read hunks with context.** Read surrounding code for every non-trivial hunk, not only added lines. Check whether callers, types, and tests were updated together.
3. **Separate sources of change.** Distinguish intentional project edits from agent scratch files, generated output, and unrelated pre-existing working-tree changes. Never attribute unrelated changes to the task.
4. **Check deleted and moved behavior.** Review removed branches, renamed symbols, dropped exports, and changed defaults as carefully as additions.
5. **Trace cross-file impact.** Follow contract changes through callers and consumers: API/schema/protocol, persistence and migrations, UI state, tests, snapshots, and docs.
6. **Assess risk.** Flag high-risk areas such as auth, data loss, concurrency, external effects, compatibility, and missing tests. Separate blockers from suggestions.
7. **Cite evidence.** Tie each finding to a file path and line or hunk; describe the triggering scenario and expected versus actual behavior. Do not present stale or partial diffs as complete.

## Review checklist

- The summary describes behavior changes, not just a file count.
- Deletions, renames, generated files, and unrelated changes are explicitly accounted for.
- API/data/UI/test/doc impacts are checked consistently.
- Findings are concrete and actionable, with no generic speculation.
- The analysis names what was not verified.
