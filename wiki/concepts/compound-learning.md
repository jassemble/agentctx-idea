---
title: "Compound Learning"
category: theory
created: 2026-04-15
updated: 2026-04-29
tags:
  - "learning"
  - "autonomous-agents"
  - "knowledge-accumulation"
---

# Compound Learning

**Category**: theory
**Introduced in**: [[self-improving-coding-agents]]

## Definition

The philosophy that each improvement an autonomous agent makes should make future improvements easier — because the agent systematically records outcomes, patterns, and lessons that the next iteration benefits from.

From the Compound Product README: *"Each improvement should make future improvements easier."*

## Current Understanding

The agent isn't "online learning" in the ML sense — it's systematically recording outcomes so the next iteration (or project) benefits. Every fix or pattern figured out gets rolled into the context for next time.

Over dozens of iterations, the agent's effectiveness increases as it stops repeating mistakes and follows conventions it has learned. This applies both to coding (better adherence to patterns) and to research/knowledge accumulation (building understanding across sources).

## Contradictions & Debates

- [[agent-harness-engineering]] reframes compound learning as the "skill issue" ratchet: every failure is a configuration problem that gets permanently encoded into the harness. This is a sharper, more mechanistic articulation — compound learning not just as philosophy but as an engineering discipline with concrete encoding targets (system prompts, hooks, tools).

## Related Concepts

- [[continuous-coding-loop]] — the loop where compound learning happens
- [[agents-md-pattern]] — the mechanism for storing compounded knowledge
- [[memory-persistence]] — infrastructure enabling compound learning
- [[factory-model]] — the Retro step that compounds learning
- [[quality-gates]] — AGENTS.md compound learning as a quality gate
- [[harness-engineering]] — compound learning is the ratchet mechanism of the harness

## Sources

- [[self-improving-coding-agents]] — primary source, frames this as the core philosophy of autonomous agent development
- [[code-agent-orchestra]] — AGENTS.md as compound learning mechanism across agent sessions; REFLECTION.md proposals
- [[claude-code-swarms]] — Compound Engineering Plugin's /compound workflow formalizes compound learning
- [[stop-using-init-for-agents-md]] — AGENTS.md as "living list of codebase smells you haven't fixed yet" — compound learning as diagnostic
- [[agent-harness-engineering]] — reframes compound learning as the "skill issue" ratchet mechanism