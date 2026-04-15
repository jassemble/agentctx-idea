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

This directly addresses the [[continuous-coding-loop]] requirement that each task fit in one AI session and have unambiguous pass/fail criteria. The task explosion pattern makes that requirement operational.

## Contradictions & Debates

- 8-15 tasks per PRD seems like a lot of overhead for simple features. It's unclear whether this granularity is always beneficial or if it sometimes over-engineers simple changes.

## Related Concepts

- [[machine-verifiable-criteria]] — each exploded task uses verifiable criteria
- [[continuous-coding-loop]] — the loop that processes exploded tasks
- [[compound-pipeline]] — Phase 2 of the pipeline produces exploded tasks

## Sources

- [[compound-product-repo]] — primary source, tasks SKILL.md is dedicated to this pattern