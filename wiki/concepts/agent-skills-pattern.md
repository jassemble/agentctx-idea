---
title: "Agent Skills Pattern"
category: methodology
created: 2026-04-15
updated: 2026-04-15
tags:
  - "agent-skills"
  - "ai-engineering"
  - "structured-knowledge"
---

# Agent Skills Pattern

**Category**: methodology
**Introduced in**: [[web-quality-skills-repo]]

## Definition

The Agent Skills pattern is a method of encoding domain expertise as structured, portable markdown files that AI coding agents can consume on demand. Each skill follows a specification (agentskills.io) with YAML frontmatter (name, description, trigger phrases, version), a concise main document (SKILL.md, < 500 lines), and optional references/ and scripts/ directories for progressive disclosure. Skills are installed via `npx add-skill` or `npx skills add` and activate when user requests match trigger phrases.

## Structure

```
skills/{skill-name}/
├── SKILL.md           # Main skill document (< 500 lines)
├── references/        # Detailed reference material
│   ├── LCP.md
│   └── WCAG.md
├── scripts/           # Automation scripts (JSON output)
│   └── analyze.sh
└── assets/            # Optional images, data
```

## Key Design Principles

1. **Progressive disclosure**: SKILL.md provides the essential contract; details live in references/
2. **Trigger-activated**: Description field includes natural language phrases ("audit my site", "fix LCP")
3. **Framework-agnostic**: Show vanilla HTML/CSS/JS first, then framework-specific notes
4. **Machine-verifiable**: Thresholds are numeric (LCP ≤ 2.5s, contrast ≥ 4.5:1), enabling automated checks
5. **Self-contained**: Skills work independently; references are loadable on demand
6. **Bad/Good examples**: Always show the problem and the solution with code

## Relationship to AGENTS.md Pattern

The Agent Skills pattern is a formalized, portable evolution of the [[agents-md-pattern]]:

| Aspect | AGENTS.md | Agent Skills |
|--------|-----------|-------------|
| Scope | Project-level context | Domain-specific expertise |
| Location | Root of project | Installable from any repo |
| Activation | Always loaded | Trigger-phrase activated |
| Portability | Project-specific | Shareable across projects |
| Spec | Ad-hoc | agentskills.io specification |

Both patterns share the core insight: **persistent, structured knowledge files improve AI agent output quality**. The Agent Skills pattern adds portability and discoverability through trigger phrases and a package manager-like CLI.

## Current Understanding

This pattern connects directly to the wiki's thesis on compound learning. The [[compound-learning]] principle states that systems recording their learnings compound in value. Agent Skills are a concrete instance: domain expertise (150+ Lighthouse audits, WCAG criteria, SEO rules) is recorded in a format that compounds — each skill can reference others, build on shared patterns, and be updated independently.

The pattern also demonstrates that [[machine-verifiable-criteria]] extends beyond coding: any domain with numeric thresholds (contrast ratios, page weight limits, timing budgets) can be encoded as agent-consumable skills with boolean pass/fail checks.

### Trigger Phrase Examples from [[web-quality-skills-repo]]

Trigger phrases act as a pattern-matching mechanism for activating the right skill contextually. Each skill registers a set of natural-language phrases that map user intent to domain expertise. The [[web-quality-skills-repo]] CLAUDE.md documents the following concrete mappings:

| Skill | Trigger Phrases |
|-------|----------------|
| web-quality-audit | "audit", "quality review", "lighthouse" |
| performance | "speed up", "optimize", "load time" |
| core-web-vitals | "LCP", "INP", "CLS", "Core Web Vitals" |
| accessibility | "a11y", "WCAG", "accessible" |
| seo | "SEO", "meta tags", "search" |
| best-practices | "security", "best practices", "modern" |

This table illustrates several trigger phrase design strategies:

- **Domain jargon as triggers**: Technical abbreviations ("LCP", "INP", "CLS", "a11y", "WCAG") route expert users directly to the right skill without ambiguity.
- **Intent-based triggers**: Action-oriented phrases ("speed up", "optimize", "audit") capture what the user wants to accomplish rather than what they know about the domain.
- **Overlap as a feature**: Some phrases could plausibly match multiple skills (e.g., "optimize" could relate to performance or SEO), which surfaces the trigger phrase ambiguity problem noted in Contradictions & Debates above. The agent or routing layer must disambiguate, often by examining surrounding context.
- **Low-jargon entry points**: Phrases like "quality review" or "best practices" allow non-specialists to activate relevant skills without knowing the precise domain terminology.

## Design Patterns

The [[5-agent-skill-design-patterns]] article (Saboo & Nigam, 2026) identifies five recurring content design patterns for what goes *inside* a skill file. While the structure above covers skill *format* (YAML, triggers, directories), these patterns cover skill *content strategy*:

| Pattern | Purpose | Key Mechanism |
|---------|---------|---------------|
| [[skill-pattern-tool-wrapper]] | On-demand library/API context | Load conventions from `references/` on trigger |
| [[skill-pattern-generator]] | Consistent structured output | Fill templates from `assets/` with style guide from `references/` |
| [[skill-pattern-reviewer]] | Modular rubric-based review | Load checklist, score by severity |
| [[skill-pattern-inversion]] | Agent interviews user first | Explicit gating: "DO NOT proceed until all phases complete" |
| [[skill-pattern-pipeline]] | Strict multi-step workflow | Sequential steps with hard checkpoints and approval gates |

**Patterns compose**: a Pipeline can include a Reviewer step for quality checking; a Generator can start with Inversion to gather template variables. ADK's `SkillToolset` and progressive disclosure ensure agents only spend context tokens on patterns needed at runtime.

**Retroactive classification** of existing wiki skills:
- Web quality skills (CWV, A11Y, SEO, etc.) → Tool Wrapper
- Compound-product PRD skill → Inversion (via [[self-clarification-pattern]])
- Compound-product Tasks skill → Generator + Pipeline
- Compound-product three-phase pipeline → Pipeline with Reviewer gates

## Contradictions & Debates

- **Skill bloat vs. progressive disclosure**: Keeping SKILL.md under 500 lines requires discipline. If agents load the full skill on every trigger, context costs grow. The references/ pattern mitigates this, but agents need smart loading strategies.
- **Trigger phrase ambiguity**: "optimize my site" could match performance, SEO, or accessibility skills. Routing logic needs disambiguation.

## Related Concepts

- [[agents-md-pattern]] — predecessor pattern; project-level context files
- [[machine-verifiable-criteria]] — numeric thresholds enable automated verification
- [[compound-learning]] — skills compound in value as they reference and build on each other
- [[core-web-vitals]] — concrete example of machine-verifiable thresholds encoded in a skill

## Sources

- [[web-quality-skills-repo]] — full implementation of 6 skills following the specification
- [[5-agent-skill-design-patterns]] — five content design patterns for skill logic (Tool Wrapper, Generator, Reviewer, Inversion, Pipeline)