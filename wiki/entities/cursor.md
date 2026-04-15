---
title: "Cursor"
type: institution
created: 2026-04-15
updated: 2026-04-15
tags:
  - "ai-coding"
  - "multi-agent"
  - "ai-editor"
---

# Cursor

**Type**: institution / product
**First mentioned in**: [[self-improving-coding-agents]]

## Overview

Cursor is an AI-powered code editor that has experimented with scaling autonomous agents on shared codebases. According to their engineering blog, Cursor ran experiments with hundreds of agents working concurrently on the same project using a planner-worker-judge hierarchy. In one notable experiment, they had hundreds of agents building a web browser together, producing over a million lines of code across 1,000+ files in a week.

Key contributions from Cursor's research:
- The planner-worker model: planners read the codebase, decide what to build, and spawn tasks; workers implement without broader context; judges assess completion
- Early shared file-lock approaches failed (agents getting stuck waiting)
- Free-for-all agent systems lead to risk-averse behavior — no single agent feels responsible for hard parts
- Need for periodic fresh restarts to combat drift and tunnel vision in long runs

## Related Concepts

- [[planner-worker-model]]
- [[qa-validation-loops]]

## Sources

- [[self-improving-coding-agents]] — described via Wilson Lin, Cursor engineer
