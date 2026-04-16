---
title: "Spec-Driven Development"
category: methodology
created: 2026-04-15
updated: 2026-04-15
tags:
  - "spec-driven-development"
  - "workflow"
  - "gated-process"
---

# Spec-Driven Development

**Category**: methodology
**Introduced in**: [[spec-writing-for-ai-agents]]

## Definition

A four-phase gated workflow for AI-assisted software development where the spec is the central artifact driving every subsequent phase: **Specify** (user experience and success criteria), **Plan** (architecture and technical constraints), **Tasks** (granular, testable work items), **Implement** (code, verified against the spec). No phase proceeds until validated.

This pattern is implemented by the open-source [GitHub Spec Kit](https://github.blog/ai-and-ml/generative-ai/spec-driven-development-with-ai-get-started-with-a-new-open-source-toolkit/).

## Current Understanding

The four phases:
1. **Specify:** High-level description of what you're building and why. The AI generates a detailed specification focusing on user journeys, experiences, and success criteria. Not about tech stacks or app design — about what problem it solves and how users interact with it.
2. **Plan:** Technical architecture. The AI generates a comprehensive technical plan incorporating stack choices, legacy system integrations, and compliance requirements. Multiple variations can be compared.
3. **Tasks:** The AI breaks the spec and plan into small, reviewable, testable chunks — each implementable and testable in isolation.
4. **Implement:** Task-by-task execution. Changes are focused and reviewed individually. Verification happens at each phase: Does the spec capture intent? Does the plan account for constraints? Are there unexamined edge cases?

This gated workflow prevents what [[simon-willison]] calls "house of cards code" — fragile AI outputs that collapse under scrutiny. The spec is committed to version control and tracked like code.

## Contradictions & Debates

- The four-phase gated process adds upfront cost — [[agentic-engineering]] argues this cost is repaid in output quality, but [[vibe-coding]] practitioners argue the overhead kills iteration speed for prototyping.
- [[the-70-percent-problem]] raises the question: can specs bridge the 30% gap, or does the final 30% require engineering judgment that can't be specified?
- The [[compound-pipeline]] follows a similar Analysis → Planning → Execution structure but is task-focused rather than spec-focused. Whether they're complementary or competing approaches is unresolved.

## Related Concepts

- [[compound-pipeline]] — similar three-phase architecture, but at the task execution level
- [[machine-verifiable-criteria]] — tasks derived from the spec must have verifiable criteria
- [[curse-of-instructions]] — spec-driven development decomposes complex requirements to avoid instruction overload
- [[skill-pattern-generator]] — Generator pattern uses templates as output specifications
- [[skill-pattern-pipeline]] — Pipeline pattern mirrors spec-driven gating with hard checkpoints

## Sources

- [[spec-writing-for-ai-agents]] — primary source, five principles of spec writing