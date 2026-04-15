---
title: "AGENTS.md Pattern"
category: methodology
created: 2026-04-15
updated: 2026-04-15
tags:
  - "memory"
  - "persistence"
  - "agent-context"
---

# AGENTS.md Pattern

**Category**: methodology
**Introduced in**: [[self-improving-coding-agents]]

## Definition

A persistent markdown file (commonly named AGENTS.md, though MEMORY.md or CLAUDE.md variants exist) that serves as the agent's long-term semantic memory across loop iterations. It accumulates discoveries, codebase conventions, gotchas, and preferences that guide future agent behavior.

## Current Understanding

Structure AGENTS.md into sections for readability by both humans and AI:
- **Patterns & Conventions:** High-level project patterns (architecture, component locations, API structure)
- **Gotchas:** Things that have tripped the agent up (file dependencies, update order requirements, deprecated APIs)
- **Style/Preferences:** Coding style, lint rules, test patterns
- **Recent Learnings/Changes:** Summaries of recent issues and resolutions

Many AI coding tools (Claude Code, Cursor, Amp) automatically include AGENTS.md or README.md in the prompt context when the agent starts a new iteration. Over time, the file becomes a "treasure trove of hints" that prevents repeated mistakes.

**Real-time feedback technique:** When an agent makes a mistake, correct it and instruct it to record the correction in AGENTS.md before continuing. This was demonstrated by Eric J. Ma as a way to create a persistent record of preferences.

⚠ Unverified: The article mentions AGENTS.md as a community convention. It's unclear whether Claude Code itself auto-includes this file or if this was specific to Amp's implementation. Further verification needed.

## Contradictions & Debates

- Context bloat is the main concern — as AGENTS.md grows, injecting all of it for every task can reduce performance. The mitigation is periodic summarization, archiving obsolete info, and task-specific retrieval over the full file.

## Related Concepts

- [[memory-persistence]] — one of four memory channels
- [[context-bloat]] — the challenge of AGENTS.md growth
- [[compound-learning]] — discovered patterns make future improvements easier
- [[agents-md-hierarchy]] — the proposed three-layer architecture (protocol + persona files + maintenance subagent)
- [[pink-elephant-problem]] — the anchoring bias from irrelevant AGENTS.md content

## Sources

- [[self-improving-coding-agents]] — primary source, describes the pattern extensively
- [[stop-using-init-for-agents-md]] — research showing auto-generated AGENTS.md hurts performance; introduces [[agents-md-hierarchy]] and [[pink-elephant-problem]]
- [[agentic-engine-optimization]] — positions AGENTS.md as the codebase-level analog of llms.txt (docs-level entry point for agents)
- [[code-agent-orchestra]] — AGENTS.md as a quality gate mechanism for compound learning across agent sessions