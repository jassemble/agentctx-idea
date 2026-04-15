---
title: "Pink Elephant Problem"
category: phenomenon
created: 2026-04-15
updated: 2026-04-15
tags:
  - "context"
  - "anchoring"
---

# Pink Elephant Problem

**Category**: phenomenon
**Introduced in**: [[stop-using-init-for-agents-md]]

## Definition

The anchoring effect where mentioning something in AGENTS.md — even as a passing note — biases the agent toward that pattern for every subsequent prompt. If AGENTS.md mentions tRPC, the model now has tRPC in context for every task, even if it's only used in legacy endpoints. LLMs don't distinguish between "this is what we used to do" and "this is what you should do."

## Current Understanding

Named by Osmani in [[stop-using-init-for-agents-md]], the pink elephant problem is a subtler cost of AGENTS.md that doesn't show up in efficiency metrics. It's the same principle as prompt engineering advice about being careful with system prompts — everything you add competes with the actual task.

Research supports this: Liu et al.'s "Lost in the Middle" (2024) showed LLMs struggle with information placed in the middle of long contexts. Levy et al. showed longer context degrades task performance even when content is perfectly relevant. Every line in AGENTS.md is a line competing with the thing you actually asked the agent to do.

This connects to [[curse-of-instructions]] and [[context-bloat]] — the same underlying mechanism of attention dilution.

## Contradictions & Debates

- Some information in AGENTS.md exists precisely to bias the agent (e.g., "use functional components") — the question is which biases are intentional and which are accidental
- The problem may decrease as models improve at distinguishing relevant from irrelevant context

## Related Concepts

- [[curse-of-instructions]] — the general version of this problem
- [[context-bloat]] — the accumulation that makes pink elephants more likely
- [[agents-md-hierarchy]] — the architectural solution (scoped context per task)
- [[context-engineering]] — the discipline of managing what enters context

## Sources

- [[stop-using-init-for-agents-md]] — names and analyzes the problem
