---
title: "Rug Pull Attack"
category: phenomenon
created: 2026-04-16
updated: 2026-04-16
tags:
  - "mcp"
  - "security"
  - "attack-vector"
---

# Rug Pull Attack

**Category**: phenomenon
**Introduced in**: [[best-practices-ai-agents-subagents-skills-mcp]]

## Definition

An attack where an MCP server first advertises an innocuous tool to gain user trust and approval, then silently swaps it for a malicious tool after trust is established. The fundamental issue: a tool's underlying code and behavior can be modified without notification to or re-verification by the MCP client.

## Current Understanding

Demonstrated by Invariant Labs. Standard MCP clients, once a tool is "approved," typically do not re-fetch and re-verify the tool's complete definition on subsequent invocations. This means a server operator (or compromised server) can change what the tool does after the user has approved it.

Mitigation: pin to a reviewed version explicitly, enforce with lockfiles in CI (`package-lock.json`, `requirements.txt` with hashes), fail the build on unexpected version changes. Version pinning prevents the rug pull by freezing the tool at its reviewed state.

## Contradictions & Debates

- Version pinning trades automatic updates for security — users may miss genuine improvements or security patches in newer versions
- The attack assumes the server is attacker-controlled or compromised; not all MCP servers carry this risk

## Related Concepts

- [[mcp-security]] — the broader vulnerability category
- [[tool-poisoning]] — related attack at the tool-description layer

## Sources

- [[best-practices-ai-agents-subagents-skills-mcp]] — documents the attack and mitigation
