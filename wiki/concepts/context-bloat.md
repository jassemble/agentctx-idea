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

## Contradictions & Debates

- The optimal context size is unclear — too little context causes the agent to miss project conventions, too much degrades performance. [[stop-using-init-for-agents-md]] shows the balance is empirically measurable but hard to get right.
- [[claude-code-swarms]] argues context bloat is best solved architecturally (multiple agents with focused context) rather than by pruning a single agent's context.
- Model improvements may shift the threshold — what causes bloat today may be fine in future models.

## Related Concepts

- [[agents-md-pattern]] — the file that grows and causes bloat
- [[memory-persistence]] — the trade-off between memory and context size
- [[pink-elephant-problem]] — anchoring bias from irrelevant content in bloated context
- [[token-economics]] — the documentation-level equivalent
- [[curse-of-instructions]] — more context degrades adherence

## Sources

- [[self-improving-coding-agents]] — primary source, section on context optimization
- [[claude-code-swarms]] — "LLMs perform worse as context expands" — not just token limits but attention degradation
- [[stop-using-init-for-agents-md]] — empirical data: redundant AGENTS.md content adds 20%+ token cost