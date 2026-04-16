---
title: "Skill Pattern: Pipeline"
category: methodology
created: 2026-04-15
updated: 2026-04-15
tags:
  - "agent-skills"
  - "design-patterns"
  - "pipeline"
---

# Skill Pattern: Pipeline

**Category**: methodology
**Introduced in**: [[5-agent-skill-design-patterns]]

## Definition

The Pipeline pattern enforces a strict, sequential workflow with hard checkpoints inside an [[agent-skills-pattern]] skill. The SKILL.md instructions themselves serve as the workflow definition, with explicit gate conditions (e.g., requiring user approval before proceeding to the next step) that prevent agents from bypassing steps or presenting unvalidated results.

For complex tasks, you cannot afford skipped steps or ignored instructions. The Pipeline pattern utilizes all optional skill directories, pulling in different reference files and templates only at the specific step where they are needed, keeping the context window clean through progressive disclosure.

## How It Works

1. Define numbered steps in SKILL.md, each with clear inputs and outputs
2. Implement diamond gate conditions between steps (user approval, quality checks)
3. Load relevant `references/` and `assets/` files only at the step where needed
4. Agent is explicitly forbidden from skipping steps or proceeding if a step fails
5. Final step typically includes a quality check against a rubric

## Current Understanding

The Pipeline pattern is the skill-level expression of [[compound-pipeline]]'s three-phase architecture (Analysis → Planning → Execution). Where [[compound-pipeline]] describes the overall system architecture, Pipeline describes how to encode that architecture into a single skill file.

The [[factory-model]]'s six-step production line (Plan → Spawn → Monitor → Verify → Integrate → Retro) is also a Pipeline at the orchestration level. The key insight from [[5-agent-skill-design-patterns]] is that Pipelines compose with other patterns: a Pipeline can include a [[skill-pattern-reviewer]] step for quality checking, and can start with [[skill-pattern-inversion]] for requirements gathering.

This connects to [[spec-driven-development]]'s four-gate process (Specify → Plan → Tasks → Implement): each gate is effectively a Pipeline checkpoint where the agent must get approval before proceeding.

## Contradictions & Debates

- **Rigidity vs. agent judgment**: Strict sequential enforcement may prevent the agent from making intelligent shortcuts when a step is clearly unnecessary. The trade-off between reliability and efficiency is task-dependent.
- **Gate enforcement**: Like [[skill-pattern-inversion]], Pipeline gates rely on prompt-based instructions that agents may not always follow (see [[curse-of-instructions]]). Structural enforcement (actual approval mechanisms) is more reliable than prompt-level "DO NOT proceed" instructions.

## Related Concepts

- [[agent-skills-pattern]] — parent pattern; Pipeline is one of five content design strategies
- [[compound-pipeline]] — system-level three-phase architecture; Pipeline is the skill-level equivalent
- [[spec-driven-development]] — Pipeline checkpoints mirror the four-gate spec-driven workflow
- [[factory-model]] — six-step production line is a Pipeline at the orchestration level
- [[quality-gates]] — Pipeline gates are quality gates at the skill level
- [[skill-pattern-reviewer]] — composable: Pipeline can include Reviewer as a final quality step

## Sources

- [[5-agent-skill-design-patterns]] — introduces as Pattern 5, enforces strict workflow with checkpoints
- [[compound-product-repo]] — three-phase pipeline is an implicit Pipeline pattern
