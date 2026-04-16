---
title: "Skill Pattern: Inversion"
category: methodology
created: 2026-04-15
updated: 2026-04-15
tags:
  - "agent-skills"
  - "design-patterns"
  - "self-clarification"
---

# Skill Pattern: Inversion

**Category**: methodology
**Introduced in**: [[5-agent-skill-design-patterns]]

## Definition

The Inversion pattern flips the default agent-user dynamic: instead of the user driving the prompt and the agent executing immediately, the agent acts as an interviewer, gathering structured context before producing output. It relies on explicit, non-negotiable gating instructions (e.g., "DO NOT start building until all phases are complete") to force the agent to ask questions first.

Agents inherently want to guess and generate immediately. Inversion counters this by enforcing phased question sequences — the agent asks structured questions sequentially, waits for answers, and refuses to synthesize output until it has a complete picture of requirements.

## How It Works

1. **Phase 1 — Discovery**: Ask questions in order, one at a time, waiting for each answer
2. **Phase 2 — Constraints**: Only after Phase 1 is fully answered, ask technical/constraint questions
3. **Phase 3 — Synthesis**: Only after all questions answered, load template and produce output
4. Iterate on feedback until user confirms

Critical element: explicit gatekeeping prompts that prevent the agent from jumping ahead.

## Current Understanding

The Inversion pattern directly addresses the [[seventy-percent-problem]]: vibe coding fails at the 70% mark because agents generate without understanding requirements. Inversion forces requirements gathering *before* generation, preventing the "house of cards" output that [[spec-driven-development]] warns against.

This pattern is already present in the wiki as [[self-clarification-pattern]] — the compound-product PRD skill's 5-question framework that asks clarifying questions before generating a spec. The Inversion pattern is the generalized, named version of what [[self-clarification-pattern]] describes for a specific implementation.

The connection to [[autonomous-vs-oversight]] is direct: Inversion is a mechanism for maintaining human oversight without requiring the human to write detailed specs upfront. The agent does the work of eliciting requirements, but the human retains control over what gets built.

## Contradictions & Debates

- **Friction vs. accuracy**: Inversion adds multi-turn friction that slows down simple tasks. For straightforward requests ("add a button"), the interview process is overhead. The pattern works best for ambiguous, high-stakes tasks where upfront clarification prevents costly rework.
- **Gating reliability**: LLMs may ignore "DO NOT proceed" instructions under certain conditions (related to [[curse-of-instructions]]). Robust implementations need structural enforcement, not just prompt-based gating.

## Related Concepts

- [[agent-skills-pattern]] — parent pattern; Inversion is one of five content design strategies
- [[self-clarification-pattern]] — specific implementation of Inversion in compound-product's PRD skill
- [[autonomous-vs-oversight]] — Inversion maintains human oversight by eliciting requirements before acting
- [[seventy-percent-problem]] — Inversion directly addresses the 70% wall by forcing requirements gathering
- [[spec-driven-development]] — Inversion automates the "Specify" phase of the four-phase workflow
- [[skill-pattern-generator]] — composable: Generator can start with Inversion to gather template variables

## Sources

- [[5-agent-skill-design-patterns]] — introduces as Pattern 4, "the agent interviews you before acting"
- [[compound-product-repo]] — PRD skill implements Inversion via [[self-clarification-pattern]]
