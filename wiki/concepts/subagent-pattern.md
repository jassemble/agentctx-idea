---
title: "Subagent Pattern"
category: methodology
created: 2026-04-15
updated: 2026-04-16
tags:
  - "multi-agent"
  - "delegation"
---

# Subagent Pattern

**Category**: methodology
**Introduced in**: [[code-agent-orchestra]]

## Definition

The simplest multi-agent pattern: a parent orchestrator uses the Task tool to spawn specialized child agents for focused work. Each subagent has its own context window but reports results back to a single parent. Subagents cannot communicate with each other.

## Current Understanding

Covered in [[code-agent-orchestra]] as Pattern 1 and in [[claude-code-swarms]] as the contrast to agent teams. Key properties:
- **Context isolation per agent** — each subagent only sees its own scope
- **Parallel execution** — independent subagents run simultaneously
- **Manual dependency management** — the parent must coordinate sequencing
- **No peer messaging** — subagents can't communicate directly
- **Cost-neutral** — roughly equivalent total token usage to a single agent

Pro-tip: hierarchical subagents (teams of teams) prevent context fragmentation. Instead of spawning 6 subagents from the orchestrator, spawn 2 feature leads that each spawn their own specialists. This mimics real engineering organizations.

[[best-practices-ai-agents-subagents-skills-mcp]] adds explicit best practices for subagents:
- **One subagent, one concern** — if it needs a long system prompt covering multiple domains, split it
- **Constrain allowed-tools explicitly** — enforce scope at the tool level, not just the system prompt; the model can't be prompted out of a tool it was never given
- **Isolation is a security boundary** — a compromised subagent cannot read siblings' context or inject into their results; don't work around this isolation
- **Only parallelize truly independent tasks** — forcing parallelism on dependent tasks produces silent coordination failures
- **Scope file access per subagent** — broad file access in a parallel subagent means a single prompt injection can affect the entire codebase
- **Summarise, don't dump** — a subagent that returns full context to the parent defeats isolation; return structured summaries

## Contradictions & Debates

- Subagents vs. agent teams: subagents are simpler but lack coordination primitives; agent teams add shared task lists and peer messaging at higher token cost
- [[claude-code-swarms]] provides a direct comparison table

## Related Concepts

- [[agent-teams]] — the more sophisticated pattern with coordination
- [[conductor-to-orchestrator-shift]] — the paradigm that makes subagents necessary
- [[planner-worker-model]] — a specific subagent architecture
- [[orchestration-tiers]] — subagents are Tier 1

## Sources

- [[code-agent-orchestra]] — defines Pattern 1 with Link Shelf demo
- [[claude-code-swarms]] — contrasts subagents with agent teams
- [[best-practices-ai-agents-subagents-skills-mcp]] — six subagent best practices and security properties
