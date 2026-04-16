---
title: "Skill Pattern: Generator"
category: methodology
created: 2026-04-15
updated: 2026-04-15
tags:
  - "agent-skills"
  - "design-patterns"
  - "structured-output"
---

# Skill Pattern: Generator

**Category**: methodology
**Introduced in**: [[5-agent-skill-design-patterns]]

## Definition

The Generator pattern enforces consistent structured output from an [[agent-skills-pattern]] skill. While the [[skill-pattern-tool-wrapper]] applies knowledge, the Generator ensures the agent produces the same document structure every run by orchestrating a fill-in-the-blank process using templates (`assets/`) and style guides (`references/`).

The SKILL.md instructions act as a project manager: load the template, read the style guide, ask the user for missing variables, and populate the document. This pattern is practical for generating predictable API documentation, standardizing commit messages, or scaffolding project architectures.

## How It Works

1. Load style guide from `references/style-guide.md` for tone and formatting rules
2. Load output template from `assets/template.md` for required structure
3. Ask the user for any missing information needed to fill the template
4. Fill the template following the style guide exactly
5. Return the completed document

## Current Understanding

The Generator pattern addresses a common agent failure mode: producing different output structures on every run. By separating the template (what to produce) from the style guide (how to write it) from the orchestration (steps to follow), it creates [[machine-verifiable-criteria]] for output quality — every section in the template must be present in the output.

This connects to [[spec-driven-development]]: the Generator's template is essentially a specification for the output format, and the fill-in-the-blank process mirrors the Specify → Plan → Tasks → Implement workflow at a smaller scale.

## Contradictions & Debates

- **Rigidity vs. flexibility**: Templates enforce consistency but may constrain the agent when the user's needs don't fit the predefined structure. The trade-off between predictability and adaptability is context-dependent.

## Related Concepts

- [[agent-skills-pattern]] — parent pattern; Generator is one of five content design strategies
- [[machine-verifiable-criteria]] — template completeness is mechanically verifiable
- [[spec-driven-development]] — templates are output specifications; the fill process mirrors spec-driven workflow
- [[skill-pattern-tool-wrapper]] — related pattern: Tool Wrapper injects knowledge, Generator structures output
- [[skill-pattern-inversion]] — composable: Generator can start with Inversion to gather template variables

## Sources

- [[5-agent-skill-design-patterns]] — introduces as Pattern 2, solves inconsistent output problem
