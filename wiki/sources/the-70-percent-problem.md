---
title: "The 70% Problem: Hard Truths About AI-Assisted Coding"
type: article
created: 2026-04-15
updated: 2026-04-15
tags:
  - "ai-coding"
  - "productivity"
  - "skill-gap"
---

# The 70% Problem: Hard Truths About AI-Assisted Coding

**Type**: article
**Date**: 2024-12-05
**Ingested**: 2026-04-15
**Path**: `raw/articles/The 70% problem_ Hard truths about AI-assisted coding.md`

## Summary

Osmani identifies a persistent pattern in AI-assisted development: non-engineers can get 70% of the way to a working solution quickly, but the final 30% — making software production-ready, maintainable, and robust — requires genuine engineering knowledge. The article introduces two developer archetypes ("bootstrappers" and "iterators"), articulates the **knowledge paradox** (AI helps experienced developers more than beginners), and catalogs the failure modes of AI-generated code when produced without engineering oversight. The article also anticipates the rise of **agentic software engineering** — systems that plan, execute, and iterate with increasing autonomy — while cautioning that the shift from vibe coding to disciplined AI-assisted engineering requires architectural thinking, not faster prompting.

## Key Claims

- [ ] AI tools help experienced developers more than beginners (the "knowledge paradox")
- [ ] Non-engineers hit a wall at ~70% completion; the final 30% requires engineering knowledge
- [ ] The "two steps back" pattern: fixing one AI bug creates two more, especially without mental models
- [ ] Senior engineers don't just accept AI output — they refactor, add edge cases, strengthen types, question architecture
- [ ] Junior engineers produce "house of cards code" — looks complete, collapses under real-world pressure
- [ ] AI-assisted development rewards good engineering practices more than traditional coding does
- [ ] The rise of agentic engineering: from responders (wait for prompts) to collaborators (take initiative)
- [ ] "English is becoming the hottest new programming language" (Karpathy)
- [ ] The "demo-quality trap": impressive demos that fall apart when real users interact with edge cases

## Entities Mentioned

- [[addy-osmani]] → `wiki/entities/addy-osmani.md`
- [[andrej-karpathy]] → `wiki/entities/andrej-karpathy.md`
- [[simon-willison]] → `wiki/entities/simon-willison.md`

## Concepts

- [[knowledge-paradox]] → `wiki/concepts/knowledge-paradox.md`
- [[seventy-percent-problem]] → `wiki/concepts/seventy-percent-problem.md`
- [[demo-quality-trap]] → `wiki/concepts/demo-quality-trap.md`
- [[agentic-engineering]] → `wiki/concepts/agentic-engineering.md`
- [[autonomous-vs-oversight]] → `wiki/concepts/autonomous-vs-oversight.md`

## Notes & Context

This is the earliest of the seven new sources (published 2024-12-05), and it establishes the foundational problem that later sources address: AI accelerates implementation but the quality gap requires engineering discipline. The "knowledge paradox" directly connects to [[autonomous-vs-oversight]] — the same tension between speed and correctness that the spec-driven and compound engineering approaches attempt to resolve. The article's anticipation of "agentic engineering" as a term is prescient — Osmani later formalizes it in a dedicated article (see [[agentic-engineering-source]]). The "demo-quality trap" connects to [[curse-of-instructions]] — without specs and constraints, AI output optimizes for demo-ability over robustness.
