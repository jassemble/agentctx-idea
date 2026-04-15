---
title: "Context Bloat"
category: phenomenon
created: 2026-04-15
updated: 2026-04-15
tags:
  - "context-window"
  - "optimization"
  - "persistence"
---

# Context Bloat

**Category**: phenomenon
**Introduced in**: [[self-improving-coding-agents]]

## Definition

The problem where accumulated context files (AGENTS.md, progress logs, task state) grow so large that injecting all of them into every agent prompt degrades performance, increases cost, and causes the model to ignore or miss instructions.

## Current Understanding

As AGENTS.md and progress.txt accumulate hundreds of lines over many iterations, they can exceed or crowd the model's context window. Solutions:
- **Summarize older content:** Prompt the agent to extract key points from progress logs and store compressed summaries
- **Divide and conquer context:** Use task ID or keywords to only show relevant parts of logs or code for the current task
- **Archival strategy:** Move obsolete info from AGENTS.md to an archive file, keeping only active tips in the main file
- **Task-specific retrieval:** Split AGENTS.md into multiple topical files and only include sections relevant to the current task

**Key insight:** The model already has general knowledge from training. Don't feed it documentation for React, common libraries, etc. Only include project-specific details that the model couldn't know from its training data.

## Related Concepts

- [[agents-md-pattern]] — the file that grows and causes bloat
- [[memory-persistence]] — the trade-off between memory and context size

## Sources

- [[self-improving-coding-agents]] — primary source, section on context optimization