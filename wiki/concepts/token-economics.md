---
title: "Token Economics"
category: theory
created: 2026-04-15
updated: 2026-04-15
tags:
  - "context"
  - "documentation"
---

# Token Economics

**Category**: theory
**Introduced in**: [[agentic-engine-optimization]]

## Definition

The discipline of managing token counts as a first-class constraint in documentation and agent workflows. Agents have practical context limits (100K–200K tokens); documentation that exceeds these limits risks being truncated, skipped, or causing the agent to hallucinate fallback solutions.

## Current Understanding

Formalized in [[agentic-engine-optimization]] with practical targets:
- Quick start pages: < 15,000 tokens
- Individual API reference pages: < 25,000 tokens
- Conceptual guides: < 20,000 tokens
- Full API references: chunk by resource/endpoint, not by product

The Cisco Secure Firewall API Quick Start Guide (193,217 tokens) is the canonical example of documentation that exceeds agent capacity. When an agent hits an oversized document, it may truncate silently, skip entirely, attempt error-prone chunking, or fall back to parametric knowledge (make something up).

Token counts should be surfaced in llms.txt indexes and as page metadata so agents can make informed context-budget decisions. The principle extends beyond documentation to any context fed to agents — including AGENTS.md files, which [[stop-using-init-for-agents-md]] shows cost 20%+ more in inference tokens when bloated with redundant content.

## Contradictions & Debates

- [[context-bloat]] addresses token economics at the session level; this concept addresses it at the documentation level
- The 4:1 character-to-token ratio is a rough estimate — actual tokenization varies by language and content type

## Related Concepts

- [[context-bloat]] — token economics at the agent session level
- [[context-engineering]] — the broader framework that token economics operationalizes
- [[agentic-engine-optimization]] — the primary application domain
- [[curse-of-instructions]] — more tokens of instruction can degrade, not improve, performance

## Sources

- [[agentic-engine-optimization]] — defines the concept and provides practical targets
- [[stop-using-init-for-agents-md]] — provides empirical data on token cost overhead
