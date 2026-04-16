---
title: "70% Problem"
category: phenomenon
created: 2026-04-15
updated: 2026-04-16
tags:
  - "ai-productivity"
  - "limits"
---

# 70% Problem

**Category**: phenomenon
**Introduced in**: [[the-70-percent-problem]]

## Definition

The pattern where non-engineers using AI coding tools can get 70% of the way to a working solution surprisingly quickly, but the final 30% — making software production-ready, maintainable, and robust — becomes an exercise in diminishing returns. The "two steps back" pattern: fix one bug, the AI's fix breaks two more things, leading to an infinite whack-a-mole loop without mental models.

## Current Understanding

Articulated by Osmani in [[the-70-percent-problem]], this is the practical manifestation of the [[knowledge-paradox]]. The initial progress feels magical, but without engineering fundamentals, the developer can't reason about what's going wrong. The 70% boundary corresponds roughly to the "happy path" — what works in demos and prototypes. The last 30% is edge cases, error handling, security, performance, accessibility, and maintainability.

The article suggests AI tools are best viewed as prototyping accelerators for experienced developers, learning aids for committed learners, and MVP generators for idea validation — not yet the coding democratization many hoped for.

**Quantitative evidence** (from [[best-practices-ai-agents-subagents-skills-mcp]]): A 2025 METR RCT (16 experienced developers, 246 tasks) found AI tools made developers **19% slower** while they believed they were **20% faster** — the perceived-vs-actual gap directly measures the 70% problem. Faros AI found zero DORA improvement across 10,000+ developers despite 75% adoption. See [[productivity-paradox-evidence]] for full analysis.

## Contradictions & Debates

- [[agentic-engineering]] argues the gap will narrow as tools improve, but the fundamentals requirement won't disappear
- The "demo-quality trap" ([[demo-quality-trap]]) is a related but distinct failure mode — even experienced developers can fall into shipping demo-quality code at scale

## Related Concepts

- [[knowledge-paradox]] — the underlying mechanism
- [[demo-quality-trap]] — the organizational version of the problem
- [[agentic-engineering]] — the discipline that bridges the 30% gap
- [[autonomous-vs-oversight]] — oversight is what transforms 70% into production-ready

## Sources

- [[the-70-percent-problem]] — introduces and names the problem
- [[best-practices-ai-agents-subagents-skills-mcp]] — provides quantitative evidence (METR RCT, Faros AI)
- [[prompt-engineering-playbook-for-programmers]] — the vague prompt anti-pattern as a contributor to the 70% wall
