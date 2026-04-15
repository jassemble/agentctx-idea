---
title: "Agentic Engine Optimization (AEO)"
type: article
created: 2026-04-15
updated: 2026-04-15
tags:
  - "aeo"
  - "documentation"
  - "agent-discoverability"
---

# Agentic Engine Optimization (AEO)

**Type**: article
**Date**: 2026-04-11
**Ingested**: 2026-04-15
**Path**: `raw/articles/Agentic Engine Optimization (AEO).md`

## Summary

Osmani introduces **Agentic Engine Optimization (AEO)** — the practice of structuring technical documentation so AI coding agents can actually use it, not just human readers. Drawing an analogy to SEO, AEO addresses a new audience: AI agents that fetch, parse, and reason over documentation via HTTP, often invisible to traditional analytics. The article presents a six-layer AEO stack: (1) access control via robots.txt, (2) discovery via llms.txt, (3) capability signaling via skill.md, (4) content formatting for agent parsing, (5) token surfacing, and (6) "Copy for AI" UX bridges. A key finding: a single Cisco API doc at 193K tokens nearly exhausts most agents' entire context window, making **token count a first-class documentation metric**. The article also catalogs the distinct HTTP fingerprints of nine major AI coding agents (Claude Code, Cursor, Cline, Aider, etc.), enabling teams to segment AI traffic in their analytics.

## Key Claims

- [ ] AI agents read documentation fundamentally differently from humans (single GET vs. multi-page browsing)
- [ ] Token count is now a first-class documentation metric; pages exceeding ~30K tokens risk being truncated or skipped
- [ ] llms.txt functions as a sitemap for AI agents, analogous to sitemap.xml for search crawlers
- [ ] skill.md signals what an API can do (declarative capabilities), not just how to call it
- [ ] AGENTS.md is becoming the default entry point for AI agents exploring a codebase (like README.md for humans)
- [ ] Nine major AI coding agents have distinct HTTP fingerprints detectable in server logs
- [ ] Most documentation analytics are blind to AI agent traffic — zero scroll depth, zero time-on-page, zero UI interactions
- [ ] A Cisco API doc at 193K tokens nearly exceeds most agents' entire usable context window

## Entities Mentioned

- [[addy-osmani]] → `wiki/entities/addy-osmani.md`
- [[cisco-devnet]] → `wiki/entities/cisco-devnet.md`

## Concepts

- [[agentic-engine-optimization]] → `wiki/concepts/agentic-engine-optimization.md`
- [[llms-txt]] → `wiki/concepts/llms-txt.md`
- [[token-economics]] → `wiki/concepts/token-economics.md`
- [[agents-md-pattern]] → `wiki/concepts/agents-md-pattern.md`
- [[agent-skills-pattern]] → `wiki/concepts/agent-skills-pattern.md`

## Notes & Context

This article introduces an entirely new domain to the wiki: **documentation optimization for AI consumers**. The llms.txt and skill.md concepts are practical extensions of the [[agents-md-pattern]] — AGENTS.md operates at the codebase level, while llms.txt/skill.md operate at the documentation/API level. The token economics concerns directly connect to [[context-bloat]] and [[context-engineering]] — the same principle of bounded context that applies within an agent session applies to documentation pages. The AEO stack is a concrete implementation of [[agentic-engineering]] principles applied to the documentation layer.
