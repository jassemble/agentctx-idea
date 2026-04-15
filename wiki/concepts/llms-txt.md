---
title: "llms.txt"
category: tool
created: 2026-04-15
updated: 2026-04-15
tags:
  - "documentation"
  - "agent-discoverability"
---

# llms.txt

**Category**: tool
**Introduced in**: [[agentic-engine-optimization]]

## Definition

A flat, Markdown-formatted file hosted at `yourdomain.com/llms.txt` that provides a structured directory of documentation for AI agents. Functions as a sitemap for AI agents, analogous to sitemap.xml for search crawlers.

## Current Understanding

Introduced in [[agentic-engine-optimization]] as Layer 2 of the AEO stack. A well-formed llms.txt includes descriptions that tell the agent what it will find (not just page names), token counts per page where useful, organization by task (not product hierarchy), and is kept under 5,000 tokens itself.

The file addresses the discoverability problem: even if agents can access content, they need to find the right content without crawling the entire site. llms.txt provides the index that lets agents make informed context-budget decisions before committing to a full page read.

## Contradictions & Debates

- The spec is emerging and not yet standardized — different implementations may vary
- Whether agents will reliably check for llms.txt before crawling is still uncertain

## Related Concepts

- [[agentic-engine-optimization]] — the framework llms.txt belongs to
- [[token-economics]] — llms.txt helps agents manage their token budget
- [[agents-md-pattern]] — analogous concept at the codebase level (AGENTS.md = entry point for repo, llms.txt = entry point for docs)

## Sources

- [[agentic-engine-optimization]] — defines the spec and usage
