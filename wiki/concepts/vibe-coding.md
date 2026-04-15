---
title: "Vibe Coding"
category: methodology
created: 2026-04-15
updated: 2026-04-15
tags:
  - "terminology"
  - "methodology"
---

# Vibe Coding

**Category**: methodology
**Introduced in**: [[agentic-engineering]]

## Definition

A term coined by Andrej Karpathy describing a style of AI-assisted programming where the developer goes with the vibes and doesn't review the code. You prompt, accept, run it, see if it works. If it doesn't, paste the error back. The human is a prompt DJ, not an engineer. The defining characteristic is not reviewing the code.

## Current Understanding

Vibe coding has legitimate uses per [[agentic-engineering]]:
- Greenfield MVPs, prototypes, and hackathon demos
- Personal scripts and one-off tools
- Learning and exploration
- Creative brainstorming (deliberately over-generating, then building properly)

The failure mode is always the same: it demos great, then reality arrives. The code can't be modified, scaled, or secured because nobody understands what it's doing. As one engineer cited in the source put it: "This isn't engineering, it's hoping."

The term has become a suitcase word — people use it to describe everything from reckless prototyping to disciplined AI-assisted engineering. Osmani argues this conflation causes real confusion and damage, and proposes "agentic engineering" as the distinct term for the professional version.

## Contradictions & Debates

- Karpathy coined "vibe coding" as a positive, playful label; the community has increasingly negative associations
- Willison proposed "vibe engineering" to reclaim the term; Osmani rejects this
- Some argue the distinction is elitist — gatekeeping who gets to use AI for coding

## Related Concepts

- [[agentic-engineering]] — the professional alternative
- [[seventy-percent-problem]] — vibe coding hits the 70% wall
- [[demo-quality-trap]] — the organizational consequence
- [[knowledge-paradox]] — why vibe coding is particularly risky for juniors

## Sources

- [[agentic-engineering]] — defines vibe coding and distinguishes it from agentic engineering
- [[the-70-percent-problem]] — describes the failure modes
