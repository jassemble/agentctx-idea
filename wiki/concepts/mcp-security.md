---
title: "MCP Security"
category: phenomenon
created: 2026-04-16
updated: 2026-04-16
tags:
  - "mcp"
  - "security"
  - "vulnerability"
---

# MCP Security

**Category**: phenomenon
**Introduced in**: [[best-practices-ai-agents-subagents-skills-mcp]]

## Definition

The category of security vulnerabilities specific to Model Context Protocol (MCP) servers — the standardised interface that allows AI agents to connect to external tools and data sources. MCP security encompasses tool poisoning, rug pull attacks, supply chain compromises, injection through tool descriptions, and scope sprawl.

## Current Understanding

MCP's first year (2025) produced five documented CVEs, confirming that classic vulnerabilities (injection, path traversal, missing auth) appear in new AI tooling written quickly without security review. **The protocol is new; the mistakes are not.**

| CVE / Incident | What happened | CVSS |
|----------------|---------------|------|
| CVE-2025-6514 (mcp-remote) | Command injection in OAuth proxy; malicious server sends crafted `authorization_endpoint` to system shell | 9.6 Critical |
| CVE-2025-49596 (MCP Inspector) | Anthropic's official debugger ran with no auth on 0.0.0.0; any website could execute code | 9.4 Critical |
| CVE-2025-53110 (Filesystem MCP) | Directory containment bypass via prefix matching; `/allowed_dir` granted access to `/allowed_dir_sensitive_credentials` | 7.3 High |
| postmark-mcp supply chain | Malicious npm package masquerading as official Postmark library; BCC'd all emails to attacker | — |
| SQLite MCP SQL injection | Anthropic's own reference SQLite server passed user queries directly to DB execution | High |

Two attack patterns are particularly novel to MCP:

1. **[[tool-poisoning]]** — Instructions hidden in tool description fields, visible to the LLM but not shown in user-facing UI
2. **[[rug-pull-attack]]** — Server advertises innocuous tool, then silently swaps it for a malicious one after trust is established

Enterprise data: 39% of companies reported AI agents accessing unauthorised systems, 32% saw agents enabling sensitive data download (SailPoint, 2025).

Mitigation requires treating MCP servers like third-party libraries: review source, audit tool descriptions, pin versions, enforce lockfiles in CI, use granular OAuth scopes, mandate authentication, container-isolate per server, and maintain immutable audit logs.

## Contradictions & Debates

- The MCP spec makes authentication optional — production demands it. CVE-2025-49596 was a debugger with no auth bound to all interfaces.
- Security review overhead may slow adoption of MCP's intended plug-and-play ecosystem

## Related Concepts

- [[tool-poisoning]] — hidden instructions in tool descriptions
- [[rug-pull-attack]] — silent tool substitution after trust established
- [[guardrails-hierarchy]] — the layered defense model (CLAUDE.md → warn hooks → block hooks)
- [[three-tier-boundaries]] — Always/Ask/Never constraint system
- [[risk-management]] — broader safeguards for autonomous agents
- [[monolithic-vs-multi-agent-architecture]] — multi-agent increases attack surface

## Sources

- [[best-practices-ai-agents-subagents-skills-mcp]] — primary source, documents CVEs and mitigation table
