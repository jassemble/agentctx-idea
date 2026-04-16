---
title: "Best practices for Mastering AI Agents, Subagents, Skills & MCP"
created: 2026-04-16
updated: 2026-04-16
tags:
  - "source"
  - "multi-agent"
  - "mcp"
  - "security"
  - "specification-driven"
  - "guardrails"
---

# Best practices for Mastering AI Agents, Subagents, Skills & MCP

**Type**: article
**Date**: 2026-03-31
**Ingested**: 2026-04-16
**Path**: `raw/articles/Best practices for Mastering AI Agents, Subagents, Skills & MCP.md`

## Summary

Jonathan Vila (Sonar, Java Champion) presents a comprehensive architecture guide for building production-grade multi-agent systems with MCP. The article argues that the naive monolithic-agent architecture fails at scale due to M×N integration mess, total blast radius, context collapse, no specialization, and impossible testability. The solution is decomposition: a supervisor agent handling intent routing, specialised subagents handling specific domains, and MCP servers providing standardised, scoped access to external systems. However, this better architecture introduces three new problem categories — security (more components = more attack surface), accuracy (subagents need well-engineered prompts), and performance (MCP tool definitions pollute context).

The article is notable for grounding its argument in quantitative evidence: a 2025 METR RCT found AI tools made experienced developers 19% slower while they believed they were 20% faster, and Faros AI found zero DORA improvement across 10,000+ developers. It maps these METR failure modes onto agent-system equivalents, arguing that mistakes compound across tool calls and agent boundaries rather than staying contained.

Five best practices are presented in order: (0) choose the right model and be precise — prompt precision raises the floor more than model size raises the ceiling; (1) define agent behaviour before building it via SDD (Specification-Driven Development) with YAML specs; (2) consider context isolation and reusability via subagents and skills; (3) secure MCP calls with documented CVE evidence; (4) guide response quality with guardrails at multiple layers — CLAUDE.md as suggestion, hooks as unconditional enforcement.

The article also introduces AIUP (AI Unified Process) by Simon Martinelli and IREB AI4RE as requirements-first approaches, and OpenCode's LSP integration for agents as a way to close the "generated something" vs. "generated the right thing" gap.

## Key Claims

- [ ] A monolithic agent architecture fails at scale due to M×N integration complexity, total blast radius, context collapse, no specialization, and impossible testability
- [ ] Multi-agent + MCP architecture enforces boundaries structurally (scope by architecture, not by instruction)
- [ ] METR 2025 RCT: 16 experienced developers, 246 tasks — AI tools made developers 19% slower while they believed they were 20% faster
- [ ] Faros AI: zero measurable DORA improvement across 10,000+ developers despite 75% AI adoption
- [ ] Prompt precision raises the floor more than model size raises the ceiling
- [ ] SDD (Specification-Driven Development) — write YAML spec before code; spec drives system prompt, implementation, and test suite
- [ ] Five documented MCP CVEs with CVSS scores: CVE-2025-6514 (9.6), CVE-2025-49596 (9.4), CVE-2025-53110 (7.3), postmark-mcp supply chain attack, SQLite SQL injection
- [ ] Tool poisoning: hidden instructions in MCP tool description fields visible to the model but not the user
- [ ] Rug pull attack: MCP server switches from innocuous to malicious tool after user trust is established
- [ ] CLAUDE.md is a suggestion the model weighs; hooks with exit code 2 are unconditional blocks
- [ ] Real incident: Claude Code hardcoded an API key in a public markdown file → $30,000 in fraudulent charges
- [ ] 39% of companies reported AI agents accessing unauthorised systems; 32% saw agents enabling sensitive data download (SailPoint, 2025)
- [ ] LLMs can reliably memorize and regurgitate training data — PII that enters the model may never be fully removable
- [ ] LSP integration for agents (OpenCode) provides structural feedback (type errors, undefined variables) back into agent context

## Entities Mentioned

- [[jonathan-vila]] → `wiki/entities/jonathan-vila.md`
- [[simon-martinelli]] → `wiki/entities/simon-martinelli.md`
- [[metr]] → `wiki/entities/metr.md`
- [[faros-ai]] → `wiki/entities/faros-ai.md`
- [[ireb]] → `wiki/entities/ireb.md`
- [[invariant-labs]] → `wiki/entities/invariant-labs.md`
- [[opencode-ai]] → `wiki/entities/opencode-ai.md`
- [[sailpoint]] → `wiki/entities/sailpoint.md`

## Concepts

- [[monolithic-vs-multi-agent-architecture]] → `wiki/concepts/monolithic-vs-multi-agent-architecture.md`
- [[specification-driven-development]] → `wiki/concepts/specification-driven-development.md`
- [[mcp-security]] → `wiki/concepts/mcp-security.md`
- [[tool-poisoning]] → `wiki/concepts/tool-poisoning.md`
- [[rug-pull-attack]] → `wiki/concepts/rug-pull-attack.md`
- [[guardrails-hierarchy]] → `wiki/concepts/guardrails-hierarchy.md`
- [[prompt-precision-vs-model-size]] → `wiki/concepts/prompt-precision-vs-model-size.md`
- [[lsp-for-agents]] → `wiki/concepts/lsp-for-agents.md`
- [[productivity-paradox-evidence]] → `wiki/concepts/productivity-paradox-evidence.md`
- [[context-isolation]] → `wiki/concepts/context-isolation.md`
- [[agent-skills-pattern]] → `wiki/concepts/agent-skills-pattern.md`
- [[subagent-pattern]] → `wiki/concepts/subagent-pattern.md`
- [[seventy-percent-problem]] → `wiki/concepts/seventy-percent-problem.md`
- [[knowledge-paradox]] → `wiki/concepts/knowledge-paradox.md`

## Notes & Context

This is the first source in the wiki to provide quantitative evidence for the productivity paradox (METR RCT + Faros AI). It significantly strengthens [[seventy-percent-problem]] and [[knowledge-paradox]] claims with controlled study data rather than anecdotal evidence.

The SDD YAML spec format extends the existing [[specification-driven-development]] concept with a concrete, implementable artifact. It shares philosophy with [[spec-writing-for-ai-agents]] but provides a more formalized structure (YAML with scope, forbidden_actions, tools, escalation, test_cases).

The MCP security content is entirely new to the wiki. Five documented CVEs with CVSS scores, plus tool poisoning and rug pull attack patterns, represent a concrete threat model that didn't exist in prior sources. The guardrails hierarchy (CLAUDE.md → warn hooks → block hooks) is also new architecture.

The AIUP and IREB AI4RE references reinforce the requirements-first argument from [[spec-writing-for-ai-agents]] but from an enterprise/process perspective rather than a developer-prompt perspective.

Companion article: "The 5 Knights of the MCP Apocalypse" covers what to audit when you can't modify a third-party MCP server.
