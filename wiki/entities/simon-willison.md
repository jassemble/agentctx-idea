---
title: "Simon Willison"
type: person
created: 2026-04-15
updated: 2026-04-15
tags:
  - "developer"
  - "ai"
  - "testing"
  - "llm-skeptic"
---

# Simon Willison

**Type**: person
**First mentioned in**: [[self-improving-coding-agents]]

## Overview

Simon Willison is a software engineer and co-creator of Django, known for his influential blog (simonwillison.net) covering LLMs, AI tooling, and the intersection of AI and software engineering. He is one of the most consistent voices in the AI development space, writing extensively about practical LLM usage since 2022.

Willison's position on autonomous coding agents is notably more skeptical than other figures cited in [[self-improving-coding-agents]]. While he uses LLMs extensively in his own work, he advocates for **human-in-the-loop workflows** rather than fully autonomous systems. He treats LLM-generated code as "code that needs to be reviewed" — no different from code written by another developer.

## Key Positions

- **On testing:** The best way to get agents to write good tests is to lead by example — maintain clean tests in the codebase, and the agent will naturally mimic those patterns. *"The new tests added by the agents tend to match them in quality."* Also: actively tell the agent to reference known good examples.
- **On autonomous agents:** Skeptical of fully autonomous coding. Prefers small, incremental prompts over large autonomous tasks. Believes agents are "fragile" and that human oversight remains essential.
- **On "vibe coding":** Acknowledges the term (coined by Andrej Karpathy) as useful for prototyping but dangerous for production software.
- **On LLM maximalism:** Opposes treating LLMs as autonomous agents with unconstrained capabilities, especially regarding security. Considers prompt injection the only real LLM security vulnerability.
- **On code review:** Never skip — LLM output is "someone else's code."

## Timeline

- **2026-04-15**: First encountered in [[self-improving-coding-agents]] — cited for testing philosophy
- **2026-04-15**: Updated from [[the-70-percent-problem]], [[agentic-engineering]], [[parallel-agent-limit]] — cited as skeptic of autonomous agents, proposed "vibe engineering" term (rejected by Osmani), reported cognitive exhaustion from parallel agent use

## Contradictions With Other Wiki Sources

⚠ Willison's skepticism about autonomous agents **contradicts the generally optimistic framing** in [[self-improving-coding-agents]], which presents autonomous loops as a practical reality. Willison would likely argue the article understates the risks of unsupervised agent output. This tension is unresolved in the current wiki.

## Related Concepts

- [[qa-validation-loops]] — his "lead by example" testing philosophy
- [[risk-management]] — his positions on agent safety and code review
- [[continuous-coding-loop]] — he would question the fully-autonomous variant

## Sources

- [[self-improving-coding-agents]] — cited for testing philosophy and "lead by example" approach
- [[the-70-percent-problem]] — referenced in context of AI coding limits
- [[agentic-engineering]] — proposed "vibe engineering" as alternative terminology
- [[parallel-agent-limit]] — reported exhaustion from running four agents in parallel
- Web search (2026-04-15) — enriched with positions on autonomy, vibe coding, and LLM maximalism from his blog
