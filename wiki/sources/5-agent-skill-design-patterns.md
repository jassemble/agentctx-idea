---
title: "5 Agent Skill Design Patterns Every ADK Developer Should Know"
type: article
created: 2026-03-17
updated: 2026-04-15
tags:
  - "agent-skills"
  - "design-patterns"
  - "google-adk"
  - "important"
---

# 5 Agent Skill Design Patterns Every ADK Developer Should Know

**Type**: article
**Date**: 2026-03-17
**Ingested**: 2026-04-15
**Path**: `raw/articles/5-agent-skill-design-patterns.md`
**Importance**: ⭐ Important — extends the wiki's [[agent-skills-pattern]] from format/structure to content design strategy

## Summary

This article by [[shubham-saboo]] and [[lavi-nigam]] (published via [[google-adk]]) argues that the SKILL.md format problem is solved — 30+ agent tools now standardize on the same layout — and the real challenge has shifted to **content design**: how to structure the logic *inside* a skill file. The article identifies five recurring design patterns by studying skill implementations across the ecosystem (Anthropic, Vercel, Google).

The five patterns — Tool Wrapper, Generator, Reviewer, Inversion, and Pipeline — are framework-agnostic despite being presented with ADK code examples. They formalize strategies that the wiki has already observed in fragments: [[web-quality-skills-repo]] implicitly uses Tool Wrapper, [[compound-product-repo]]'s PRD skill uses Inversion, and the compound pipeline's three-phase architecture maps to Pipeline. The article's key insight is that **patterns compose**: a Pipeline can include a Reviewer step, a Generator can start with Inversion for variable gathering, and progressive disclosure ensures only relevant patterns consume context tokens at runtime.

## Key Claims

- [ ] The SKILL.md format problem is solved; 30+ tools standardize on the same layout
- [ ] Content design — structuring logic inside skills — is the unsolved challenge
- [ ] Five recurring design patterns exist: Tool Wrapper, Generator, Reviewer, Inversion, Pipeline
- [ ] Tool Wrapper provides on-demand library/API context injection via references/
- [ ] Generator enforces consistent structured output using templates in assets/ and style guides in references/
- [ ] Reviewer separates what-to-check from how-to-check via modular rubrics
- [ ] Inversion flips agent-user dynamic: agent interviews user before acting, using explicit gating instructions
- [ ] Pipeline enforces strict sequential workflow with hard checkpoints and user approval gates
- [ ] Patterns are composable: Pipeline + Reviewer, Generator + Inversion, etc.
- [ ] Progressive disclosure keeps context costs low — agents only load patterns needed at runtime

## Entities Mentioned

- [[google-adk]] → `wiki/entities/google-adk.md`
- [[shubham-saboo]] → `wiki/entities/shubham-saboo.md`
- [[lavi-nigam]] → `wiki/entities/lavi-nigam.md`

## Concepts

- [[skill-pattern-tool-wrapper]] → `wiki/concepts/skill-pattern-tool-wrapper.md`
- [[skill-pattern-generator]] → `wiki/concepts/skill-pattern-generator.md`
- [[skill-pattern-reviewer]] → `wiki/concepts/skill-pattern-reviewer.md`
- [[skill-pattern-inversion]] → `wiki/concepts/skill-pattern-inversion.md`
- [[skill-pattern-pipeline]] → `wiki/concepts/skill-pattern-pipeline.md`
- [[agent-skills-pattern]] → `wiki/concepts/agent-skills-pattern.md` (major extension)

## Notes & Context

This is the first source in the wiki from a non-Osmani author and the first covering Google's Agent Development Kit. It shifts the [[agent-skills-pattern]] page from covering only skill *format* (YAML frontmatter, directory structure, trigger phrases) to also covering skill *content strategy* (what design patterns go inside a skill). The five patterns provide a taxonomy that retroactively classifies skills already in the wiki:

| Existing Wiki Skill | Pattern |
|---------------------|---------|
| web-quality-skills (CWV, A11Y, SEO) | Tool Wrapper |
| compound-product PRD skill | Inversion (via [[self-clarification-pattern]]) |
| compound-product Tasks skill | Generator + Pipeline |
| compound-product three-phase pipeline | Pipeline |

The composition thesis — that patterns combine — directly maps to [[compound-pipeline]]'s three-phase architecture, which is effectively Inversion (Analysis) → Generator (Planning) → Pipeline (Execution) with Reviewer gates between phases.
