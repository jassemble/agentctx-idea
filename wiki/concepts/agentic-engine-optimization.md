---
title: "Agentic Engine Optimization (AEO)"
category: methodology
created: 2026-04-15
updated: 2026-04-15
tags:
  - "documentation"
  - "agent-discoverability"
---

# Agentic Engine Optimization (AEO)

**Category**: methodology
**Introduced in**: [[agentic-engine-optimization]]

## Definition

The practice of structuring, formatting, and serving technical content so that AI coding agents can actually use it — not just human readers. The analogy is SEO for a different consumer: AI agents that autonomously fetch, parse, and reason over documentation.

## Current Understanding

Formalized by Osmani in [[agentic-engine-optimization]], AEO comprises six layers:

1. **Access control (robots.txt)** — agents check robots.txt before fetching; misconfigurations silently deny access
2. **Discovery (llms.txt)** — a Markdown sitemap for AI agents at `/llms.txt`, kept under 5K tokens
3. **Capability signaling (skill.md)** — declarative description of what an API does, not just how to call it
4. **Content formatting** — Markdown over HTML, consistent heading hierarchies, tables for parameters, front-loaded outcomes
5. **Token surfacing** — expose token counts per page so agents can make informed context decisions
6. **"Copy for AI" button** — UX bridge for developers pasting docs into AI context

Key finding: AI agents compress multi-page navigation into 1-2 HTTP requests, making all client-side analytics invisible. Token count is a first-class documentation metric — a single Cisco API doc at 193K tokens nearly exceeds most agents' context windows.

The AEO stack is an extension of the [[agents-md-pattern]] from codebase-level context to documentation-level discoverability.

## Contradictions & Debates

- Human-centered design assumptions (progressive disclosure, visual hierarchy, interactive examples) break for agent consumers
- Building for agents tends to make documentation better for humans too — the disciplines overlap more than they diverge
- The SEO analogy may be inexact — SEO optimizes for ranking; AEO optimizes for successful task completion

## Related Concepts

- [[llms-txt]] — Layer 2 of the AEO stack
- [[token-economics]] — the constraint that makes AEO necessary
- [[agents-md-pattern]] — the codebase-level analog
- [[agent-skills-pattern]] — Layer 3 (skill.md) uses the same pattern
- [[context-engineering]] — AEO is context engineering applied to documentation

## Sources

- [[agentic-engine-optimization]] — defines the full AEO stack
