---
title: "AGENTS.md Hierarchy"
category: methodology
created: 2026-04-15
updated: 2026-04-15
tags:
  - "agents-md"
  - "architecture"
---

# AGENTS.md Hierarchy

**Category**: methodology
**Introduced in**: [[stop-using-init-for-agents-md]]

## Definition

The architectural proposal that a single monolithic AGENTS.md at the repo root is insufficient for codebases of real complexity. Instead, a three-layer architecture: (1) a protocol/routing file at the root, (2) focused persona/skill files loaded selectively by task type, and (3) a maintenance subagent keeping the protocol file accurate as the codebase evolves.

## Current Understanding

Proposed in [[stop-using-init-for-agents-md]] as the better architecture that "people aren't building yet":

**Layer 1: Protocol file** (what AGENTS.md should actually be) — Not a codebase overview. A routing document. Available personas and when to invoke them. Available skills and what task classes they cover. Available MCP connections and what they're for. Minimum essential repo facts that the agent genuinely cannot discover — and nothing else.

**Layer 2: Focused persona/skill files** — Each loaded selectively based on task type. A UX-focused agent loads different context than a backend agent debugging a data pipeline. Neither loads the other's context. Total context for any given task stays bounded.

**Layer 3: A maintenance subagent** — Whose only job is keeping the protocol file accurate as the codebase evolves. Because documentation rots — real-world AGENTS.md files untouched for months describe dependencies you've replaced and directory structures that have changed.

This architecture directly addresses the [[pink-elephant-problem]] and [[curse-of-instructions]] by ensuring only relevant context enters the agent's attention. It's the AGENTS.md analog of the [[agentic-engine-optimization]] approach to documentation.

## Contradictions & Debates

- No major coding agent currently exposes the lifecycle hooks to make this architecture easy to build
- The ETH Zurich study only tested flat monolithic files — the hierarchical approach hasn't been empirically validated yet
- Simpler projects may not need this level of architectural sophistication

## Related Concepts

- [[agents-md-pattern]] — the existing pattern that this hierarchy refines
- [[ace-framework]] — the research that validates dynamic over static context
- [[pink-elephant-problem]] — the problem hierarchy solves
- [[context-engineering]] — the overarching discipline

## Sources

- [[stop-using-init-for-agents-md]] — proposes the three-layer architecture
