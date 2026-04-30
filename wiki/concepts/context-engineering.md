---
title: "Context Engineering"
category: methodology
created: 2026-04-15
updated: 2026-04-16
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

## Contradictions & Debates

- [[stop-using-init-for-agents-md]] shows that intuition about what context agents need is often wrong — what seems obviously useful to humans may be noise to the model (Arize AI's optimizer found different optimal instructions).
- The ACE framework ([[ace-framework]]) validates dynamic context over static, but production implementations of adaptive context loading are still rare.
- There's tension between "start fresh each session" and the compound learning value of accumulated context — the right balance depends on task type.
- [[best-practices-ai-agents-subagents-skills-mcp]] adds that MCP servers inject tool definitions into the context window, creating context pollution — multiple servers erode the efficiency gains of specialization via token overhead. This is context engineering at the architecture level: every MCP tool added must justify its context cost.

## Related Concepts

- [[context-bloat]] — context engineering is the solution to context bloat
- [[curse-of-instructions]] — why modular context matters
- [[machine-verifiable-criteria]] — each loaded context should have verifiable criteria
- [[ace-framework]] — research validation that dynamic context outperforms static by 12.3%
- [[agents-md-hierarchy]] — the practical architecture for selective context loading
- [[agentic-engine-optimization]] — context engineering applied to documentation
- [[best-practices-ai-agents-subagents-skills-mcp]] — MCP context pollution and context isolation
- [[token-economics]] — the quantitative constraint that makes context engineering necessary
- [[skill-pattern-tool-wrapper]] — Tool Wrapper pattern is context engineering applied to skill files

## Sources

- [[spec-writing-for-ai-agents]] — detailed section on context engineering and management
- [[stop-using-init-for-agents-md]] — empirical evidence for context engineering via ACE framework and AGENTS.md research
- [[agentic-engine-optimization]] — AEO as context engineering for documentation
- [[context-isolation]] — context engineering at the architecture level (subagent isolation)
- [[prompt-engineering-patterns]] — the operational techniques for crafting effective context
- [[agent-harness-engineering]] — context management as a core harness component; harness engineering as the umbrella discipline