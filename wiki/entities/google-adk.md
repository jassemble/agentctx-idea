---
title: "Google Agent Development Kit (ADK)"
type: product
created: 2026-04-15
updated: 2026-04-15
tags:
  - "google"
  - "agent-framework"
  - "adk"
---

# Google Agent Development Kit (ADK)

**Type**: product
**First mentioned in**: [[5-agent-skill-design-patterns]]

## Overview

Google's Agent Development Kit (ADK) is an agent development framework that natively supports the Agent Skills specification (SKILL.md). It is the first non-Claude/Cursor agent framework documented in this wiki, representing the broadening ecosystem of tools that have standardized on the SKILL.md format.

ADK provides a `SkillToolset` mechanism for progressive disclosure — agents only spend context tokens on the exact skill patterns needed at runtime. The framework supports all five skill design patterns identified in [[5-agent-skill-design-patterns]] (Tool Wrapper, Generator, Reviewer, Inversion, Pipeline) with working code examples.

## Timeline

- **2026-03-17**: First encountered in [[5-agent-skill-design-patterns]] — presented as the primary framework for demonstrating five skill design patterns

## Related Concepts

- [[agent-skills-pattern]] — ADK natively supports the Agent Skills specification
- [[skill-pattern-tool-wrapper]] — demonstrated with ADK code
- [[skill-pattern-generator]] — demonstrated with ADK code
- [[skill-pattern-reviewer]] — demonstrated with ADK code
- [[skill-pattern-inversion]] — demonstrated with ADK code
- [[skill-pattern-pipeline]] — demonstrated with ADK code

## Sources

- [[5-agent-skill-design-patterns]] — primary source, introduces ADK as the framework context for skill patterns
