---
title: "Curse of Instructions"
category: phenomenon
created: 2026-04-15
updated: 2026-04-16
tags:
  - "prompt-engineering"
  - "llm"
  - "attention"
  - "cognitive-load"
---

# Curse of Instructions

**Category**: phenomenon
**Introduced in**: [[spec-writing-for-ai-agents]]

## Definition

The "curse of instructions" is an empirically validated pattern where LLM adherence to each individual instruction degrades proportionally as the total number of instructions grows. Giving a model 10 bullet points of rules causes it to reliably follow only the first few. This is a manifestation of attention budget degradation — the model's capacity to attend to specific constraints is spread thin across many competing directives.

## Current Understanding

Research cited in Osmani's spec-writing article confirms this effect affects both GPT-4 and Claude models. The practical implication: any attempt to constrain AI behavior through a growing list of requirements will produce diminishing compliance per requirement.

This phenomenon is the primary motivation for [[context-engineering]] — instead of feeding all instructions at once, use modular prompts, context summaries, RAG, and subagent delegation to deliver only the relevant subset of instructions for each task.

The [[task-explosion-pattern]] from the compound pipeline is another manifestation: breaking work into small, focused tasks naturally limits the number of active instructions per task, avoiding instruction overload.

## Why It Happens

LLMs use attention mechanisms where each token attends to every other token. As the number of instructions grows, the model must distribute its attention across all of them. Instructions that appear early in a prompt may receive more weight, while later ones get diluted. The effect is not just about position — even well-organized prompts suffer from this degradation when the total constraint count is high.

## Mitigation Strategies

1. **Task decomposition**: Break complex requirements into small, testable units [[task-explosion-pattern]]
2. **Modular prompts**: Load only relevant instructions for each subtask [[context-engineering]]
3. **Three-tier boundaries**: Replace flat lists with Always/Ask/Never categories that are easier to parse [[three-tier-boundaries]]
4. **Machine-verifiable criteria**: Replace prose instructions with boolean checks [[machine-verifiable-criteria]]
5. **Fresh context per session**: Clear stale context to prevent instruction accumulation [[continuous-coding-loop]]

## Contradictions & Debates

- **Does longer context help or hurt?**: The transformer architecture is theoretically capable of attending to any token in context regardless of position. Some researchers argue the "curse" is more about prompt organization than raw capacity. The [[agent-skills-pattern]]'s progressive disclosure (SKILL.md < 500 lines, details in references/) is a practical middle ground — the core contract is concise, but the full knowledge is available on demand.

## Related Concepts

- [[context-engineering]] — the solution to instruction overload
- [[context-bloat]] — related symptom: too much information degrades performance
- [[spec-driven-development]] — decomposes complex requirements to avoid instruction overload
- [[task-explosion-pattern]] — small tasks naturally limit active instructions
- [[machine-verifiable-criteria]] — replaces prose instructions with boolean checks
- [[three-tier-boundaries]] — categorizes constraints for easier parsing

## Sources

- [[spec-writing-for-ai-agents]] — cites research validating the effect across GPT-4 and Claude; primary motivation for spec decomposition
- [[self-improving-coding-agents]] — implicitly addresses through Ralph Wiggum technique: fresh context per session prevents instruction accumulation
- [[prompt-anti-patterns]] — the overloaded prompt anti-pattern is the curse of instructions at the prompt level
- [[best-practices-ai-agents-subagents-skills-mcp]] — monolithic agent "context collapse" is the curse of instructions at the architecture level
