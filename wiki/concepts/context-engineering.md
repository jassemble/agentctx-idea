---
title: "Context Engineering"
category: methodology
created: 2026-04-15
updated: 2026-04-15
tags:
  - "context-management"
  - "prompt-engineering"
  - "llm"
---

# Context Engineering

**Category**: methodology
**Introduced in**: [[spec-writing-for-ai-agents]]

## Definition

The practice of managing, structuring, and optimizing the context fed to AI agents — delivering only the relevant information needed for a specific task while maintaining access to the full knowledge base on demand. Encompasses spec summaries, modular prompts, RAG, and subagent delegation.

## Current Understanding

Key techniques:
- **Context summaries**: Build a hierarchical TOC with one-line summaries per section. The agent can navigate the "mental map" and load specifics on demand
- **Modular prompts**: Split the spec into component files (e.g., `SPEC_backend.md`, `SPEC_frontend.md`) and feed only the relevant slice for each task
- **Start fresh each session**: Clear context when switching between major features. Begin new sessions to avoid carrying stale information
- **RAG**: Embed spec sections and retrieve the most relevant parts dynamically based on the current task, rather than providing everything upfront
- **Subagents**: Give each subagent its own context window limited to its expertise area, with results returned to a main orchestrator
- **TODO-as-spec**: Use `// TODO` comments as mini-specs for small tasks, keeping focus narrow

The [[curse-of-instructions]] is the primary motivation: as more instructions or data pile into the prompt, the model's adherence to each one drops significantly. GPT-4 and Claude both struggle when asked to satisfy many requirements simultaneously.

## Related Concepts

- [[context-bloat]] — context engineering is the solution to context bloat
- [[curse-of-instructions]] — why modular context matters
- [[machine-verifiable-criteria]] — each loaded context should have verifiable criteria

## Sources

- [[spec-writing-for-ai-agents]] — detailed section on context engineering and management