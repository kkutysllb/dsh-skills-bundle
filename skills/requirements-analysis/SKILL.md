---
name: requirements-analysis
description: Use this skill when clarifying user needs, business goals, constraints, user roles, workflows, edge cases, and project scope before implementation.
---

# Requirements Analysis

Turn a broad request into buildable, testable requirements before choosing a design.

## Workflow

1. **Identify users and jobs.** Who uses the result, what outcome do they need, and what do they do today? Distinguish the buyer, operator, and end user when they differ.
2. **State the goal and success signal.** Write one paragraph describing the change and how success will be observed. Separate user-visible outcomes from implementation ideas.
3. **Map the primary flow.** List the happy-path steps with inputs, decisions, outputs, and where the result is stored or shown. Include the initial state and the end state.
4. **Probe edge cases.** Cover empty, missing, first-run, slow, offline, duplicate, permission-denied, concurrent, large, and failure-recovery cases. Ask what should happen rather than assuming.
5. **Separate constraints from preferences.** Record fixed deadlines, platforms, compliance, compatibility, performance budgets, and dependencies. Label assumptions explicitly.
6. **Define scope and non-goals.** List what is explicitly out of scope so later implementation does not drift.
7. **Write acceptance criteria.** Use observable statements (`Given / When / Then` or checkbox criteria) that a reviewer can verify without reading the implementation.
8. **List open questions.** Prioritize blockers that change scope or architecture; do not hide unresolved ambiguity inside prose.

## Output template

- Problem and target users
- Goals and measurable success signals
- Primary workflows and edge cases
- Functional requirements (numbered, testable)
- Non-functional requirements and constraints
- Assumptions and dependencies
- Non-goals
- Open questions

## Review checklist

- Requirements describe behavior and outcomes, not guessed implementation.
- Every requirement can be verified by a test, inspection, or user walkthrough.
- Contradictions and missing decisions are surfaced before coding.
- Non-goals and assumptions are explicit.
