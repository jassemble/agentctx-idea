---
title: "Continuous Coding Loop (Ralph Wiggum Technique)"
category: methodology
created: 2026-04-15
updated: 2026-04-15
tags:
  - "agent-loops"
  - "autonomous-coding"
---

# Continuous Coding Loop (Ralph Wiggum Technique)

**Category**: methodology
**Introduced in**: [[self-improving-coding-agents]]

## Definition

A pattern for autonomous AI coding where development is broken into many small atomic tasks and an AI agent runs in a loop to tackle them one by one. Each iteration spawns a fresh agent process with clean context, implements one task, validates it, commits if tests pass, then resets and repeats.

## Current Understanding

The cycle has six steps:
1. **Pick the next task** from a structured to-do list (e.g., JSON) that isn't done
2. **Implement the task** — write or modify code for that specific feature
3. **Validate the change** — run tests, type checks, or other quality gates
4. **Commit the code** if checks pass
5. **Update task status** and log learnings
6. **Reset agent context** and repeat for the next task

The key insight is that by resetting memory each iteration, the agent avoids accumulating confusion from prior tasks. Each run starts with a fresh, bounded prompt for a single well-defined task, solving the context overflow problem that plagues asking an AI to build a whole feature in one go.

Task granularity is the most important factor. Each task must be small enough to fit in one AI session and have unambiguous pass/fail criteria.

## Contradictions & Debates

> _None identified yet._

## Related Concepts

- [[memory-persistence]] — state across iterations
- [[qa-validation-loops]] — validation step in the cycle
- [[compound-learning]] — learning compoundly across iterations
- [[periodic-refocusing]] — combating drift in long-running loops

## Sources

- [[self-improving-coding-agents]] — primary source, covers the full pattern