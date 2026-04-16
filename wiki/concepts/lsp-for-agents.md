---
title: "LSP for Agents"
category: tool
created: 2026-04-16
updated: 2026-04-16
tags:
  - "agent-architecture"
  - "tooling"
  - "feedback-loop"
---

# LSP for Agents

**Category**: tool
**Introduced in**: [[best-practices-ai-agents-subagents-skills-mcp]]

## Definition

The practice of connecting AI coding subagents to Language Server Protocol (LSP) servers, so that when a subagent edits a file, it receives real-time diagnostics (type errors, undefined variables, missing methods) — the same feedback an IDE gives a human developer.

## Current Understanding

Implemented by [OpenCode](https://opencode.ai/), an open-source AI coding agent. When a subagent edits a file, OpenCode queries the LSP server and feeds the diagnostics back into the agent's context. It can also query symbols, navigate to definitions, and inspect call hierarchies and AST structure.

OpenCode ships with 30+ LSP servers (Java, TypeScript, Go, Rust, Python, etc.) and uses two primary agents: **Plan** (analysis only) and **Build** (modifies files, uses Plan's output). Further subagents can be invoked by either or directly by the user.

The architectural principle: precise specs give the agent clear intent; LSP gives it structural feedback on what it generates. Both reduce the gap between "agent generated something" and "agent generated the right thing."

This is analogous to [[qa-validation-loops]] but at the type-checking level rather than the test level. It provides machine-verifiable feedback ([[machine-verifiable-criteria]]) from the language toolchain rather than from test suites.

## Contradictions & Debates

- LSP feedback adds to the context window — the tradeoff between diagnostic richness and [[context-bloat]] is unresolved
- Only works for languages with mature LSP servers

## Related Concepts

- [[qa-validation-loops]] — testing as first-class citizen in agent loops
- [[machine-verifiable-criteria]] — boolean pass/fail evaluation criteria
- [[context-bloat]] — managing growing context
- [[continuous-coding-loop]] — the loop architecture that LSP feedback enhances

## Sources

- [[best-practices-ai-agents-subagents-skills-mcp]] — introduces OpenCode's LSP integration
