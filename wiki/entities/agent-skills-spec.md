---
title: "Agent Skills Specification"
type: specification
created: 2026-04-15
updated: 2026-04-15
tags:
  - "specification"
  - "agent-skills"
  - "ai-engineering"
---

# Agent Skills Specification

**Type**: specification
**First mentioned in**: [[web-quality-skills-repo]]

## Overview

The Agent Skills specification (agentskills.io) defines a standard format for encoding domain expertise as structured markdown files that AI coding agents can consume. Skills are triggered by natural language phrases and contain YAML frontmatter with metadata, followed by markdown instructions. The specification enables skills to be shared across different AI agent platforms (Claude Code, Cursor, Codex, etc.) via the `npx add-skill` CLI tool.

## Key Features

- **YAML frontmatter** with name, description (including trigger phrases), license, and metadata
- **Progressive disclosure**: SKILL.md stays under 500 lines; detailed content goes in references/
- **Trigger phrases**: Natural language patterns that activate the skill (e.g., "audit my site", "fix LCP")
- **Framework-agnostic**: Skills must work across frameworks, showing vanilla HTML/CSS/JS first
- **Script support**: Optional bash scripts for automation (output as JSON to stdout)
- **Portable**: Installable via `npx skills add` or `npx add-skill` from any git repository

## Connection to Existing Concepts

The Agent Skills specification is a formalization of the [[agents-md-pattern]]. Where AGENTS.md provides project-level context for an agent, Agent Skills provide portable, domain-specific expertise that can be installed on demand. The trigger-phrase mechanism enables [[machine-verifiable-criteria]] at the routing level — the agent can mechanically determine which skill to invoke.

## Timeline

- **2026-04-15**: First encountered in [[web-quality-skills-repo]] — the repo follows this specification for all 6 skills

## Related Concepts

- [[agents-md-pattern]] — Agent Skills are a portable, spec-driven evolution of this pattern
- [[machine-verifiable-criteria]] — trigger phrases provide mechanical skill routing
- [[agent-skills-pattern]] — the broader pattern of encoding expertise as agent-consumable files

## Sources

- [[web-quality-skills-repo]] — implementation reference
