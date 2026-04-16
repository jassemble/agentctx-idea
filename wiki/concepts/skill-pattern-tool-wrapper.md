---
title: "Skill Pattern: Tool Wrapper"
category: methodology
created: 2026-04-15
updated: 2026-04-15
tags:
  - "agent-skills"
  - "design-patterns"
  - "context-engineering"
---

# Skill Pattern: Tool Wrapper

**Category**: methodology
**Introduced in**: [[5-agent-skill-design-patterns]]

## Definition

The Tool Wrapper is the simplest [[agent-skills-pattern]] design pattern. It gives an agent on-demand context for a specific library or API by packaging conventions, best practices, and documentation into a skill's `references/` directory. The agent only loads this context when it actually works with the target technology, keeping context costs low via [[context-engineering]] principles.

The SKILL.md file listens for specific library keywords in the user's prompt, dynamically loads internal documentation from `references/`, and applies those rules as absolute truth. This is the mechanism for distributing team coding guidelines or framework best practices directly into developer workflows.

## How It Works

1. SKILL.md registers trigger phrases matching the target library/API
2. When triggered, the agent loads conventions from `references/conventions.md`
3. The loaded rules are applied as authoritative constraints
4. When reviewing code: check against each convention, cite violations
5. When writing code: follow every convention exactly

## Example

A FastAPI Tool Wrapper stores API conventions in `references/conventions.md` and instructs the agent to load them on demand — the skill file itself contains orchestration logic, not the conventions themselves.

## Current Understanding

The Tool Wrapper is the pattern implicitly used by the [[web-quality-skills-repo]]: each web quality skill (CWV, accessibility, SEO, performance, security) wraps domain expertise from Lighthouse audits and WCAG criteria into `references/` files that the agent loads on demand. The [[agent-skills-pattern]]'s progressive disclosure principle (SKILL.md < 500 lines, details in references/) is essentially the Tool Wrapper pattern applied structurally.

This pattern connects to [[agentic-engine-optimization]]: Tool Wrappers are how AEO-optimized documentation gets consumed by agents — the skill acts as a bridge between documentation and agent behavior.

## Contradictions & Debates

- **Context cost vs. completeness**: Loading the full `references/` directory may cause [[context-bloat]] for large libraries. The progressive disclosure pattern mitigates this, but agents need smart loading strategies to decide which reference files are relevant.

## Related Concepts

- [[agent-skills-pattern]] — parent pattern; Tool Wrapper is one of five content design strategies
- [[context-engineering]] — Tool Wrapper is a context management strategy: load knowledge on demand
- [[agentic-engine-optimization]] — Tool Wrappers bridge AEO-optimized docs and agent behavior
- [[skill-pattern-generator]] — related pattern: Generator enforces output structure, Tool Wrapper enforces input knowledge
- [[skill-pattern-reviewer]] — related pattern: Reviewer uses rubrics similarly to how Tool Wrapper uses conventions

## Sources

- [[5-agent-skill-design-patterns]] — introduces as Pattern 1, simplest to implement
- [[web-quality-skills-repo]] — implicit implementation across all 6 web quality skills
