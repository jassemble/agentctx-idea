---
title: "Agentic Engineering"
category: methodology
created: 2026-04-15
updated: 2026-04-16
tags:
  - "methodology"
  - "terminology"
---

# Agentic Engineering

**Category**: methodology
**Introduced in**: [[agentic-engineering]]

## Definition

A disciplined approach to AI-assisted software development where the human orchestrates AI agents — directing implementation, reviewing output, testing relentlessly — while maintaining architectural ownership and code quality. Deliberately distinguished from vibe coding (prompt, accept, don't review). The term, suggested by Andrej Karpathy, describes what experienced engineers are already doing productively.

## Current Understanding

Formalized by Osmani in [[agentic-engineering]], the practice involves four pillars:
1. **Start with a plan** — write specs before prompting; decide architecture upfront
2. **Direct, then review** — give scoped tasks, review with the same rigor as a human PR
3. **Test relentlessly** — testing is the single biggest differentiator from vibe coding
4. **Own the codebase** — maintain docs, version control, CI, monitoring; AI accelerates but you're responsible

The term is positioned as professionally legible (can be said to a VP of Engineering without embarrassment), accurately descriptive, and cleanly distinguished from vibe coding. Willison's proposed "vibe engineering" was discussed but rejected as carrying too much casualness.

Critically, agentic engineering disproportionately benefits senior engineers — the [[knowledge-paradox]]. Juniors risk [[skill-atrophy]] by relying on AI before building fundamentals.

## Contradictions & Debates

- [[simon-willison]] proposed "vibe engineering" — reclaiming "vibe" while adding "engineering." Osmani rejects this as the word "vibe" carries too much casualness baggage.
- The term "agentic engineering" itself is new and adoption is uncertain — Osmani credits Karpathy for suggesting it but acknowledges the community is still debating
- [[the-70-percent-problem]] anticipates the concept but doesn't name it; the formalization here provides the terminology

## Related Concepts

- [[vibe-coding]] — the opposite end of the spectrum
- [[knowledge-paradox]] — why agentic engineering benefits seniors more
- [[skill-atrophy]] — the risk for juniors
- [[spec-driven-development]] — the spec-writing process that underlies agentic engineering
- [[autonomous-vs-oversight]] — agentic engineering's answer: autonomy with oversight gates
- [[prompt-engineering-patterns]] — the operational techniques for effective AI interaction under agentic engineering
- [[guardrails-hierarchy]] — the enforcement mechanism from suggestion to unconditional block

## Sources

- [[agentic-engineering]] — defines and advocates the term
- [[the-70-percent-problem]] — anticipates the concept without naming it
- [[prompt-engineering-playbook-for-programmers]] — the operational playbook for agentic engineering in practice
