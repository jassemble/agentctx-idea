---
title: "Agent Harness Engineering"
created: 2026-04-29
updated: 2026-04-29
tags:
  - "source"
  - "harness"
  - "architecture"
  - "context-engineering"
  - "compound-learning"
---

# Agent Harness Engineering

**Type**: article
**Date**: 2026-04-19
**Ingested**: 2026-04-29
**URL**: `https://addyosmani.com/blog/agent-harness-engineering/`

## Summary

Addy Osmani argues that the scaffolding surrounding AI models — the "harness" — matters as much as the model itself. The fundamental equation is **Coding Agent = AI Model(s) + Harness**, where the harness encompasses prompts, tools, context policies, hooks, sandboxes, subagents, feedback loops, and recovery mechanisms. While industry debate focuses on model benchmarks, the actual leverage resides in harness engineering.

The article catalogs the core harness components (filesystem & git, bash & code execution, sandboxes, memory & learning, context management, long-horizon execution, hooks & enforcement) and presents the "skill issue" reframe: rather than blaming model limitations, treat every failure as a configuration problem that can be permanently encoded into the harness. This creates a ratchet mechanism where agents progressively improve through environmental constraints.

A key insight is model-harness co-evolution: models undergo post-training alongside their harnesses, so they improve specifically at actions their harnesses emphasize. This explains why identical models behave dramatically differently across platforms — Terminal Bench data shows the same model scoring Top 30 in one harness and Top 5 in another.

The article points toward a future where harnesses evolve from static configuration into compiler-like systems that dynamically assemble appropriate tools and context just-in-time for specific tasks, with agents analyzing their own execution traces for self-improvement.

## Key Claims

- [ ] "A decent model with a great harness beats a great model with a bad harness"
- [ ] Coding Agent = AI Model(s) + Harness (prompts, tools, context policies, hooks, sandboxes, subagents, feedback loops, recovery)
- [ ] Terminal Bench: identical models score Top 30 to Top 5 depending on harness — environment dominates model quality
- [ ] The "skill issue" reframe: every agent failure is a harness configuration problem, not a model limitation
- [ ] Models co-evolve with their harnesses during post-training — they improve specifically at actions the harness emphasizes
- [ ] Keep AGENTS.md under 60 lines — every rule competes for attention
- [ ] "Earn each rule" through documented failures or hard external constraints
- [ ] "Success is silent; failures are verbose" — actionable error feedback drives self-correction
- [ ] Ten focused, well-described tools outperform fifty overlapping ones
- [ ] Harnesses are moving from static config toward compiler-like dynamic assembly of tools and context
- [ ] Claude Code's architecture exemplifies mature harness design with distinct layers: knowledge, integration, execution, observability, multi-agent coordination
- [ ] The "Ralph Loop" pattern maintains coherence across extended multi-session tasks via planning and verification loops

## Entities Mentioned

- [[addy-osmani]] → `wiki/entities/addy-osmani.md`

## Concepts

- [[harness-engineering]] → `wiki/concepts/harness-engineering.md`
- [[model-harness-co-evolution]] → `wiki/concepts/model-harness-co-evolution.md`
- [[compound-learning]] → `wiki/concepts/compound-learning.md`
- [[guardrails-hierarchy]] → `wiki/concepts/guardrails-hierarchy.md`
- [[context-engineering]] → `wiki/concepts/context-engineering.md`
- [[agents-md-pattern]] → `wiki/concepts/agents-md-pattern.md`
- [[continuous-coding-loop]] → `wiki/concepts/continuous-coding-loop.md`
- [[context-bloat]] → `wiki/concepts/context-bloat.md`
- [[curse-of-instructions]] → `wiki/concepts/curse-of-instructions.md`
- [[risk-management]] → `wiki/concepts/risk-management.md`
- [[context-isolation]] → `wiki/concepts/context-isolation.md`
- [[prompt-precision-vs-model-size]] → `wiki/concepts/prompt-precision-vs-model-size.md`

## Notes & Context

This article is a significant unifying contribution. Many concepts already tracked in the wiki — context engineering, guardrails, compound learning, AGENTS.md patterns, context isolation — are reframed here as components of a single coherent architecture: the harness. The "harness engineering" framing provides the missing umbrella concept.

The "decent model + great harness > great model + bad harness" claim is a stronger version of [[prompt-precision-vs-model-size]]. Where Vila's article argued prompt precision raises the floor more than model size raises the ceiling, Osmani goes further: the entire environment (not just prompts) dominates the model.

The model-harness co-evolution insight is entirely new to the wiki and has implications for the [[ace-framework]] — dynamic context approaches work better partly because the model was trained to expect them.

The AGENTS.md guidance (< 60 lines, earn each rule) is consistent with and reinforces [[stop-using-init-for-agents-md]] and [[curse-of-instructions]].

The "harness as compiler" future direction connects to [[orchestration-tiers]] and the just-in-time context loading thesis from [[agentic-engine-optimization]].
