---
title: "Risk Management for Autonomous Agents"
category: methodology
created: 2026-04-15
updated: 2026-04-15
tags:
  - "safety"
  - "sandboxing"
  - "autonomous-coding"
---

# Risk Management for Autonomous Agents

**Category**: methodology
**Introduced in**: [[self-improving-coding-agents]]

## Definition

The set of safeguards and risk mitigation strategies required when giving autonomous coding agents commit access and shell execution rights to a codebase.

## Current Understanding

### Preventing Destructive Actions
- **Limited scope:** Run on a feature branch or fork, never on main directly
- **Read-only vs write permissions:** Auto-approve only read-only commands (grep, git log, npm test); require manual approval for writes (git push, rm -rf)
- **Sandboxing:** Run in confined environments (Docker container, VM) especially when agents execute code for tests
- **Emergency stop:** Always know how to kill the agent mid-run (Ctrl+C, escape key)

### Handling Hallucinations and Divergence
- **Strong specs and prompts:** Clear acceptance criteria and unambiguous tasks are the first line of defense
- **Validation to catch hallucinations:** Tests, type checks, and running the code will catch most hallucinated bits (calls to undefined functions)
- **Periodic refocusing:** Pause and re-run planning after a certain number of tasks to combat drift. Needed for very long agent runs to prevent tunnel vision
- **Multi-model cross-check:** Use different models for different roles — competent one for planning, code-specialized for coding

### Context Bloat and Optimization
- **Summarize older content:** The agent itself can shorten progress logs, keeping key info in compressed form
- **Divide and conquer context:** Only include relevant parts of logs/code for the current task
- **Leverage training knowledge:** Don't feed the model documentation for common libraries — note "React project with Hooks and Vite" and let it fill in from training

## Contradictions & Debates

- [[simon-willison]] is skeptical of fully autonomous agents, arguing that LLM output should always be treated as "code that needs to be reviewed" — no different from code written by another developer. This challenges the article's generally optimistic framing of autonomous loops as a practical reality.
- The article recommends multi-model cross-check (using different models for planning vs coding), but this adds cost and complexity. The trade-off between safety and efficiency is unresolved.

## Related Concepts

- [[qa-validation-loops]] — catches hallucinations through testing
- [[context-bloat]] — managing growing context
- [[periodic-refocusing]] — combating drift

## Sources

- [[self-improving-coding-agents]] — primary source, dedicated section on risk management