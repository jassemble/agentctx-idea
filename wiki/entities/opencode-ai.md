---
title: "OpenCode"
type: institution
created: 2026-04-16
updated: 2026-04-16
tags:
  - "institution"
  - "agent"
  - "lsp"
---

# OpenCode

**Type**: institution
**First mentioned in**: [[best-practices-ai-agents-subagents-skills-mcp]]

## Overview

Open-source AI coding agent that connects subagents to Language Server Protocol (LSP) servers for real-time diagnostic feedback. Ships with 30+ LSP servers (Java, TypeScript, Go, Rust, Python). Uses two primary agents: Plan (analysis only) and Build (modifies files, uses Plan's output).

## Timeline

- **2026-03-31**: First encountered in [[best-practices-ai-agents-subagents-skills-mcp]] — referenced for LSP integration with agent subagents

## Related Concepts

- [[lsp-for-agents]] — OpenCode's core innovation
- [[planner-worker-model]] — OpenCode's Plan/Build agent separation follows this pattern

## Sources

- [[best-practices-ai-agents-subagents-skills-mcp]] — references OpenCode's LSP integration
