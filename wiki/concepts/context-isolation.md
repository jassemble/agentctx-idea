---
title: "Context Isolation"
category: methodology
created: 2026-04-16
updated: 2026-04-16
tags:
  - "multi-agent"
  - "architecture"
  - "context-management"
---

# Context Isolation

**Category**: methodology
**Introduced in**: [[best-practices-ai-agents-subagents-skills-mcp]]

## Definition

The architectural practice of giving each agent or subagent its own independent context window, tools, and instructions — so that context noise, errors, and compromises in one agent do not cascade to others. Context isolation is both a safety property and an architectural constraint.

## Current Understanding

Presented in [[best-practices-ai-agents-subagents-skills-mcp]] as Best Practice 2. Two mechanisms in Claude Code:

| | Subagents | Skills |
|---|-----------|--------|
| **What it is** | Separate Claude instance with own context, tools, instructions | Versioned folder (SKILL.md + supporting files) for a specific procedure |
| **Key benefit** | Isolation: output summarised before returning to parent; parallel tasks run simultaneously; each subagent isolated from siblings | Reusability: one PR updates the skill; all agents using it get new behavior; supporting files load on demand |

Key isolation properties:
- Parallel subagents don't share state or context — a misbehaving subagent can't affect siblings
- Output is summarised before returning to parent — prevents context pollution
- But: if task B needs task A's output, they must run sequentially, not in parallel
- Each subagent's `allowed-tools` constrains what it can do independently of its system prompt

The summarization principle: a subagent that returns its full context to the parent defeats the purpose of isolation. Instruct subagents to return a structured summary — findings, status, next action — not raw output.

Real example: QuestDB's open-source repo ships a `review-pr` skill that spawns 8 parallel subagents (correctness, concurrency, performance, resource management, tests, code quality, PR metadata, Rust safety), runs a mandatory verification pass, and outputs a structured report.

## Contradictions & Debates

- Isolation prevents coordination — dependent tasks must run sequentially, reducing parallelism benefits
- Summarization loses detail — the parent's summary may miss nuances a full context dump would preserve
- [[context-bloat]] vs. isolation: one agent with full context may perform better than isolated agents with partial context for highly interconnected tasks

## Related Concepts

- [[subagent-pattern]] — the simplest implementation of context isolation
- [[agent-teams]] — coordinated agents with shared task lists (partial isolation)
- [[context-bloat]] — the problem isolation solves
- [[monolithic-vs-multi-agent-architecture]] — isolation is a key advantage of the multi-agent approach
- [[mcp-security]] — isolation limits blast radius of security compromises

## Sources

- [[best-practices-ai-agents-subagents-skills-mcp]] — primary source, defines isolation with subagent/skill comparison
