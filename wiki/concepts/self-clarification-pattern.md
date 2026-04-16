---
title: "Self-Clarification Pattern"
category: methodology
created: 2026-04-15
updated: 2026-04-15
tags:
  - "autonomous-coding"
  - "specification"
  - "prd-generation"
  - "self-prompting"
---

# Self-Clarification Pattern

**Category**: methodology
**Introduced in**: [[compound-product-repo]]

## Definition

A structured methodology in which an AI agent, before generating a Product Requirements Document, asks itself 3-5 critical questions and answers them using available context (codebase, request text, project documentation) — without prompting the user for clarification. The pattern replaces the traditional back-and-forth requirements-gathering conversation with a single-pass, context-driven self-interview.

## Current Understanding

The PRD skill in [[compound-product-repo]] codifies exactly five self-clarification questions that the agent must answer before writing any specification:

1. **Problem/Goal:** What problem does this solve? Why now?
2. **Core Functionality:** What are the 2-3 key actions this enables?
3. **Scope/Boundaries:** What should this explicitly NOT do?
4. **Success Criteria:** How do we verify it's working?
5. **Constraints:** What technical/time constraints exist?

The agent draws answers from four context sources: the user's request, the project's `AGENTS.md`, existing code patterns, and any reports or analyses that have been provided. The answers are written out in a structured `## Self-Clarification` block inside the PRD itself, making the agent's reasoning transparent and auditable.

Two hard rules govern the pattern: the agent must **never ask the user questions** (it answers them itself), and it must **not begin implementing** (it only produces the PRD). This keeps the pattern firmly in the planning phase and avoids the failure mode where an agent stalls waiting for human input or jumps ahead to code before the specification is stable.

The self-clarification step feeds directly into the [[compound-pipeline]]. Once the five questions are answered, the PRD is generated with sections for goals, tasks, functional requirements, non-goals, and success metrics. Each task within the PRD carries [[machine-verifiable-criteria]], and the PRD's scope boundaries (question 3) guard against scope creep during the subsequent [[task-explosion-pattern]] phase.

The pattern embodies a key principle of [[spec-driven-development]]: the specification must be complete enough to implement without further human clarification. By forcing the agent to confront ambiguity upfront — particularly around scope and constraints — the self-clarification step reduces the chance of producing a PRD that is vague or internally contradictory.

## Contradictions & Debates

- The instruction says "3-5 critical questions" but then prescribes exactly 5. It is unclear whether agents are expected to adapt the question set per feature or always use the fixed five.
- Answering your own questions from context assumes the context is sufficient. For genuinely novel features with no codebase precedent, the agent may produce confident-sounding but speculative answers — the pattern has no built-in mechanism to signal low-confidence answers or escalate to the user.

## Related Concepts

- [[compound-pipeline]] — self-clarification is Phase 1 of the pipeline, feeding into PRD generation
- [[spec-driven-development]] — the broader philosophy that specs must be implementation-ready
- [[machine-verifiable-criteria]] — the success criteria question (question 4) directly produces verifiable criteria
- [[task-explosion-pattern]] — the subsequent phase that decomposes the PRD's tasks into granular sub-tasks
- [[skill-pattern-inversion]] — the generalized design pattern; self-clarification is a specific implementation

## Sources

- [[compound-product-repo]] — primary source, PRD SKILL.md defines the full self-clarification framework and its five questions
