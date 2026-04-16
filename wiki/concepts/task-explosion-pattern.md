---
title: "Task Explosion Pattern"
category: methodology
created: 2026-04-15
updated: 2026-04-15
tags:
  - "autonomous-coding"
  - "task-decomposition"
  - "specification"
---

# Task Explosion Pattern

**Category**: methodology
**Introduced in**: [[compound-product-repo]]

## Definition

The practice of decomposing each high-level task from a PRD into 8-15 (not 3-5) granular, machine-verifiable sub-tasks, where each sub-task does exactly one thing, has no more than 3-5 boolean acceptance criteria, and is completable in a single agent context window.

## Current Understanding

Core rules from the Tasks Skill:
- **One concern per task**: Navigation is a task. Checking for errors is a different task. Testing an input field is yet another.
- **Investigation ≠ implementation**: Never combine "find the problem" with "fix the problem" in one task. First tasks explore and log findings; later tasks implement based on those findings.
- **Dependency ordering**: Investigation tasks (priority 1-3) run first, schema changes (priority 4-5), backend logic (6-7), UI components (8-9), verification tasks (10+).
- **Right-sized tasks**: Check one configuration file. Test one user interaction. Verify one redirect. Change one prop. Add one CSS rule.
- **Too big**: "Test the entire signup flow" must split into: load page, test inputs, test submit, test redirect, test mobile.
- **Too big**: "Fix the bug" splits into: identify file, make change, verify change, test regression.

The pattern was illustrated by a concrete example: a single vague task ("Fix signup page with 0% conversion") was exploded into 10 granular tasks, each with specific boolean pass/fail criteria.

### Investigation vs. Implementation Separation

A core principle is that you must **never combine "find the problem" with "fix the problem" in a single task**. These are fundamentally different cognitive operations — one is exploratory, the other is surgical — and mixing them produces vague acceptance criteria that an agent cannot evaluate as boolean pass/fail.

The concrete pattern from the Tasks Skill:

- **T-001 (Investigation)**: "Check Clerk SignUp component configuration" — criteria are all observational: does the file exist, does it contain the expected component, what are the prop values? Findings are logged to the task's `notes` field.
- **T-002 (Investigation)**: "Check middleware auth configuration" — again purely observational: does the middleware file exist, what are the public routes, is the target route unblocked?
- **T-008 (Implementation)**: "Implement fix based on findings" — only runs after T-001 through T-007, reviews their accumulated notes, and makes a targeted code change. Criteria are concrete: typecheck passes, tests pass.

This separation ensures that investigation tasks always succeed (they observe and record), and implementation tasks have clear inputs (the notes from prior tasks) rather than open-ended mandates.

### What Makes a Task "Too Big"

The SKILL.md provides explicit heuristics for recognizing oversized tasks:

- **"Test the entire signup flow"** is too big — split into: load page, test inputs, test submit, test redirect, test mobile (5 tasks).
- **"Fix the bug"** is too big — split into: identify file, make change, verify change, test regression (4 tasks).
- **"Add authentication"** is too big — split into: schema, middleware, login UI, session handling (4 tasks).
- Any task combining vague verbs ("Test signup flow and fix issues") with mixed investigation/implementation criteria is a red flag.

A right-sized task does exactly one of: check one config file, test one user interaction, verify one redirect, change one prop value, add one CSS rule, or test one viewport size. Each must be completable in one agent context window (~one iteration).

### Priority Ordering

The SKILL.md prescribes a strict dependency-based priority sequence:

| Phase | Priority Range | Purpose |
|-------|---------------|---------|
| Investigation tasks | 1-3 | Understand before changing |
| Schema/database changes | 4-5 | Data layer first |
| Backend logic changes | 6-7 | Business logic next |
| UI component changes | 8-9 | Presentation layer |
| Verification tasks | 10+ | Confirm everything works |

Lower priority number means executed first. This ordering ensures agents never attempt fixes before understanding the problem, and never build UI before the backend exists.

This directly addresses the [[continuous-coding-loop]] requirement that each task fit in one AI session and have unambiguous pass/fail criteria. The task explosion pattern makes that requirement operational.

## Contradictions & Debates

- 8-15 tasks per PRD seems like a lot of overhead for simple features. It's unclear whether this granularity is always beneficial or if it sometimes over-engineers simple changes.

## Related Concepts

- [[machine-verifiable-criteria]] — each exploded task uses verifiable criteria
- [[continuous-coding-loop]] — the loop that processes exploded tasks
- [[compound-pipeline]] — Phase 2 of the pipeline produces exploded tasks

## Sources

- [[compound-product-repo]] — primary source, tasks SKILL.md is dedicated to this pattern; provides the investigation vs. implementation separation principle, task sizing heuristics, and priority ordering rules (investigation → schema → backend → UI → verification)